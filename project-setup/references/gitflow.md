# Git Flow and GitHub settings

## Branch model

| Branch | From | Into | Use | Deploys to |
| --- | --- | --- | --- | --- |
| `main` | — | — | Production. Changed only by release and hotfix merges (launch) | `prod` (CI on every push) |
| `develop` | `main` | — | The next version. GitHub's default branch, so PRs target it | `dev`, from the Mac (or `staging` by CI in the three-environment variant) |
| `feature/<bundle>-<name>` | `develop` | `develop` | Features, improvements, refactors; one bundle per branch | — |
| `fix/<name>` | `develop` or the open `release/*` | the branch it came from | Bugs not yet in production | — |
| `chore/<name>`, `docs/<name>` | `develop` | `develop` | Tooling, layout, docs | — |
| `release/X.Y` | `develop` | `main`, then back into `develop` | Getting a version ready: fixes, version bump, notes only | `dev` for testing (or `staging`) |
| `hotfix/X.Y.Z` | `main` | `main`, then `develop` (and the open `release/*`) | Urgent production bug | `prod` |

Why a release branch, even for one developer: it freezes the build under test (or in App Store review) while new work keeps merging into `develop`. Without it, every release ships whatever happened to be in `develop`.

## Rules

- Every change goes through a PR.
- **Squash-merge** `feature/*`, `fix/*`, `chore/*`, `docs/*`: one commit per PR, titled `type: what changed` (`feat`, `fix`, `improve`, `chore`, `docs`). That makes release notes a `git log` away.
- **Merge commit** for `release/*` and `hotfix/*` into `main` and for every back-merge. Squashing those makes `main` and `develop` drift and causes conflicts later.
- **Back-merge through a helper branch** (`chore/back-merge-X.Y` from `main`, PR into `develop`, merge commit): GitHub deletes the release branch when its PR merges.
- Nothing half-finished merges into `develop` unless a flag keeps it off.
- Keep feature branches short (days); merge `develop` into long ones often.
- Versions: semver in the project's manifest (`pubspec.yaml`, `package.json` …). Tags on `main` are optional; some users prefer none at first; then keep a `CHANGELOG.md`.
- Mobile apps: users stay on old versions, so the backend must stay backward compatible (add fields, don't remove; version endpoints; enforce a minimum app version through remote config).

## Scenarios to explain when proposing

1. Feature or improvement: `feature/*` off `develop` → PR → squash.
2. Bug not yet released: `fix/*` off `develop`.
3. Release: cut `release/X.Y`; only fixes go in; merge into `main`, back into `develop`, delete.
4. Production bug: `hotfix/*` off `main`; into `main`, then `develop` or the open release.
5. Feature not ready at release cut: stays on its branch or behind a flag.
6. Pulling a feature from a release: revert its squash commit on the release branch, or turn its flag off.

## Setting it up (with `gh`)

Install and log in first if needed (`brew install gh`, `gh auth login`; the user runs the login).

**New, empty repository** (no commits yet): make the first commit on `develop` (`git switch -c develop` on the unborn branch), push it, then point `main` at the same commit so both exist: `git push origin <sha>:refs/heads/main` and `git branch main <sha>`. Pushing `main` before any `prod.yml` exists deploys nothing. Then do the `gh repo edit` below.

```sh
# existing repo: after any folder move is merged into main
git switch main && git pull --ff-only
git switch -c develop && git push -u origin develop
gh repo edit --default-branch develop \
  --enable-squash-merge --enable-merge-commit --enable-rebase-merge=false \
  --delete-branch-on-merge
git remote set-head origin -a

# delete merged branches (check first)
git merge-base --is-ancestor <branch> main && git push origin --delete <branch> && git branch -d <branch>
git fetch --prune
```

Branch protection (needs Pro for private repos; a 403 "Upgrade to GitHub Pro" means unavailable):

```sh
gh api -X PUT repos/<owner>/<repo>/branches/main/protection --input - <<'EOF'
{"required_status_checks":null,"enforce_admins":false,
 "required_pull_request_reviews":{"required_approving_review_count":0},
 "restrictions":null,"allow_force_pushes":false,"allow_deletions":false}
EOF
```

Zero required reviews for a solo developer, because you can't approve your own PR. Add required status checks once CI exists.

## `docs/ops/branching.md` (write this how-to)

Sections: Branches (the table), Rules, Day to day (commands below), Releases, Hotfixes. Say plainly if protection is not enforced.

```sh
git switch develop && git pull
git switch -c feature/x-short-name
git push -u origin feature/x-short-name
gh pr create --base develop --fill
gh pr merge --squash
```

## `.github/pull_request_template.md`

```markdown
<!-- Title: `type: what changed`, type one of feat, fix, improve, chore, docs. -->

**Bundle:** <!-- e.g. WB, IB7; or "none" -->
**Flag:** <!-- the flag that keeps unfinished work off, or "none" -->

## What changed

-

## Checks

- [ ] Analyzer and unit tests
- [ ] Backend tests, if the backend changed
- [ ] Manual or device checks to run afterwards:
```

Adapt the check lines to the project's real commands and paths.
