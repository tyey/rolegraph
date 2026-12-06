# rolegraph

A personal, single-user tracker of interview processes, organised as a graph of roles. Backend: FastAPI (`backend/`). Frontend: React + TypeScript (`frontend/`). How to run the project is in [`README.md`](README.md).

## Where the rules live

- **Domain terms**: [`CONTEXT.md`](CONTEXT.md). Name every domain concept with its glossary term, in code, tests, issues and commits.
- **Stack rules**: `backend/AGENTS.md` and `frontend/AGENTS.md`, loaded when you work in that folder. Each rule links to its ADR.
- **Why a rule exists**: [`docs/adr/`](docs/adr/). Read the ADRs that touch an area before changing how it works.
- **Which document holds which fact**: [ADR 0020](docs/adr/0020-documentation-split-by-reader.md). Update a fact in its one home and link to it from elsewhere.

## Specs win

The specs are the PRD, the ADRs, the AGENTS.md rules and `CONTEXT.md`. When the work in front of you would contradict one of them, stop and ask the human which should change.

## Agent skills

### Issue tracker

Issues live in GitHub Issues on tyey/rolegraph (`gh` CLI), including the wayfinder map and its sub-issues. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: a root `CONTEXT.md` plus `docs/adr/`. See `docs/agents/domain.md`.
