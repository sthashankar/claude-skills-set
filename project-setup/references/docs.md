# Docs structure

## Tree

```
docs/
├── README.md            "I want to… → Read" index, plus "Where things go" rules
├── architecture.md      how the system works today (layers, protocols, data flow)
├── decisions.md         decisions log: one row per decision, with the reason
├── product/
│   ├── spec.md          what the product must do (requirements)
│   └── ideas.md         ideas not yet planned (pricing, markets, later features)
├── plan/
│   ├── README.md        phase table with status, open items, session rules
│   ├── phase-1-<name>.md  one file per phase (or bundle group)
│   ├── improvements.md  small items outside the phases, grouped into bundles
│   └── workflow.md      the workflow setup bundles (WA–WF)
├── testing/
│   ├── device-checks.md manual or device check suite with lasting IDs
│   └── runs.md          dated results of check runs
└── ops/
    ├── development.md   prerequisites, setup, running locally, tests
    ├── deploy.md        deploying, logs, pause/restore, tear down
    ├── branching.md     the Git Flow how-to
    ├── troubleshooting.md  symptom → fix table
    └── cost-analysis.md (optional) what the infrastructure costs, measured
```

Create only what the project has content for; a small project may start with `README.md`, `decisions.md`, `plan/README.md` and `ops/development.md`. When reorganising existing docs, move content rather than rewriting it, and keep old IDs traceable (a *Was* column).

## `docs/README.md`

```markdown
# <Project> docs

| I want to… | Read |
| --- | --- |
| Know what the app must do | [`product/spec.md`](product/spec.md) |
| Understand how it works today | [`architecture.md`](architecture.md) |
| Know why something was decided | [`decisions.md`](decisions.md) |
| See what's built, what's next and what's open | [`plan/README.md`](plan/README.md) |
| Know what to test after a change | [`testing/device-checks.md`](testing/device-checks.md) |
| Set up, run locally, run the tests | [`ops/development.md`](ops/development.md) |
| Deploy | [`ops/deploy.md`](ops/deploy.md) |
| Branch, merge, release or hotfix | [`ops/branching.md`](ops/branching.md) |

## Where things go

- **Requirements** live in `product/spec.md`. Change it when a decision changes a requirement.
- **Decisions** go only in `decisions.md`, one row each, with the reason.
- **Work** is planned and ticked off in `plan/`.
- **Checks** live in `testing/`; results go in `testing/runs.md`.
- **How-to** goes in `ops/`.
- Dates are written `YYYY-MM-DD`.
```

## Keep the docs true (goes in the project's CLAUDE.md)

The goal: the docs describe the project as it is **now**, so anyone (or any AI session) can answer most questions about status, decisions, how it works and how to run it from the docs alone, and go to the code only for the details.

Write a "Keep the docs true" section into the project's `CLAUDE.md`. Don't copy a fixed list: map each kind of change to the doc **this project** actually keeps it in, and leave out the kinds it doesn't have. Cover these kinds where they apply:

- How the system works (new or moved part, setting, route, data format, provider) → the architecture doc.
- A decision, especially one not in the spec or changing it → the decisions log, and the spec if a requirement changed. This includes decisions made in chat.
- Progress on planned work → tick it in the plan, say what was built and how it was checked, and update the status table and open items.
- Commands, flags, environments, release steps → the matching how-to doc.
- New manual checks → the testing docs.
- Anything else the project tracks (known rough edges, ideas, costs) → wherever it lives.

Rules that apply everywhere: the docs change in the same commit as the change; nothing gets recorded twice (one home per fact, with links elsewhere); a doc that's wrong gets fixed when it's noticed, not later.

Example, from a project with phases, a spec and a polish list:

```
## Keep the docs true

Every change updates the docs in the same commit:
- New or moved file, rule, format field, setting, route or provider → docs/architecture.md.
- A choice that isn't in the spec, or differs from it → a new row in docs/decisions.md; if it differs, also a note in spec.md under "Changes in revision N".
- Phase work → tick the step in docs/plan/phase-*.md and add to its "Built" section (what was built, how it was checked, test count, what differs, what's open). Update the phase table in docs/plan/README.md.
- A phase is built → its device checks move to docs/testing/device-checks.md, keeping their IDs.
- Something users may find confusing → docs/plan/polish.md.
```

## `decisions.md`

A table: `| Date | Decision | Affects |`. The decision cell says what was decided **and why**. A row that replaces an earlier one says "(replaces YYYY-MM-DD …)". Append only; history stays readable.

## `plan/README.md`

1. One paragraph on how the plan relates to the spec.
2. Gates per phase: automated checks, manual/device checks, sign-off.
3. Phase table: `| Phase | Scope | File | Status |`, with status as a short dated sentence ("Built 2026-10-31; device checks outstanding").
4. Open items: checks not run or failing, the user's actions, open decisions.
5. **Working in sessions** rules:
   1. A session builds one bundle: the one asked for, or the first Planned bundle whose dependencies are Built and whose "your actions first" are ticked. If none is ready, say what's blocking.
   2. It reads only what the bundle needs: this page, the decisions log, the bundle's file, the code it touches.
   3. It stops when the bundle's automated checks pass, ticks them, sets the status to Built, and adds decisions to the log. It does not start the next bundle.
   4. When a bundle is Built, its manual checks join the testing suite with new IDs.
   5. The next bundle starts in a new session.
   6. A bundle that turns out too big is split (6B1, 6B2) in the plan first.
   7. Each bundle is built on `feature/<bundle>-<name>` off `develop` and opened as a PR; it is merged only when the user says so.

## Phase / bundle file

```markdown
# Phase N — <Name>

<Goal in two sentences. What's out of scope.>

**Bundles**

| Bundle | Scope | Depends on | Your actions first | Status |
| --- | --- | --- | --- | --- |

**Rules for this phase** (optional: protocol changes, files several bundles touch)

## NA — <Bundle name>

**Your actions first**
- [ ] <thing only the user can do>

**Planned build**
- <what will change, specific enough to review>

**Automated checks**
- [ ] <command or test, with the file>

**Built (YYYY-MM-DD)**
- <what was actually done: files, commits, PRs, measured numbers>

**Device checks**
- [ ] NA.1 <observable outcome on a real device>
```

Write checks as observable outcomes ("a 1 GB file to three devices completes and every row says 'Same Wi-Fi'"), not as tasks.

## `testing/device-checks.md`

Areas with short IDs (`TRF-5`, `NET-3`), each check with a *Was* column for the plan number it came from, a smoke set to run before every release, and a "changed X → run Y" table mapping code paths to areas. Results go in `runs.md`, dated.
