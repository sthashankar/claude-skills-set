# Environments, flags and CI

Write these as plan bundles first (WB–WF); build them one at a time. Nothing here should be applied to the cloud without the user confirming.

## Default: two environments, one AWS account each

This is what the reference project runs (staging was dropped) and what a second project copied. Start here; add staging only when a team or store review needs a frozen build somewhere other than dev.

| | `dev` | `prod` |
| --- | --- | --- |
| AWS account | The org's dev account | The org's prod account (separate, so a dev mistake can't touch prod) |
| Deployed by | The developer, from their Mac: `infra/deploy.sh` (default `dev`) | CI on every push to `main`; from the Mac only at launch or in an emergency (`infra/deploy.sh prod` asks to type `prod`) |
| Branch | `develop` (or the open `release/*` while testing it) | `main` |
| Infra | `infra/envs/dev` | `infra/envs/prod` |
| Account settings | `infra/envs/dev/account.env` | `infra/envs/prod/account.env` (+ `CI_ROLE`) |
| Hostname | `dev.<app>.<org-domain>` | `<app>.<org-domain>` |
| Flags | All on | Finished features only |
| Data | Sample only | Real users |

Ask the user which **local AWS profile** deploys each account (for example `dev-admin` / `prod-admin`, or a narrower `<org>-dev` user and an MFA role for prod). The profiles are often SSO/`aws login` sessions that expire: when `aws sts get-caller-identity` says the session expired, hand the user `! aws login --profile <p>` and wait.

## Terraform layout (reference pattern)

```
infra/
├─ bootstrap/            state bucket, deploy policy, prod CI role (applied per account by an admin)
│  └─ deploy_policy/     IAM policy for <app>-<env>-* only; add a statement before using a new AWS service
├─ bootstrap.sh          infra/bootstrap.sh dev|prod   (creates + imports the state bucket on first run)
├─ envs/dev|prod/        main.tf (locals { env = "…" }), account.env
├─ modules/web/          S3 (private) + CloudFront (OAC, SPA rewrite function, security headers)
├─ modules/domain/       ACM cert in us-east-1 + DNS records (Cloudflare on `<your-domain>`)
└─ deploy.sh             apply, build, upload, invalidate, smoke check
```

- `account.env` per env: `AWS_PROFILE`, `ACCOUNT_ID`, `STATE_BUCKET=<app>-tfstate-<account>-<region>`, and in prod `CI_ROLE`. Both scripts and CI read it; never hard-code accounts elsewhere.
- Every AWS provider sets `allowed_account_ids = [var.account_id]`, so Terraform refuses the wrong account's credentials.
- S3 backend with `use_lockfile = true` (no DynamoDB lock table); key `<app>/<env>/terraform.tfstate`; bucket passed at `init -reconfigure -backend-config=bucket=…`.
- Bootstrap: state bucket (versioned, encrypted, `prevent_destroy`), policy `<app>-deploy` (not named `<app>-<env>-*`, so deploys can't widen it), and in prod `<app>-ci-prod`. The account's GitHub OIDC provider is shared, so it is looked up as a data source; an org-level repo (`<org>-aws`) owns it, plus budgets and kill switches. `bootstrap.sh` passes extra arguments to `apply` (e.g. `-auto-approve` after the user has read the plan).
- If the project's docs said CDK, Route 53 or one shared account, record the switch as a decision and update every affected doc (architecture stack table, repo layout, CI section, cost table, plan bundle, prerequisites) in the same change.
- The first `terraform init` downloads the AWS and Cloudflare providers and can take several minutes on an external disk: run it in the background.

## Web deploy to S3 + CloudFront (`deploy.sh`)

1. `terraform apply` (interactive locally, `-auto-approve` when `CI=true`).
2. `flutter build web --release` (with `--dart-define-from-file=config/<env>.json` once the app has config).
3. Non-prod: write `robots.txt` with `Disallow: /`.
4. `dart run tool/fingerprint_web.dart build/web`: renames `main.dart.js` and `flutter_bootstrap.js` with a 12-char content hash and rewrites their references (needs dev deps `crypto`, `path`).
5. Upload hashed files with `max-age=31536000, immutable`; `aws s3 sync --delete` the rest with `max-age=300` (excluding the hashed files, `index.html`, and anything Terraform or a kill switch manages such as `.well-known/*`); `index.html` last with `no-cache`.
6. Delete hashed files older than a day; `aws cloudfront create-invalidation --paths "/*"`.
7. Smoke check: `curl` the distribution's own `*.cloudfront.net` URL for 200 (the custom hostname may still be propagating).

Web module essentials: bucket `<app>-<env>-web-<account>` with public access blocked; OAC (sigv4, always); bucket policy allowing `cloudfront.amazonaws.com` with `AWS:SourceArn` = the distribution; `Managed-CachingOptimized`, `Managed-SecurityHeadersPolicy`, `redirect-to-https`, TLS 1.2_2021, PriceClass_200; a CloudFront Function that maps app routes (paths without a file extension) to `/index.html`. Domain module: ACM cert in `us-east-1`, DNS-validated; Cloudflare records DNS-only (not proxied); needs `CLOUDFLARE_API_TOKEN` (Zone:Read, DNS:Edit) locally and as a GitHub secret.

## CI with OIDC (GitHub Actions → AWS)

- `checks.yml`: every PR that changes more than docs (`paths-ignore: docs/**, **/*.md`), plus `workflow_call`. Analyzer, tests (flags off and on), backend tests, `terraform fmt -check` and `validate` with `init -backend=false`. No AWS access.
- `prod.yml`: `on: push: branches: [main]` → `checks` → `deploy.yml` with `environment: prod`.
- `deploy.yml` (`workflow_call`): read `CI_ROLE` from `account.env` into `$GITHUB_ENV`, `aws-actions/configure-aws-credentials` with `role-to-assume`, `permissions: id-token: write`, `concurrency: deploy-<env>` without cancelling, set up Terraform/Flutter/Node, run `infra/deploy.sh <env>`.
- The CI role's trust: `aud = sts.amazonaws.com` and `sub` StringLike `<prefix>:ref:refs/heads/main`. Read the prefix with `gh api repos/<owner>/<repo>/actions/oidc/customization/sub`; with immutable subjects it carries owner and repo IDs (`repo:owner@123/repo@456`), so a re-created repo of the same name can't assume the role. Never widen it beyond `main`.
- No GitHub Environments: on a private free repo they need Pro, and using one changes the OIDC `sub` to `environment:<name>`, breaking the branch condition.
- With one shared account, also check the role reaches only its own environment (the reference project did a `describe-table` on the other env's table and expected `AccessDenied`); separate accounts make this automatic.

## Optional: a third, `staging` environment

Only if asked. `develop` deploys to `staging` from CI (role trusted for `develop` and `release/*`), skipped while a `release/*` exists; the open release deploys there instead; deleting it redeploys `develop` (`on: delete`, `git ls-remote --heads origin 'release/*'`, `concurrency: staging`). It needs its own account or separately named resources, a hostname, and another CI role.

## Flags

**Build-time flags now** (zero infrastructure): one constant per flag, off by default, so a build without flags is production behaviour.

- Dart/Flutter: `const swarmFallback = bool.fromEnvironment('FLAG_SWARM_FALLBACK', defaultValue: false);`, set in `app/config/<env>.json`.
- JS/TS: a typed `flags.ts` reading `import.meta.env.VITE_FLAG_X === 'true'` or similar.
- Deploy scripts that write the config file must update only their keys (`jq '. + {URL: $u}'`), or they drop the flags.
- Test with flags both off and on where behaviour differs. Remove a flag and its off path in the release after the feature ships.

**Remote flags before launch**: a small JSON file per environment on the existing S3 + CloudFront, fetched at start and cached, with safe defaults: kill switches and `minSupportedVersion`.

## Mobile specifics

- Separate app IDs per environment (`<id>.dev`) let dev and prod install side by side. Android `productFlavors` with `applicationIdSuffix`; iOS build configurations and schemes; badged icons per flavor.
- A free Apple team is limited to about 10 new App IDs per 7 days and its builds expire after 7 days; TestFlight needs the paid program.

## Release runbook (WF)

`docs/ops/release.md` (or a Releases section in `branching.md`): cut `release/X.Y`, bump the version, `CHANGELOG.md` from squash commits, deploy it to dev from the Mac and smoke-test, fixes into the release branch, merge commit into `main` (CI deploys prod), back-merge into `develop` through a helper branch `chore/back-merge-X.Y` (GitHub deletes the release branch on merge), hotfixes the same way from `main`.
