---
name: project-setup
description: Set up a new or existing repository with a Git Flow workflow (main, develop, feature/fix/release/hotfix branches, PR template, GitHub settings), a top-level folder layout by system part (app/, backend/, infra/, docs/), a docs structure (product, plan with phases and bundles, decisions log, testing, ops), and dev/prod environments in separate AWS accounts (Terraform, S3 + CloudFront web hosting on a Cloudflare subdomain, deploy.sh from the Mac for dev, GitHub Actions with OIDC deploying prod from main), feature flags and CI. Use this whenever the user wants to organise a project, restructure folders, "set it up like the reference project", adopt Git Flow or a develop branch, add dev/prod (or staging) environments, deploy a web app to CloudFront, reorganise docs, or start a new project with a proper workflow, even if they only mention one of these parts.
---

# Project setup: workflow, layout, docs

This skill reproduces a setup that was worked out on a real project (the reference project: a Flutter app, a Node/TypeScript backend, Terraform on AWS, one developer who wants a team-grade workflow) and reused on a second one (Flutter web on S3 + CloudFront). It's meant for any stack: keep the principles and adapt the names to what the repo contains. If the user has a reference repo with this setup (`infra/`, `.github/workflows/`, `docs/ops/`), copy from it and rename rather than writing from scratch.

The setup has four parts. The user may want all of them or only some:

| Part | Reference | What it gives |
| --- | --- | --- |
| Git Flow and GitHub settings | `references/gitflow.md` | `main` = production, `develop` = next version, short branches, release and hotfix flow, merge methods, PR template |
| Folder layout | `references/layout.md` | Top level by system part (`app/`, `backend/`, `infra/`, `docs/`); a safe way to move an existing project |
| Docs structure | `references/docs.md` | `docs/` with product, plan (phases split into bundles, one per session), decisions log, testing, ops |
| Environments, flags, CI | `references/environments-ci.md` | `dev` (from the Mac) and `prod` (CI from `main`) in separate AWS accounts, Terraform layout, S3 + CloudFront web deploy, OIDC role, build-time then remote flags, app flavors; optional `staging` |

Read only the references for the parts in scope.

## How to work

The user who shaped this wanted to **discuss and confirm before anything changes**. Treat that as the default: these changes rename files, rewrite history-adjacent settings, and touch shared infrastructure, so surprises are expensive.

### 1. Survey the repo (read-only)

Before proposing anything, look at what's there, so the proposal is about this repo and not a generic one:

- `git status`, current branch, `git branch -a`, unmerged branches (`git log main..<branch>`), open PRs (`gh pr list`).
- Top-level folders and what each is (app, backend, infra, scripts, docs). Build files (`pubspec.yaml`, `package.json`, `go.mod`, `pyproject.toml`, `*.tf`).
- Existing docs and how they're organised; any plan, spec, decisions or changelog.
- How config reaches the app (build-time defines, `.env`, generated files) and what writes it (deploy scripts).
- Deploy scripts, Terraform environments, CI already present (`.github/workflows`).
- Local-only files that matter and are gitignored: Terraform state (especially a bootstrap with local state), `.tfvars`, signing keys, `.env`. Note them, because branch switching and moves can clobber them (see "Hazards").
- Whether `gh` is installed and logged in (`gh auth status`), and repo visibility (`gh repo view --json visibility`).

### 2. Propose, with a recommendation, and ask only what's genuinely the user's call

Give the target layout as a tree, the branch model as a table, and the environment mapping as a table, each with a short "why". Recommend one option rather than surveying all of them. Typical decisions to put to the user:

- Folder names (`app/` vs `client/` …) and where shared config lives.
- Release rhythm (when a feature set is ready, or scheduled).
- Which environments exist and which branch deploys to each (default: `develop` → dev from the Mac, `main` → prod by CI), the AWS account and local profile for each, and the hostnames.
- Infrastructure tool when the docs and the reference disagree (the reference uses Terraform; a project's docs may say CDK).
- Flags now (build-time) vs remote flags, and which unfinished work goes behind a flag.
- Separate app IDs per environment (mobile).
- CI provider and cloud auth (OIDC recommended: no stored keys).
- Budgets, alert emails, one cloud account vs separate prod account.

Explain things in plain terms; for someone new to Git Flow, a small timeline diagram of a release helps more than definitions.

### 3. Write the plan into the repo before building

Once decisions are confirmed, write them down where the project keeps plans (create `docs/plan/workflow.md` if there's no structure yet; see `references/docs.md`) as **bundles**: units of work one session can build and verify. A good default order:

| Bundle | Scope |
| --- | --- |
| WA | Folder move (if any), then `develop`, GitHub settings, PR template, `docs/ops/branching.md` |
| WB | Build-time flags; put unfinished work behind them |
| WC | `staging` and `prod` environments |
| WD | App flavors / separate app IDs (mobile only) |
| WE | CI with OIDC; the staging rule |
| WF | Release runbook, changelog, a practice release |

Each bundle lists: depends on, "your actions first" (things only the user can do), planned build, automated checks, device or manual checks. Record each decision in the decisions log with the reason. Add the "Keep the docs true" section from `references/docs.md` to the project's `CLAUDE.md`. Commit the plan on a branch and open a PR; merge only when the user says so.

### 4. Build one bundle at a time

Build the bundle asked for, run its checks, tick them in the plan with what was actually done (commit hashes, PR numbers, numbers from the test runs), and stop. Things only the user can do (interactive `terraform apply`, signing in, paying for a plan) are handed over as a one-line command they can run with `! <command>`, and the bundle waits for the result.

From the moment `develop` exists, follow the workflow you set up: every change on its own branch, PR into `develop`, squash-merge.

## Hazards learned the hard way

- **Check the current branch before every commit.** The user may merge a PR on GitHub and switch branches between your turns; on the reference project, plan commits meant for a feature branch landed on local `main`. If it happens: create or move the intended branch to the commits (`git branch -f <branch> HEAD`), then `git reset --keep origin/main` on `main`, and say so plainly.
- **Move folders before `develop` exists** (or when no other branch is open). A move renames almost every file; any open branch will conflict.
- **Local-only state files can be destroyed by checkouts.** If a file was once tracked and later untracked (`git rm --cached`), checking out an old commit silently overwrites it with the old copy, and moving forward again deletes it. On the reference project this deleted the Terraform bootstrap state, and the deploy then failed with "Backend configuration changed" (because the bucket name output came back empty). Before branch juggling, look for such files and suggest a copy outside the repo. To recover, look for `*.backup` files and compare their resources before restoring, and confirm with a read-only `terraform plan`.
- **Branch protection needs GitHub Pro (or a public repo) for private repos.** The API returns 403 "Upgrade to GitHub Pro". Say so, record it in the plan, and treat the rules as habits until CI exists.
- **Interactive deploys can't be completed by you.** Run the read-only parts yourself (`terraform plan`), and hand the apply to the user.
- **Prefer exact, scripted edits for bulk path changes** (a small Python script with asserted counts) over broad `sed`, then grep for anything left. Keep historical records (old plan ticks, decisions) readable: fix links, don't rewrite history.
- **Expired AWS sessions.** `aws login` profiles expire; the user signs in again (`! aws login --profile <p>`). Write and validate everything while waiting, then run `terraform plan`.
- **Docs that disagree with the chosen setup** (CDK, Route 53, one account, "tag deploys prod"): record a decision and update every doc that says otherwise in the same PR, so later sessions don't rebuild the old design.
- Use `git mv` so history follows, and run every check the project has after a move: analyzer, unit tests, integration tests, builds for every platform, backend tests, and a deploy to dev.

## Finishing

Summarise for the user: what changed (with PR links), what each check showed, what's still theirs to do, and the next bundle. Update the plan's status table. If the project uses Claude memory, record the workflow decisions there too.
