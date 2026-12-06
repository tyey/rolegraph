# Implementation roadmap (draft)

This roadmap orders the work that takes rolegraph from today's scaffold, which is a health endpoint and an empty Vite app, to a working v1 and then v2. It follows ADRs 0001–0019 and `CONTEXT.md`.

It is groundwork for [PRD structure, ticket template & backlog slicing](https://github.com/tyey/rolegraph/issues/38) and does not replace it. That ticket decides the PRD, the ticket template and the final slicing. The slices below are drafts it can reshape, and none of them is an issue yet. Their ids (`M3.2`) are placeholders until they become issues.

## Confidence

How settled each milestone is, and what would make parts of it change. **High** means merged ADRs pin the slice down and no open ticket blocks it. **Medium** means the rules are settled, but an open ticket or a design gap could change some slices. **Low** means some slices will have to be redone once open questions are answered.

| Milestone | Confidence | Can start | What may be redone, and why |
|---|---|---|---|
| M0 CI & merge gates | High | Now | Nothing expected. Each slice only names a few things itself: the `./check` mode flags and the CODEOWNERS paths. |
| M1 Factory | Medium | After M0 | M1.2 `/implement-ticket` follows #38's ticket template, which is blocked by #37. M1.4's "backlog order" is #38's to define. M1.6 waits for #35. M1.1, M1.3 and most of M1.5 are high. |
| M2 Walking skeleton | High for backend (M2.1–M2.5), medium for frontend (M2.6–M2.9) | After M1, or after M0 if built by hand | The frontend slices follow the AGENTS.md conventions that #35 decides. The builder is decided at M1.7. |
| M3 Lists & Roles | Medium | After M2 | #38 may merge each API and UI pair into one vertical slice (ADR 0005). |
| M4 Companies, Agencies & People | Low | After M3 | #13 didn't design where Companies and Agencies are edited. How a create returns similar-name suggestions isn't decided. Plus the slicing caveat of M3. |
| M5 Processes & Timelines | Medium | After M4 | The backend rules are settled in `CONTEXT.md`. The UI has two gaps: how a Process is created, and what happens to Feedback from a removed Participant. Plus the slicing caveat of M3. |
| M6 Documents | High | After M5 | Nothing expected. |
| M7 Search | Medium | After M5 | The fields the index covers aren't chosen. |
| M8 Backups, Restore, Graph export & Demo data | High for backend, low for M8.5 | After M6 and M7 | #13 didn't design where Backup, Restore and the list of Backups live in the UI. |
| M9 MCP server | High | After M7 | Nothing expected. |
| M10 v1 release | Medium | After M8 and M9 | The docs follow #35's split and #37's name. |
| M11 v2 Onboarding | Medium | After M10 | The skill is settled in ADR 0019, but its LinkedIn limits may change after the test run (M11.3). `docs/onboarding.md` follows #35 and #37. |

## How to read a slice

Each slice is one PR's worth of work and is written like this:

> **M3.2 Name** · blocked by M3.1 · *builder* · *merge*

- **Blocked by**: the native `blocked_by` edges the issue gets. Open map tickets are named by number when a slice waits for them: #35 (agent-friendly docs), #37 (product name & brand), #38 (ticket template & slicing).
- **Builder**:
  - *human*: the human, working with plain interactive Claude Code sessions. Used for everything the factory can't build or may not touch.
  - *factory*: a `ready-for-agent` ticket for the loops of ADR 0015.
  - *HITL*: steps only the human can do, such as creating accounts, applying settings or testing on their own accounts.
- **Merge**:
  - *human merge*: the slice touches a risk glob (ADR 0018), so GitHub holds it for the human's code-owner review. The risk globs are migrations, Backup/export formats, `.github/**`, `.claude/**` and the factory, ADRs, `CONTEXT.md` and lock files.
  - *auto*: the review loop may auto-merge it (ADR 0016).
  - The human merges every slice the human builds, whatever it touches.
- **Acceptance criteria** are drafts. Each factory slice's criteria should be precise enough for a tester subagent to turn into failing tests (ADR 0015). Criteria for human and HITL slices are checks the human runs.

Every backend slice that adds a table adds an Alembic migration. Every slice that adds a dependency changes a lock file. Both make most of v1 *human merge*. ADR 0018 revisits the risk globs after the first milestone, at checkpoint **C1** below.

## Order

```mermaid
flowchart LR
    M0["M0 CI & merge gates"] --> M1["M1 Factory"]
    M1 --> M2["M2 Walking skeleton"]
    M2 --> M3["M3 Lists & Roles"]
    M3 --> M4["M4 Companies, Agencies & People"]
    M4 --> M5["M5 Processes & Timelines"]
    M5 --> M6["M6 Documents"]
    M5 --> M7["M7 Search"]
    M6 --> M8["M8 Backups, Restore, Graph export & Demo data"]
    M6 --> M9["M9 MCP server"]
    M7 --> M9
    M8 --> M10["M10 v1 release"]
    M9 --> M10
    M10 --> M11["M11 v2 Onboarding"]
```

The factory keeps one ticket in flight (ADR 0015), so the work runs one slice at a time in practice. The `blocked_by` edges still matter, because intake skips any ticket with an open blocker.

**Who builds what, and when.**

- **M0 and M1 are built by the human with interactive Claude Code sessions.** Nothing can run the factory before they exist. Almost every file in them is a risk glob anyway: `.github/**`, `.claude/**`, the factory scripts and lock files. The factory's PAT has no `workflow` scope (ADR 0018), so it could never write the CI workflow itself.
- **M2 is the factory's pilot.** Its slices are small and have exact criteria. Most of them need the human's merge anyway, because they add dependencies or migrations. The human watches both loops on the first few tickets and fixes the factory between passes. If the pilot goes badly, the rest of M2 can be built by hand without changing the order.
- **M3 to M10 are factory work**, except where a slice says *human* or *HITL*.
- **M11 is human and HITL work.** The skill is under `.claude/**`, and its test is a run on the human's own accounts (ADR 0019).

---

## M0 CI & merge gates

The first slice, ahead of every factory ticket (ADRs 0017, 0018). When M0 is done, a PR to `main` can merge only through a green, up-to-date `ci` check, and risk files need the human's review. ADR 0007's rule holds: until this exists, a passing local `./check` is not proof that a change is done.

**M0.1 Toolchain pins** · blocked by none · human · human merge
- `.python-version` says 3.14, and `.nvmrc` names one Node LTS version.
- `backend/pyproject.toml` declares `requires-python = ">=3.14"`, and `uv.lock` is regenerated with it (ADR 0017).
- `uv sync --locked` and `npm ci` succeed from a clean checkout.

**M0.2 Backend `check` script** · blocked by M0.1 · human · human merge
- `backend/scripts/check` runs `ruff check`, `ruff format --check`, mypy `strict` with the pydantic plugin, import-linter, and pytest with `strict = true` and `filterwarnings = ["error"]` (ADR 0007).
- Coverage uses `branch = true`. The report step checks lines and branches at ≥80% per backend module, and ≥90% for every `domain/` layer. The modules are listed in one place, so adding a module is one line.
- The mutation part runs mutmut on every `domain/` layer and fails under 80% per module, read from `mutmut export-cicd-stats` (ADR 0008). With no `domain/` layer yet, it passes and says so.
- Split modes: `--quick` skips mutation, and two more modes run the mutation part alone or everything except it, for CI's `backend` and `mutation` jobs. The flag names are this slice's choice.
- The script prints one table of module × lines, branches, domain and mutation score, with pass or fail.

**M0.3 Frontend `check` script** · blocked by M0.1 · human · human merge
- `npm run check` in `frontend/` runs oxlint, `oxfmt --check`, `tsc -b` and Vitest. Vitest has a node project for pure logic and a Browser Mode (Chromium) project for components and hooks (ADR 0007).
- v8 coverage has per-glob `lines` and `branches` thresholds at 80% for `src/shared` and for each feature folder as it appears. The exclusions are ADR 0007's.
- StrykerJS runs on the features' pure-logic files as an **advisory** step that never fails the script (ADR 0008).
- `--quick` skips Stryker. The script prints the same module table as the backend.

**M0.4 Root `./check`, `./dev` and the Playwright harness** · blocked by M0.2, M0.3 · human · human merge
- `./dev` starts `uvicorn --reload` and Vite together. Vite proxies `/api` to the backend. `ROLEGRAPH_PORT` and `VITE_PORT` are honoured, and data defaults to a gitignored `.data/` (ADR 0009).
- Root `./check` runs both sides' checks and then its own part. The own part is codegen drift and the Playwright journeys. A mode runs only the own part, for CI's `e2e` job (ADR 0017). `--quick` skips mutation and e2e.
- Codegen drift regenerates `openapi.json` and fails on any git diff. The Orval client and `routeTree.gen.ts` join the drift check in M2.8 and M2.7.
- Playwright starts real Vite and FastAPI on a throwaway data directory. One smoke journey loads the app and sees `GET /api/health` return `ok`.

**M0.5 Docker image and `compose.yaml`** · blocked by M0.4 · human · human merge
- A multi-stage root `Dockerfile`: a Node stage builds `frontend/dist`, and a `python:3.14-slim` + uv stage installs the backend and copies the build in (ADR 0009).
- The `rolegraph` console script runs uvicorn on `0.0.0.0:8000`. FastAPI serves `/api/*` from the routers and every other path from the SPA, falling back to `index.html`.
- The image sets `ROLEGRAPH_DATA_DIR=/data`, `ROLEGRAPH_BACKUP_DIR=/backups` and `ROLEGRAPH_REQUIRE_SEPARATE_BACKUP_DISK=true`.
- Root `compose.yaml` has both `image: ghcr.io/tyey/rolegraph:${ROLEGRAPH_TAG:-latest}` and `build: .`, and binds the port to `${ROLEGRAPH_BIND:-127.0.0.1}`.
- `docker compose up --build` serves the SPA at `/` and `ok` at `/api/health`.

**M0.6 CI workflow** · blocked by M0.5 · human · human merge
- `.github/workflows/ci.yml` has ADR 0017's triggers, concurrency, jobs, runner, caches, timeouts, permissions and SHA-pinned actions.
- A PR that is behind `main` fails `fresh`, and no other job runs.
- `ci` fails when any job fails, is skipped or is cancelled. Each check job writes its module table to the step summary and uploads its reports, plus Playwright traces when it fails.
- On a push to `main`, `publish` pushes `:main` and `:sha-<short>`. A `vX.Y.Z` tag retags the existing `:sha-` image with `docker buildx imagetools create`, and fails if that image doesn't exist.
- A red `ci` on `main` opens or comments on one `main is red` issue labelled `ready-for-agent` and `main-red`.
- Checked by hand: a throwaway PR that breaks each job in turn shows `ci` red.

**M0.7 Dependabot** · blocked by M0.6 · human · human merge
- `.github/dependabot.yml` opens weekly grouped PRs for `github-actions`, `uv` and `npm` (ADR 0017).

**M0.8 CODEOWNERS and the `main` ruleset** · blocked by M0.6 · human · human merge
- `.github/CODEOWNERS` replaces `* @tyey` with only the risk globs, each owned by the human, with a comment per class (ADR 0018).
- The globs name the migration directory and the Backup/export code at the paths M2.4 and M8 will use, decided here. Then no later factory ticket has to edit `.github/**` to add them (ADR 0016).
- The ruleset is committed as JSON, with ADR 0018's rules: PR required, 0 approvals, code-owner review, strict `ci`, squash only, linear history, and admin bypass for pull requests only.
- HITL: apply the ruleset and the repo settings with `gh api`, as the file says. Turn on auto-merge, delete head branches on merge, and set squash commit titles and messages. Require approval before fork PR workflows run.
- Checked by hand: a test PR touching a risk glob shows `REVIEW_REQUIRED`, and one touching nothing else doesn't.

**M0.9 Factory GitHub user and PAT** · blocked by none · HITL
A checklist issue, done by the human (ADR 0018):
- [ ] Create the machine account and invite it to the repo with the **Write** role.
- [ ] Accept the invitation as the machine account.
- [ ] Mint a **classic PAT with only `repo` scope** and a 90-day expiry. Store it in a `GH_CONFIG_DIR` used only by `./factory`.
- [ ] Note the machine account's noreply email for factory commits.
- [ ] Put a reminder in your calendar for the PAT's expiry.

**M0.10 Publish settings** · blocked by M0.6 · HITL
- [ ] After the first `publish` run, make the `ghcr.io/tyey/rolegraph` package **public** (ADR 0017).

## M1 Factory

The two loops, skills and hooks of ADRs 0015, 0016 and 0018, built by the human. When M1 is done, labelling a ticket `ready-for-agent` gets it implemented, reviewed and either auto-merged or handed to the human.

**M1.1 Guardrail hooks** · blocked by M0.8 · human · human merge
- Committed `.claude/settings.json` PreToolUse hooks deny these: pushes to `main`, force-pushes except `--force-with-lease` on the ticket's own branch, `gh pr merge` outside the review loop's merge step, and edits to `.github/**` and to the factory's scripts, skills and hooks (ADRs 0015, 0018).
- Each hook has a test that feeds it sample tool-call JSON and checks allow or deny.

**M1.2 `/implement-ticket` skill** · blocked by M1.1, #38 · human · human merge
- `.claude/skills/implement-ticket/` reads the ticket's acceptance criteria. For each criterion, in order, a **tester** subagent writes failing tests and commits them, then an **implementer** subagent makes them pass and refactors (ADR 0015).
- The implementer's frontmatter PreToolUse hook denies Edit and Write on tracked test files.
- A Stop hook blocks finishing until `./check --quick` passes. The pass then pushes and opens a PR with `Closes #N`.
- Waits for #38, because the skill reads the ticket template's acceptance-criteria section.

**M1.3 `/review-pr` skill and checklist** · blocked by M1.1 · human · human merge
- `.claude/skills/review-pr/checklist.md` holds ADR 0008's five items. It is the only copy.
- The skill runs `/code-review` and the checklist against the ticket's criteria, ticks each item with its finding in one verdict comment, and fails the review if any test changed after the tester's commits.
- The verdict is a label, `review:approved` or `review:changes-requested`. The session never approves or merges.

**M1.4 `./factory implement`** · blocked by M1.2, M0.9 · human · human merge
- Intake takes the first `ready-for-agent` issue with no open `blocked_by` and no assignee, in backlog order. A `main-red` issue always goes first, even while a factory PR is open (ADRs 0015, 0017).
- The script claims the ticket by assigning it and adding `in-progress`, then runs `claude -p "/implement-ticket N" --worktree issue-N` with auto mode, `--max-budget-usd` and `--max-turns`, and never `--bare`.
- It starts a new ticket only when no factory PR is open. It resumes a ticket's session for `review:changes-requested` or `needs-rebase`.
- On a failed pass, it comments with the reason and the session id, swaps the labels, pushes a draft PR if there are commits, keeps the worktree, and **stops**.
- It uses the factory user's `GH_CONFIG_DIR` and leaves `ANTHROPIC_API_KEY` unset. When idle, it sleeps about 5 minutes and polls again.
- Tests run the script with `gh` and `claude` replaced by stubs on `PATH`.

**M1.5 `./factory review`** · blocked by M1.3, M1.4 · human · human merge
- It takes the oldest factory PR with a green `ci` and no verdict for its head commit, and runs `/review-pr` in a fresh session.
- After `review:approved`, it labels the PR `ready-for-human` if the ticket has `risk:human-merge`. Otherwise it runs `gh pr merge --auto --squash`, and labels the PR `ready-for-human` when `reviewDecision` is `REVIEW_REQUIRED` (ADR 0018).
- Before each pass it rebases `BEHIND` factory PRs with `gh pr update-branch --rebase`, and labels a conflicting one `needs-rebase`. It carries a verdict over a rebase only when the `git patch-id` is unchanged.
- After 3 review rounds or 2 CI failures, it labels the PR `ready-for-human`. Being behind `main` doesn't count as a CI failure.
- It ignores PRs not authored by the factory user. Tests use the same stubs as M1.4.

**M1.6 Agent conventions docs** · blocked by #35 · human · human merge
- The AGENTS.md files that #35 decides on, such as `frontend/AGENTS.md`, carry ADRs 0005–0006 and the UI rules from [Role graph & timeline UI](https://github.com/tyey/rolegraph/issues/13): self-explaining UI, palette and status colours, type scale and shared components.
- This must land before the first frontend factory ticket (M2.6).

**M1.7 Supervised first run** · blocked by M1.5 · HITL
- [ ] Label M2.1 `ready-for-agent` and watch both loops run it end to end: claim, red then green commits, PR, `ci`, verdict, and the merge path.
- [ ] Fix whatever broke, through human PRs, and repeat on M2.2 if needed.
- [ ] Decide whether the rest of M2 goes to the factory or is built by hand.

## M2 Walking skeleton

The shared foundations that every module builds on. When M2 is done, a module can be added by following a pattern that already exists at every layer and in every gate.

**M2.1 App factory and settings** · blocked by M1.7 · factory · human merge (new dependency)
- `create_app(settings)` builds the app. pydantic-settings reads `ROLEGRAPH_DATA_DIR`, `ROLEGRAPH_BACKUP_DIR`, `ROLEGRAPH_PORT`, `ROLEGRAPH_BACKUP_AT` and `ROLEGRAPH_REQUIRE_SEPARATE_BACKUP_DISK`. The data and backup dirs default to `.data/` (ADR 0009).
- The CORS middleware is gone. The app is same-origin through the Vite proxy and in the image.
- API tests use `TestClient(create_app(...))`, and `GET /api/health` still returns `ok`.

**M2.2 Problem details** · blocked by M2.1 · factory · auto
- Every error is `application/problem+json` with `status`, `title`, `detail`, `type: about:blank` and a kebab-case `code` (ADR 0013).
- A FastAPI request-validation error becomes 422 `validation-failed`, with `errors: [{pointer, code, detail}]` and JSON Pointers into the body, such as `#/steps/2/day`.
- The mapping from domain and application errors to problems lives only in `shared/api/errors.py`. An unknown path returns 404 `not-found`.

**M2.3 Persistence foundation** · blocked by M2.1 · factory · human merge (new dependency)
- The `shared` module has the domain → application → infrastructure → api layers. import-linter contracts enforce the layers and the module order of ADRs 0002 and 0014.
- SQLAlchemy 2.1 is synchronous on stdlib `sqlite3`, with foreign keys on. There is one shared `MetaData` and imperative `registry` (ADR 0004).
- One concrete unit of work commits once per use case. Ids are UUIDv7. A `Clock` port has a fake for tests. A version-column helper raises a stale-version error, which maps to 409 `stale-version` with `resource: {kind, id, version}`.
- A request dependency picks the real or the demo engine from the `rolegraph_demo=1` cookie. The demo engine sits on `<data dir>/demo/` (ADR 0011).

**M2.4 Migrations** · blocked by M2.3 · factory · human merge (migration)
- Alembic lives at the migration path that M0.8's CODEOWNERS names. Startup runs `upgrade head` on both databases before serving.
- The backend check gains migration drift: `alembic check` passes, and `upgrade head` from an empty database passes. Migrations are forward-only (ADR 0007).

**M2.5 OpenAPI quality test** · blocked by M2.2 · factory · auto
- A pytest over `/api/openapi.json` fails when an operation has no summary or description, when a request-schema field has no description, when a write has no example, or when an operation doesn't declare the problem responses it can return (ADR 0012).
- Each router's tag is its module's name (ADR 0005).

**M2.6 Frontend foundation** · blocked by M1.6, M1.7 · factory · human merge (new dependency)
- The Vite demo app is gone. Tailwind and shadcn/ui (Base UI) use the palette tokens from #13 (`--primary` indigo-600, `--destructive` red-600, `--success`, `--warning`, `--info`) and Inter at a 14px body.
- `src/features/` and `src/shared/` exist. oxlint bans deep imports into any feature (ADR 0005).
- React Compiler and strict TypeScript are on.

**M2.7 Router and Query** · blocked by M2.6 · factory · human merge (new dependency)
- TanStack Router uses file-based routes in `src/routes/`, and `routeTree.gen.ts` is committed and joins the drift check (ADR 0006).
- One QueryClient invalidates every query after any successful write (ADR 0005).

**M2.8 Generated client, error mapper and forms** · blocked by M2.5, M2.7 · factory · human merge (new dependency)
- Orval 8.46 (react-query + fetch + zod) generates `src/api/generated/` per OpenAPI tag from the committed `openapi.json`. The client joins the drift check. `typescript` is never overridden tree-wide ([#19](https://github.com/tyey/rolegraph/issues/19)).
- The backend emits timezone-aware datetimes, so the generated Zod schemas parse them.
- One error mapper sorts problems by `code` into FieldErrors, Conflict, NotFound and Unexpected. It has node unit tests for each `code`.
- One app-level `createFormHook` binds the shadcn Field parts and validates with Orval's Zod body schemas.

**M2.9 App shell** · blocked by M2.8 · factory · auto
- The app header has the product mark and name on the left, and Help and About on the right. A left sidebar has the search box over an empty Roles outline. The main area has the tab bar Role · Process · People · Role graph | Search · Lists, and each tab has a route and an empty state (#13).
- The product name and logo come from one place. Until #37 settles them, the placeholder is "Candidacy" with the check-in-circle mark, so no UI slice waits for #37.
- A Playwright journey opens each tab.

## M3 Lists & Roles

**M3.1 Catalog lists API** · blocked by M2.4, M2.5 · factory · human merge (migration)
- A seed migration creates the starting Step kinds, Channels, Document kinds and Parts.
- `GET` lists each catalog with usage counts. `POST` adds an entry, idempotent by client id (201, then 200 for the same content, then 409 `id-in-use` for different content). Renaming needs the current `version`.
- Merge and the delete refusal wait for M5.8, when something references the entries.

**M3.2 Lists page** · blocked by M3.1, M2.9 · factory · auto
- A segmented switch covers Step kinds, Channels, Document kinds and Parts. Each entry shows its usage count and renames in place, and "+ Add" adds one (#13).

**M3.3 Role graph API** · blocked by M2.4, M2.5 · factory · human merge (migration)
- Create and rename a Role, and add and remove a Role edge. A Role can have several parents, and the graph can have several roots.
- An edge that would make a cycle is refused with 422 and a stable `code`. `GET` returns the whole graph, read with `WITH RECURSIVE`.
- Deleting a Role with no edges and no Processes succeeds. The refusal for a referenced Role comes in M5.8.

**M3.4 Roles outline and Role page** · blocked by M3.3, M2.9 · factory · auto
- The outline shows the graph. A Role with several parents appears under each, marked "also under …".
- The Role page has rename in place, parent chips with "+ Add", specialisation chips with "+ Add specialisation" that searches or creates, and "Top-level Role" for a root. A cycle shows "That would make a loop between Roles".

**M3.5 Role graph tab** · blocked by M3.4 · factory · human merge (new dependency)
- React Flow with dagre lays the graph out, nodes can't be dragged, and the view re-fits after each edit.
- Chips hide or show each connected part of the graph, kept in `?hide=`. Dragging a Role's bottom handle onto another Role adds an edge, and an edge's trash icon removes it.

**C1 Risk-glob checkpoint** · blocked by M3.5 · HITL
- [ ] Count how often each risk glob held a PR in M2–M3, and decide whether to narrow the list (ADR 0018).

## M4 Companies, Agencies & People

**M4.1 Companies API** · blocked by M3.3 · factory · human merge (migration)
- Create, rename and delete a Company with aliases, and at most one Talent team.
- A create whose name or alias already belongs to another Company returns 409 `match-found` with `matches`. Re-sending with `not_the_same_as: [ids]` creates it and records the lasting "not the same" mark (ADR 0012).
- Creates are idempotent by client id (201, 200, 409 `id-in-use`).

**M4.2 Agencies API** · blocked by M4.1 · factory · human merge (migration)
- The same rules as M4.1, matching on the Agency's name.

**M4.3 People API** · blocked by M4.1 · factory · human merge (migration)
- Create a Person by name or as a placeholder known only by a description, then name them later. Add and remove Profile links.
- A Profile link that already belongs to another Person returns 409 `match-found`. A similar name comes back as a suggestion and never blocks. `not_the_same_as` records the mark, which is stored as a pair.
- Creates are idempotent by client id.

**M4.4 People tab** · blocked by M4.3, M2.9 · factory · auto
- People are one list for now. A card shows the avatar, Profile links that open in a new tab, and the Process count.
- A Person pane allows renaming or naming a placeholder and editing Profile links. A shared Profile link shows an amber duplicate banner with "Not the same". Merge waits for M5.8.

## M5 Processes & Timelines

The core of v1. `processes` sits above every module so far (ADR 0002).

**M5.1 Create and read a Process** · blocked by M3.1, M4.2, M4.3 · factory · human merge (migration)
- A Process is created for one Role and one Company, or with no Company while an Agency hasn't named it. It goes through at most one Agency, and its Origin Step with a Channel is created with it.
- It starts Open with Status Active. `GET` returns the Process, its Timeline and its `version`. Creates are idempotent by client id.

**M5.2 Status, close and reopen** · blocked by M5.1 · factory · human merge (migration)
- Set the Status to Active, On hold or Offer received while Open.
- Closing sets an Outcome. Accepted and Declined need Offer received, and Withdrawn needs anything else. Closing cancels the remaining Planned Steps. Reopening clears the Outcome.
- A rule broken returns 422 with a `code` and a pointer. A stale `version` returns 409.

**M5.3 Steps** · blocked by M5.1 · factory · human merge (migration)
- Add, edit and delete Steps with a Step kind, Planned/Done/Cancelled, a day (required once Done), an optional time and an optional end.
- A Closed Process can gain Done Steps but no Planned ones. The Origin can't be deleted. Undated Planned Steps keep the order the candidate sets.

**M5.4 Participants** · blocked by M5.3 · factory · human merge (migration)
- Add a Person as a Participant, with at most one per Process. Each says whom they spoke for, has one or more Parts and may be a Decision maker.
- A Step lists which Participants took part. Removing a Participant also removes them from its Steps.

**M5.5 Prep notes, Reflection and Feedback** · blocked by M5.4 · factory · human merge (migration)
- Prep notes on the Process and on a Step, and at most one Reflection per Step.
- A Step can have several Feedback entries. Each has the day it arrived and who gave it: a Participant, or the Company, its Talent team or the Agency.

**M5.6 Reclassify** · blocked by M5.1 · factory · auto
- Moving a Process to another Role keeps its Timeline, and a stale `version` returns 409.

**M5.7 Whole-Process create for agents** · blocked by M5.5 · factory · auto
- `POST /api/processes` takes a whole Process with its Timeline, Participants, Reflections, Feedback and Prep notes in one write. It refers to the Role, Company, Agency, Persons and Documents only by id (ADR 0012).
- A retry with the same content returns 200, and different content returns 409 `id-in-use`. An unknown referenced id returns 422 with a pointer.

**M5.8 Delete refusals and Merges** · blocked by M5.5 · factory · human merge (migration)
Probably three PRs: Roles and catalog entries; Companies and Agencies; Persons.
- Deleting a Role, Company, Agency, Person or catalog entry that a Process references returns 409 `referenced`, through the lower module's port (ADR 0002).
- Merge re-points every reference to the survivor in one transaction. A folded Company's name becomes an alias. A Person Merge lets each Process aggregate combine the Participants. "Not the same" marks pass to the survivor.

**M5.9 Process page** · blocked by M5.2, M5.6, M2.9 · factory · auto
- Role chip, Company name, the status pill as a Status dropdown, Close/Reopen offering only valid Outcomes, and "Move to another Role" in ⋯. Stat tiles and the Process prep notes card.
- The Role page lists Processes as cards with "This Role only / With specialisations", and closed ones fold into "History · N closed". A Process can be created from the Role page.

**M5.10 Timeline** · blocked by M5.9, M5.5 · factory · auto
- The Origin comes first, then dated Steps, then "not scheduled yet" with ▲▼ ordering. Cancelled Steps are dimmed and struck through.
- Clicking a tile edits it as a draft. ✕ discards, and ✓ or a click outside saves. The trash icon deletes after a warning, but never the Origin.
- The draft edits Prep notes, Reflection and Feedback. An Offer or Rejection Step suggests the Status or Outcome change with one click.

**M5.11 Participants on the Process page** · blocked by M5.10, M5.4 · factory · auto
- Participant cards with the side picker, Part chips (never removing the last one), "+ Part" and the Decision-maker toggle. "+ Add participant" picks a Person or creates one, offering a match first.
- The People tab now groups People by the organisation they spoke for, with filter chips, and a Person seen at two organisations appears in both groups.

**M5.12 Conflict compare** · blocked by M5.10 · factory · auto
- A 409 `stale-version` opens the side-by-side compare (Field · Before · Theirs · Yours). Fields only one side changed are kept, and a field both changed gets a pick. "Save merged version" and "Drop my change" (#13).

**M5.13 Merge in the UI** · blocked by M5.8, M4.4, M3.2 · factory · auto
- Merge from the Role page, the People tab (from the banner or by ticking two cards, then clicking the one to keep) and the Lists page.

## M6 Documents

**M6.1 Document store and upload** · blocked by M2.4 · factory · human merge (migration)
- A `DocumentStore` port (`put`, `open`, `exists`) has a filesystem adapter at `<data dir>/documents/sha256/<2 hex>/<digest>` and an in-memory fake (ADR 0003).
- An upload writes the file first, then the row, keyed by sha256. The same bytes twice give one Document. It records size, media type, Document kind, Sent/Received and optional Provenance.
- A GC removes files that have no row.

**M6.2 Documents on Steps** · blocked by M6.1, M5.3 · factory · human merge (migration)
- Attach a Document to a Step under a per-Step file name, detach it, and download it. Deleting a Step keeps its Documents.

**M6.3 Documents in the Step draft** · blocked by M6.2, M5.10 · factory · auto
- In the draft: pick or upload a Document, set Sent/Received and the file name, and detach.

## M7 Search

**M7.1 Full-text search API** · blocked by M5.5, M4.3 · factory · human merge (migration)
- An FTS5 index kept by triggers covers the text the candidate writes. A search returns hits grouped by kind, each with a highlighted snippet, its Process and its Status.

**M7.2 Search page** · blocked by M7.1, M5.10 · factory · auto
- The sidebar box and the Search tab share `?q=`. Clicking a Step hit opens its Process with the Step highlighted.

## M8 Backups, Restore, Graph export & Demo data

The `exchange` module (ADRs 0010, 0011). Its Backup and export code is a risk glob, so every backend slice here is *human merge*.

**M8.1 Backup and "Back up now"** · blocked by M6.2, M5.5 · factory · human merge
- A Backup is one zip with `rolegraph.sqlite3` from `VACUUM INTO`, `documents/`, a read-only `json/` mirror and `manifest.json` written last. It is written under a temp name and then renamed to `rolegraph-<utc>-manual.zip`.
- The manifest's sha256 values match the files. Demo data is never included.

**M8.2 Automatic and pre-migration Backups** · blocked by M8.1 · factory · human merge
- The unit of work stamps the last committed write. At `ROLEGRAPH_BACKUP_AT`, and at startup, a `daily` Backup is made if that stamp is newer than the last one. Only the 14 newest `daily` Backups are kept.
- Startup makes a `pre-migration-<rev>` Backup of the real database before `upgrade head`. Demo writes never count as a change.

**M8.3 Backup guard** · blocked by M8.2 · factory · human merge
- The guard trips when the backup dir isn't writable, when it is on the data dir's filesystem (only when the setting requires it), or when a change is more than 48 h old with no Backup after it.
- `/api/health` then reports `degraded`, and every page shows a red banner.

**M8.4 Restore** · blocked by M8.1 · factory · human merge
- From a listed Backup or an uploaded zip, in ADR 0010's five steps. A newer schema is refused, and a failure before the swap leaves live data untouched.

**M8.5 Backup and Restore in the UI** · blocked by M8.4, M8.3 · factory · auto
- "Back up now", the list of Backups and Restore, with a warning that Restore replaces everything. About shows the version, data location, last Backup, API docs and source. Where this lives in the UI is still open (see below).

**M8.6 Graph export** · blocked by M5.8, M6.2 · factory · human merge
- `GET /api/exchange/graph.graphml` returns GraphML that Gephi opens and Neo4j loads with APOC. Edge labels follow glossary relations (ADR 0010).

**M8.7 Demo data** · blocked by M8.5, M8.6, M7.2 · factory · human merge
- A deterministic seed, run through the use cases, creates Roles, Companies, an Agency, People, Processes in every Status and Outcome, and a few generated PDFs. Dates are relative to today (ADR 0011).
- Help → Demo mode sets the cookie and seeds on first use. Help → Reset demo data re-seeds. A "Demo" badge shows in the header, Backup and Restore are greyed out, and an empty outline offers "Explore with demo data".

## M9 MCP server

**M9.1 Read-only MCP server** · blocked by M7.1, M6.2 · factory · human merge (new dependency)
- `/mcp` is served over Streamable HTTP by the `mcp` SDK 2.x, in a top module `mcp` that has only an `api` layer. Its session manager runs in the app lifespan. Host and Origin are checked against a configured allowlist (ADR 0014).
- The six tools are `find`, `list_processes`, `get_process`, `get_role_graph`, `list_catalog` and `search`. Each returns compact JSON with ids and names, and the demo cookie picks Demo data.
- No tool writes.

## M10 v1 release

**M10.1 People-facing docs and the product name** · blocked by #35, #37, M8.7, M9.1 · human · human merge
- The README server runbook, demo mode and the agent's API and MCP connection, split across files as #35 decides.
- The product name and logo #37 decides replace the placeholder in the app shell, the README and the GitHub About text.

**M10.2 First release on the home server** · blocked by M10.1 · HITL
- [ ] Tag `v1.0.0` and check that `:v1.0.0` and `:latest` point at the tested `:sha-` image.
- [ ] Set up the server's `compose.yaml` with `ROLEGRAPH_BIND`, the data volume and the `/backups` bind mount on another disk, then pull and start it.
- [ ] Make a Backup, see it reach the laptop through Nextcloud, and Restore it once as a drill.

## M11 v2 Onboarding

ADR 0019. The app itself gains nothing: onboarding uses the v1 API, the MCP server and the manual Backup.

**M11.1 `/onboard` skill** · blocked by M10.2 · human · human merge
- `.claude/skills/onboard/SKILL.md` with `disable-model-invocation: true` holds every step and limit of ADR 0019: the sources, the LinkedIn opt-in, the draft in `~/.rolegraph/onboarding/`, the overview, the Backup before the first write, confirming each Process, and deleting the draft only on a yes.

**M11.2 `docs/onboarding.md`** · blocked by M11.1, #35, #37 · human · human merge
- The eight sections from [Onboarding skill & agent guide](https://github.com/tyey/rolegraph/issues/31). The guide links to the skill instead of repeating it. The README's "start with an agent" section links to the guide.

**M11.3 Test run on the human's own accounts** · blocked by M11.2 · HITL
- [ ] Run `/onboard` against real data. Check whether the browser can read LinkedIn's page text without screenshots, and how the "Jobs" label works.
- [ ] Adjust the skill's limits through a human PR. Record the findings without any real names or messages, because the repo is public.

## Still open

These are not settled by any merged decision. Each names the slices it affects.

- **#38 is blocked by #37.** `/implement-ticket` (M1.2) needs #38's ticket template, so the whole factory waits for the product name. Either drop that edge, or settle the template before the name.
- **#35 gates frontend factory work.** M1.6 carries the frontend conventions into the AGENTS.md files, and M2.6 waits for it.
- **Slicing.** This draft splits most capabilities into an API slice and a UI slice. ADR 0005 allows one vertical slice per module and feature. #38 decides, and it also decides what "backlog order" means for intake (M1.4).
- **M2 builder.** Factory pilot or by hand, decided at M1.7.
- **UI that [Role graph & timeline UI](https://github.com/tyey/rolegraph/issues/13) didn't design:**
  - where Companies and Agencies are edited, with their aliases and Talent team (M4)
  - how a Process is created: the entry point and the form (M5.9)
  - where Backup, Restore and the list of Backups live (M8.5)
  - what happens to Feedback from a Participant who is removed (M5.4)
- **Smaller choices left to their slices:**
  - the migration directory and the `exchange` paths that CODEOWNERS names (M0.8)
  - the flag names of the split `./check` modes (M0.2, M0.4)
  - how a create returns similar-name suggestions without blocking (M4.3)
  - which fields the search index covers (M7.1)
