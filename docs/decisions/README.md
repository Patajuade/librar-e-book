# Decisions

Each significant choice is recorded as an **Architecture Decision Record** (ADR): "a justified
design choice that addresses a functional or non-functional requirement that is architecturally
significant" ([adr.github.io](https://adr.github.io/)). We use the
[MADR 4.0](https://adr.github.io/madr/) template: [adr-template.md](adr-template.md).

- File name: `NNNN-title-with-dashes.md`, numbered in order.
- Status: `proposed` until the developer approves it, then `accepted`. A decision that replaces
  another sets the old one to `superseded by ADR-NNNN`; nothing is deleted.
- Facts about tools link to their official pages, as read on the ADR's date.

| ADR                                               | Decision                                                                | Status   |
| ------------------------------------------------- | ----------------------------------------------------------------------- | -------- |
| [0001](0001-record-decisions-with-madr.md)        | Record decisions as ADRs with MADR                                      | accepted |
| [0002](0002-agent-instructions-in-agents-md.md)   | Agent instructions in AGENTS.md, documentation split by purpose         | accepted |
| [0003](0003-nx-monorepo.md)                       | One Nx monorepo for the React app and the .NET API                      | accepted |
| [0004](0004-react-spa-with-vite.md)               | React single-page app with Vite, React Router and TanStack Query        | accepted |
| [0005](0005-dotnet-version.md)                    | .NET 10 for the API                                                     | accepted |
| [0006](0006-postgresql-and-ef-core.md)            | PostgreSQL 18 with EF Core and the Npgsql provider                      | accepted |
| [0007](0007-cookie-authentication-identity.md)    | Cookie authentication with ASP.NET Core Identity                        | accepted |
| [0008](0008-open-library-book-source.md)          | Open Library as the book catalog, called by the backend                 | accepted |
| [0009](0009-one-container-image.md)               | One container image: the API serves the React build                     | accepted |
| [0010](0010-internationalization.md)              | English and French with react-i18next and ASP.NET Core localization     | accepted |
| [0011](0011-hosting-azure-container-apps-neon.md) | Azure Container Apps and Neon for hosting                               | accepted |
| [0012](0012-protect-main-merge-commits.md)        | Protect main: pull requests, merge commits only, resolved conversations | accepted |
| [0013](0013-nx-claude-code-plugin.md)             | Nx plugin for Claude Code, installed at project scope                   | accepted |
| [0014](0014-lock-workflow-actions.md)             | Lock the GitHub Actions dependencies with a workflow lockfile           | accepted |
