# Folder layout

## Principle

The top level answers "which part of the system?". Each part owns its build files, tests, tools and config. Shared, repo-wide things (docs, CI, README) sit at the top.

```
repo/
├── app/        client code and everything its toolchain needs
├── backend/    server code, local dev server, backend scripts
├── infra/      infrastructure as code and deploy scripts
├── docs/       product, plan, decisions, testing, ops
├── .github/    CI workflows and PR template
└── README.md   what the project is, the layout table, quick start
```

Names follow what the repo has. Use `app/` for a multi-platform client (it isn't "mobile" if there's desktop or web); `web/` or `client/` are fine for a web-only frontend; `services/<name>/` for several backends; `packages/<name>/` for shared libraries. Don't create empty folders for parts that don't exist.

## Placement rules (with the reason)

- **Config goes with whoever reads it.** If only the app reads the build-time config files (for example `--dart-define-from-file=config/dev.json`), put `config/` inside `app/`; deploy scripts can still write into it. A top-level `config/` suggests that everything reads it.
- **Tool scripts go with the part they serve** (`app/tool/` for icon generation, web fingerprinting; `backend/scripts/` for measuring).
- **Toolchain constraints win.** Flutter needs `android/`, `ios/`, `macos/`, `web/`, `linux/`, `windows/` next to `pubspec.yaml`; they move together into `app/` but can't be regrouped under `platforms/`. Likewise Gradle, Xcode, Cargo or Go module roots.
- **Design source files** (icons, artwork) go in the part's `assets/`, not the repo root. Check they aren't bundled by an asset glob.
- Each part keeps its own `.gitignore` (Flutter's generated one moves with the app); a small root `.gitignore` covers OS and editor files (`.DS_Store`, `.idea/`, `*.iml`).

## Moving an existing project

Do it when no other branch is open, ideally before `develop` exists: a move touches nearly every file.

1. Clean build output first (`flutter clean`, remove `build/`, `.dart_tool/`, `node_modules/` caches as appropriate) so you don't drag generated files around.
2. On `chore/<part>-folder` off `main`: `mkdir app && git mv <each item> app/`. List the items explicitly; don't `git mv *`. Then `ls` the old location: `git mv` of a folder with tracked files moves the whole folder (untracked files included), but it refuses a folder that holds **only** untracked or ignored files ("source directory is empty"). Move those leftovers with plain `mv` if they matter (signing keys, `local.properties`, `.env`), or delete them if they're generated, and say which you did.
3. Find every reference to the old paths, in this order:
   - Deploy and build scripts (anything computing `ROOT` from its own path and then `cd "$ROOT" && <build tool>`). Introduce a variable (`APP="$ROOT/app"`) rather than sprinkling `app/`.
   - Scripts in other parts that reach into the moved part (paths to config files, working directories for spawned commands). Tests that start another part (`workingDirectory: 'backend'` becomes `'../backend'`).
   - Scripts inside the moved part that compute paths relative to themselves; these usually still work, so check before changing them.
   - Gitignore patterns anchored at the root (`/build/`, `/android/app/debug`).
   - Docs: relative links (`../../lib/...` becomes `../../app/lib/...`) and bare paths in prose and tables. Command examples get a "run in `app/`" note rather than rewriting every command. Use a script with asserted counts, then grep for leftovers.
   - The README layout table and quick start.
4. Regenerate: `flutter pub get` (and `pod install` if CocoaPods is used), `npm ci`, and so on. App IDs and signing don't change with a move.
5. Verify everything: analyzer, unit tests, integration tests (including any that start a local server), builds for every platform, backend tests, `terraform plan` (expect no changes), and a deploy to dev (the user may need to run it). Only then merge.
6. Tell the user to reopen the moved folder in their editor; stale IDE files at the root can be deleted.

## Hazard: local-only files

Gitignored files (Terraform state, `.tfvars`, `.env`, `local.properties`) stay where they are and aren't touched by `git mv` of other folders, but they **are** at risk from checkouts of old commits that still tracked them. Find them before you start.
