# rolegraph

A personal knowledge graph of the recruitment processes I take part in.

rolegraph keeps the state and history of every hiring process, a record of each
interview, and the people involved, so they can be looked up later.

## Model (planned)

Processes are organised as a tree of roles:

```
Software Engineer                 ← role family (root)
├── AI Software Engineer          ← specialization (branch)
│   ├── Acme Corp — timeline      ← one process per company (leaf)
│   └── Globex — timeline
└── Java Software Engineer
    └── Initech — timeline
```

Each leaf is a timeline of stage changes and interviews. People (recruiters,
interviewers, hiring managers) are linked to the processes they took part in.

## Stack

| Part       | Tech                                   | Folder                     |
|------------|----------------------------------------|----------------------------|
| Backend    | Python, FastAPI, uv                    | [`backend/`](backend/)     |
| Frontend   | React, TypeScript, Vite                | [`frontend/`](frontend/)   |
| Docs       | Design notes and specs                 | [`docs/`](docs/)           |

## How this repo is built (planned)

rolegraph is designed to be built by a small software factory. AI coding agents implement the backlog, separate agents review their work, and GitHub enforces the merge gates. The design is settled in the decision records linked below. It isn't running yet: CI and the factory's setup are the first tickets in the backlog.

```mermaid
flowchart LR
    T["Ticket labelled<br/>ready-for-agent"] --> I["Implement agent<br/>tests first, then code"]
    I --> PR["Pull request"]
    PR --> CI{"CI gates<br/>green?"}
    CI -- yes --> R["Review agent"]
    R -- changes requested --> I
    R -- approved --> K{"Touches a<br/>risk file?"}
    K -- no --> M["Auto-merge<br/>into main"]
    K -- yes --> H["Human reviews<br/>and merges"]
```

- **Tickets.** I write the backlog as GitHub issues with acceptance criteria and dependencies. Labelling one `ready-for-agent` hands it to the factory ([ADR 0015](docs/adr/0015-factory-two-ralph-loops.md)).
- **Implement.** A loop picks the next ready ticket and starts a fresh Claude Code session in its own git worktree. For each acceptance criterion, a tester agent writes failing tests and an implementer agent makes them pass. The implementer isn't allowed to change those tests. The PR opens only once the local checks pass ([ADR 0015](docs/adr/0015-factory-two-ralph-loops.md)).
- **Merge gates.** One CI workflow runs the same `./check` scripts as the laptop. Each module needs at least 80% line and branch coverage, and mutation testing checks that the domain tests really catch bugs. CI also runs lint, types, import rules, generated-client and migration drift checks, end-to-end journeys and a Docker image smoke test. A single required check, `ci`, must pass on a branch that is up to date with `main` ([ADR 0007](docs/adr/0007-quality-gates-per-module-coverage.md), [ADR 0008](docs/adr/0008-mutation-testing-makes-coverage-meaningful.md), [ADR 0017](docs/adr/0017-ci-workflow-and-image-publishing.md)).
- **Review.** A second loop gives each green PR to a fresh review agent that shares nothing with the implementer. It checks the diff against the ticket and a test checklist, then marks the PR approved or sends it back ([ADR 0015](docs/adr/0015-factory-two-ralph-loops.md)).
- **Merge.** An approved PR that touches no risk file merges automatically once `ci` passes. Risk files are database migrations, backup and export formats, CI config, the factory's own scripts and skills, the decision records, the glossary and dependency lock files. They are listed in CODEOWNERS, so GitHub itself requires my approval before they merge ([ADR 0016](docs/adr/0016-review-loop-merges-low-risk-prs.md), [ADR 0018](docs/adr/0018-factory-user-ruleset-and-codeowners-risk-gate.md)).
- **Safety.** The factory works as its own GitHub user with a narrow token. It can't change settings, push to `main` or edit the CI workflows. When a ticket fails, the factory hands it back to me and stops, rather than moving on to the next one. Releases are tagged by hand, so nothing the factory merges reaches real data until I cut a release ([ADR 0015](docs/adr/0015-factory-two-ralph-loops.md), [ADR 0018](docs/adr/0018-factory-user-ruleset-and-codeowners-risk-gate.md), [ADR 0009](docs/adr/0009-home-server-docker-runtime.md)).

The design itself was worked out in the open. The [wayfinder map](https://github.com/tyey/rolegraph/issues/1) tracks every design question as an issue. Decisions are recorded in [`docs/adr/`](docs/adr/), and the domain language is in [`CONTEXT.md`](CONTEXT.md).

## Development

Backend (http://localhost:8000, API docs at `/docs`):

```bash
cd backend
uv sync
uv run uvicorn app.main:app --reload
```

Frontend (http://localhost:5173):

```bash
cd frontend
npm install
npm run dev
```

Tests:

```bash
cd backend && uv run pytest
```

## Running (planned)

These are decided but not built yet. See ADRs 0009–0011 in [`docs/adr/`](docs/adr/).

- **Develop**: `./dev` starts the backend with reload and Vite together. Data goes to a gitignored `.data/` in the checkout.
- **Run at home**: one Docker image on a server on your LAN, with no login, so keep it off the internet. Set `ROLEGRAPH_BIND` to the server's LAN address, then `docker compose pull && docker compose up -d` with the root `compose.yaml`. Bind-mount `/backups` to a disk other than the data volume, for example a folder that Nextcloud shows as External Storage.
- **Backups**: one is made automatically for each day with a change, and the last 14 of those are kept. "Back up now" Backups, and the ones made before upgrades and Restores, are kept forever. Restore replaces all data.

## Demo mode (planned)

To show rolegraph to someone, or to try it without entering your own data, open **Help → Demo mode**. That browser then sees a made-up set of Roles, Companies, People and Processes, kept wholly apart from your real data, which other devices keep seeing. You can edit the demo data freely, and **Help → Reset demo data** puts it back. Backups don't include demo data. A fresh install offers "Explore with demo data" next to "Add your first Role".

## Contributing

The repository is public to read. Pull requests are accepted only from
collaborators invited by the maintainer. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
