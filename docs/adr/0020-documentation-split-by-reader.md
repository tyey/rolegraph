# Documentation is split by reader, and AGENTS.md holds the current rules

> Amends ADR 0016 (a spec conflict stops the loops) and ADR 0018 (AGENTS.md and CLAUDE.md files are risk paths).

Each fact has **one home**, chosen by who reads it. Other documents link to that home and don't repeat it.

| Document | Reader | Holds |
|---|---|---|
| `README.md` | visitors, people who run rolegraph, the developer | What rolegraph is, with one line on Demo data for trying it out. Short "Run it at home", "Start with an agent" and "Development" sections that each link to their guide. "How this repo is built". Contributing and License. |
| `docs/self-hosting.md` | whoever runs the server | The server runbook: compose, `ROLEGRAPH_BIND`, the `/backups` bind mount, Nextcloud External Storage plus a client sync as the off-server copy, the Docker SSH context, upgrades from release tags, Restore. |
| `docs/onboarding.md` | a candidate onboarding with their own agent | The guide outlined in [Onboarding skill & agent guide](https://github.com/tyey/rolegraph/issues/31), including the Demo data cookie for a trial run (ADR 0012). It links to the skill rather than repeating it (ADR 0019). |
| `docs/factory.md` | the developer, as the factory's operator | One-time setup (factory user, PAT, ruleset), starting and stopping `./factory implement` and `./factory review`, and what to do with each label the factory hands back. |
| `AGENTS.md` (root) | every coding agent: the factory's and interactive ones | A lean index: what the project is, the commands that aren't obvious, the repo-wide rules nothing else enforces, and pointers with clear triggers to `CONTEXT.md`, `docs/adr/`, the per-folder AGENTS.md files and `docs/agents/`. |
| `backend/AGENTS.md`, `frontend/AGENTS.md` | coding agents working in that stack | That stack's current rules. Backend: the conventions from ADRs 0002–0004 and the API contract from ADRs 0012–0013. Frontend: the conventions from ADRs 0005–0006 and the UI rules (self-explaining UI, palette and status colours, type scale, shared components). |
| `CONTEXT.md` | everyone | The glossary, and nothing else. |
| `docs/adr/` | anyone asking "why" | Each decision with its options and consequences. |
| `.claude/skills/*/SKILL.md` | the agent running the skill | The only copy of that agent's steps and limits, such as `/onboard` and the factory's skills. |

**AGENTS.md holds the rule; the ADR holds the why.** A per-folder AGENTS.md states each current rule in a line or two, as an instruction, and links its ADR. Agents follow the rules without reading ADRs. A rule that a check already enforces (import-linter, oxlint, mypy, a test) gets one line naming the check, not its details. Changing a rule means a new or amending ADR plus an edit to that line.

**Loading.** Claude Code reads `CLAUDE.md`, so each folder with an `AGENTS.md` also has a `CLAUDE.md` containing only `@AGENTS.md`, as the root already does. A folder's rules then load only when an agent works in that folder.

**No folder READMEs.** `backend/README.md`, `frontend/README.md` (the Vite template) and `docs/README.md` are deleted. Commands live in the root README and the scripts, conventions in each folder's AGENTS.md, and GitHub already lists `docs/`.

**The backlog writes the documents.** The files exist from now on as stubs that name their reader. Each one is filled in by the backlog ticket that builds what it describes. Every implementation ticket carries a **Docs** line naming the files and sections it updates, and the implementer updates them in the same PR.

**The reviewer checks documents and specs.** The review pass (ADR 0015) also checks:

- that every document on the ticket's Docs line is up to date. A stale or missing update is an ordinary `review:changes-requested`.
- that the code agrees with the specs: the PRD, the ADRs, the AGENTS.md rules and the `CONTEXT.md` terms. A **spec conflict** is not sent back to the implementer. The reviewer labels the PR `ready-for-human` and comments naming the spec and the code that disagree, and the loops stop as on a failed pass. The human then accepts a spec change or asks for a code change.

An implementer that finds its ticket conflicts with a spec hands it back as `needs-info` (ADR 0015).

**Risk paths.** `**/AGENTS.md` and `**/CLAUDE.md` join the CODEOWNERS risk globs (ADR 0018), so a changed rule always reaches the human, as an ADR change already does.

## Considered Options

- **One full handbook in the root AGENTS.md.** Rejected: every session would load both stacks' rules.
- **The factory's working rules in the root AGENTS.md.** Rejected: they would be a second copy of the factory's skills.
- **ADRs as the only home of a rule, with AGENTS.md as pointers.** Rejected: agents would open several ADRs and find the rule among rejected options.
- **Config as the only home, with AGENTS.md covering only what no check enforces.** Rejected: agents would learn a rule only when a check fails.
- **The whole server runbook in the README**, as the map first suggested, **or only the rarer jobs in a separate runbook.** Rejected: the README would mix visitors, self-hosters and developers, or setup would be split across two files.
- **A user guide in the README.** Rejected: the UI explains itself, and Help points to `CONTEXT.md` ([Role graph & timeline UI](https://github.com/tyey/rolegraph/issues/13)).
- **A `docs/README.md` index.** Rejected: it repeats the folder listing.
- **Factory usage only in `./factory --help`, or in the README.** Rejected: setup is a one-time checklist that help text can't hold, and the README already explains the design.
- **A docs sweep at the end of each milestone.** Rejected: documents would be wrong between sweeps, while agents read them on every ticket.
- **Stopping the loops on any document drift, or keeping the implementer out of documents.** Rejected: the factory would stop on routine updates. Only a conflict with a spec needs the human's call.

## Consequences

- The ticket template gains a Docs line, and the review checklist (`.claude/skills/review-pr/checklist.md`) gains the document and spec checks.
- The first slice in each stack fills in that stack's AGENTS.md. The image and compose slice fills in `docs/self-hosting.md`, the factory slice `docs/factory.md`, and the v2 slice `docs/onboarding.md`.
- A spec conflict stops the factory until the human decides, so vague or outdated specs cost a stop.
- The CODEOWNERS file written in the factory's first slice must list `**/AGENTS.md` and `**/CLAUDE.md`.
