# Librar-e-book

A little bookworm project: an online library where I keep the books I **want to read**, am
**reading** and **have read**, the read ones shown as spines on an interactive bookshelf.

It is also a **playground** to learn React, C#, CI/CD, Docker and AI-assisted development, the way
they are practiced professionally.

> **Status (2026-12-18): planning.** No code yet. The plan, the research and the decisions (accepted
> on 2026-12-18) are in [docs/](docs/README.md). The next step is [Phase 0](docs/project/roadmap.md#phase-0--environment-and-repository).

## What the app will do (first version)

- **Accounts**, made on request to start with: sign in, sign out. Each person only sees their own books.
- **Find a book** in an external catalog ([Open Library](https://openlibrary.org/developers/api)) and add it to my library.
- **Three statuses**: To be read, Reading and Read. A book moves from one to another, and gets a
  genre I choose.
- **Interactive bookshelf**: the books I have read, as spines on shelves, arranged by hand (drag and
  drop) or sorted by author, genre, year of publication or year read.
- **English and French**, switched without reloading.
- **Classic list**: all my books, filtered by status.

Details and acceptance criteria: [docs/specs/](docs/specs/README.md).

## Planned stack

| Part     | Choice                                                                | Decision                                                          |
| -------- | --------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Monorepo | Nx (`@nx/react`, `@nx/dotnet`)                                        | [ADR 0003](docs/decisions/0003-nx-monorepo.md)                    |
| Frontend | React 19 single-page app with Vite, React Router, TanStack Query      | [ADR 0004](docs/decisions/0004-react-spa-with-vite.md)            |
| Backend  | ASP.NET Core Minimal APIs, C#, .NET 10 (LTS)                          | [ADR 0005](docs/decisions/0005-dotnet-version.md)                 |
| Data     | PostgreSQL 18 with EF Core (Npgsql provider), in Docker locally       | [ADR 0006](docs/decisions/0006-postgresql-and-ef-core.md)         |
| Accounts | ASP.NET Core Identity, cookie authentication                          | [ADR 0007](docs/decisions/0007-cookie-authentication-identity.md) |
| Books    | Open Library, called by the backend only                              | [ADR 0008](docs/decisions/0008-open-library-book-source.md)       |
| Delivery | One container image (the API serves the React build), GitHub Actions | [ADR 0009](docs/decisions/0009-one-container-image.md)            |
| Languages | react-i18next in the app, ASP.NET Core localization in the API       | [ADR 0010](docs/decisions/0010-internationalization.md)           |
| Hosting  | Azure Container Apps for the image, Neon for PostgreSQL               | [ADR 0011](docs/decisions/0011-hosting-azure-container-apps-neon.md) |

Every choice above was **accepted** on 2026-12-18, after I read its decision record (my answers:
[docs/project/decision-checklist.md](docs/project/decision-checklist.md)). A change of mind gets a
new record that supersedes the old one.

## Documentation

| I want to…                                    | Read                                                                   |
| --------------------------------------------- | ---------------------------------------------------------------------- |
| Understand the project and its goals          | [docs/project/vision.md](docs/project/vision.md)                       |
| See the plan, phase by phase                  | [docs/project/roadmap.md](docs/project/roadmap.md)                     |
| Know where we are                             | [docs/project/journal.md](docs/project/journal.md)                     |
| Understand why something was chosen           | [docs/decisions/](docs/decisions/README.md)                            |
| Know how we work with an AI coding agent      | [docs/guides/working-with-ai.md](docs/guides/working-with-ai.md)       |
| Read the research behind the plan             | [docs/research/](docs/README.md#research)                              |

Coding agents start with [AGENTS.md](AGENTS.md).
