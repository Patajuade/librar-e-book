# Architecture overview

Target architecture, built on the ADRs it depends on (all accepted on 2026-12-18). Project and
folder names are checked when the Nx generators create them (Phases 1, 3 and 4).

## At run time

The browser talks to one origin: the ASP.NET Core API, which also serves the React build
([ADR 0009](../decisions/0009-one-container-image.md)). Only the API talks to Open Library's data
API ([ADR 0008](../decisions/0008-open-library-book-source.md)); the browser loads covers from
Open Library's cover server.

```mermaid
flowchart LR
  browser["Browser<br/>React single-page app"]

  subgraph container["One container image"]
    direction TB
    appfiles["React build<br/>static files"]
    api["ASP.NET Core API<br/>Minimal APIs, Identity cookie"]
  end

  db[("PostgreSQL<br/>accounts, book catalog,<br/>reading lists")]
  ol["Open Library<br/>search API"]
  covers["covers.openlibrary.org<br/>cover images"]

  browser -->|"/ (app files)"| appfiles
  browser -->|"/api (JSON, cookie)"| api
  browser -->|"cover images by ID"| covers
  api -->|"EF Core (Npgsql)"| db
  api -->|"HTTPS, User-Agent with contact,<br/>timeout, cache"| ol
```

## From the code to production

```mermaid
flowchart LR
  pc["Developer PC<br/>Nx workspace,<br/>PostgreSQL in Docker Compose"]
  gh["GitHub<br/>pull request into main"]
  ci["GitHub Actions CI<br/>format, lint, test, build<br/>(affected projects)"]
  image[("ghcr.io<br/>container image")]
  host["Azure Container Apps<br/>with Neon PostgreSQL"]

  pc -->|git push| gh --> ci
  ci -->|"main is green (Phase 9)"| image -->|"deploy (Phase 9)"| host
```

CI exists from Phase 2; the image and the deployment arrive in Phase 9. The hosting choice is
[ADR 0011](../decisions/0011-hosting-azure-container-apps-neon.md).

## Folders (target)

```
librar-e-book/
├── README.md                  ← for humans: what, why, where to read more
├── AGENTS.md                  ← for every coding agent
├── CLAUDE.md                  ← imports AGENTS.md, adds Claude Code specifics
├── .claude/skills/            ← session-start, session-end, record-decision
├── docs/                      ← see docs/README.md
├── apps/
│   ├── web/                   ← React app (Vite), Phase 4
│   ├── api/                   ← ASP.NET Core API, Phase 3
│   └── api-tests/             ← integration tests (xUnit, Testcontainers), Phase 3
└── libs/
    └── web/                   ← React libraries, created when a feature needs them
        ├── accounts/          ← feature, data-access
        ├── books/             ← search: feature, data-access, ui
        ├── library/           ← list and shelf: feature, data-access, ui
        └── shared/            ← ui, util, api-types (generated from OpenAPI)
```

## Principles

Carried over from recip-e-book, where they worked; each can be revisited with an ADR.

- **Frontend layers** (an [Nx convention](https://nx.dev/docs/features/enforce-module-boundaries)
  enforced with tags): `feature` (routed pages), `ui` (presentational components, props only),
  `data-access` (all calls to the API, TanStack Query hooks), `util` (pure helpers, types).
  Components never call `fetch` themselves: data goes through `data-access`.
- **Backend vertical slices**: one folder per feature, one file per use case (endpoint, request,
  handler, response). Entities never leave the API: it returns DTOs.
- **Queries and commands kept apart**: a query never changes data and returns a projection; a
  command validates its own input model, changes entities and saves.
- **No premature abstraction**: no generic repository over EF Core.
- **Errors** follow ProblemDetails (RFC 9457).
- **Dates** are stored and returned in UTC; the UI converts them to local time.
- **Outside data is untrusted**: text from Open Library is rendered as text, never as HTML.

## Nx tags (proposed)

| Tag                | Can import                             |
| ------------------ | -------------------------------------- |
| `type:app`         | anything                               |
| `type:feature`     | `feature`, `data-access`, `ui`, `util` |
| `type:data-access` | `data-access`, `util`                  |
| `type:ui`          | `ui`, `util`                           |
| `type:util`        | `util`                                 |

Scopes (`scope:accounts`, `scope:books`, `scope:library`, `scope:shared`) are set when the libraries
exist; `scope:shared` imports no other scope.
