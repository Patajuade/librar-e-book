# Stack versions

Checked on **2026-12-18** on each project's official page. Versions move fast: check again when a
phase starts, and update this page in the same pull request.

## Latest releases

| Tool                                  | Version                                                                | Released                | Support                                                                              | Source                                                                                                  |
| ------------------------------------- | ---------------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| React                                 | 19.3.0                                                                 | 2026-09-09              | —                                                                                    | [react.dev/versions](https://react.dev/versions)                                                        |
| React Compiler                        | v1.0 (stable)                                                          | 2025-10-07              | —                                                                                    | [react.dev/blog](https://react.dev/blog)                                                                |
| React Router                          | 8.5.5                                                                  | —                       | —                                                                                    | [reactrouter.com](https://reactrouter.com/start/modes)                                                  |
| TanStack Query (React)                | not stated on the pages read; "compatible with React v18+"             | —                       | —                                                                                    | [installation](https://tanstack.com/query/latest/docs/framework/react/installation)                     |
| Nx                                    | 24.1.1                                                                 | 2026-12-03              | —                                                                                    | [GitHub releases](https://github.com/nrwl/nx/releases)                                                  |
| Node.js                               | 26.15.1 ("Latest LTS"); 24.24.0 and 22.24.0 also LTS                   | —                       | "Production applications should only use _Active LTS_ or _Maintenance LTS_ releases" | [nodejs.org](https://nodejs.org/en/about/previous-releases)                                             |
| .NET                                  | 11.0.1 (STS)                                                           | 11.0: 2026-11-10        | until 2028-11-14                                                                     | [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)           |
| .NET                                  | 10.0.16 (LTS)                                                          | 10.0: 2025-11-11        | until 2028-11-14                                                                     | same                                                                                                    |
| C#                                    | 15 (default for `net11.0`)                                             | with .NET 11            | —                                                                                    | [What's new in .NET 11](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview)     |
| EF Core                               | 11                                                                     | November 2026           | —                                                                                    | [What's new in EF Core 11](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-11.0/whatsnew) |
| Npgsql.EntityFrameworkCore.PostgreSQL | 11.0.0 (targets .NET 11); 10.0.4 on the 10.x line                      | page updated 2026-11-20 | —                                                                                    | [NuGet](https://www.nuget.org/packages/Npgsql.EntityFrameworkCore.PostgreSQL)                           |
| PostgreSQL                            | 19.0                                                                   | 2026-11-19              | until 2031-11-19                                                                     | [versioning](https://www.postgresql.org/support/versioning/)                                            |
| PostgreSQL                            | 18.7                                                                   | 18: 2025-09-25          | until 2030-11-14                                                                     | same                                                                                                    |
| i18next                               | 27.2.15                                                                | 2026-12-18 ("18 Dec")   | —                                                                                    | [GitHub releases](https://github.com/i18next/i18next/releases)                                          |
| react-i18next, react-intl             | not readable (npm answered 403; react-i18next lists no GitHub release) | —                       | —                                                                                    | to check in Phase 4                                                                                     |
| Lingui                                | 6.13.0                                                                 | 2026-12-11              | —                                                                                    | [GitHub releases](https://github.com/lingui/js-lingui/releases)                                         |
| MADR (ADR template)                   | 4.0.0                                                                  | 2024-09-17              | —                                                                                    | [adr.github.io/madr](https://adr.github.io/madr/)                                                       |

Nx 24 supports Node 26.x, 24.x and ^22.13.0, according to the table that Nx calls "the official
compatibility matrix" ([Nx with Node.js](https://nx.dev/docs/technologies/node/introduction),
[source](https://github.com/nrwl/nx/blob/52e0c309/astro-docs/src/content/docs/technologies/node/introduction.mdoc)):
the project pins Node 26 in `.nvmrc`. The repository has nx 24.1.1 as a dev dependency, added by
`nx init` ([#4](https://github.com/Patajuade/librar-e-book/issues/4)); its install script is denied
in `allowScripts`, since npm 11 blocks dependency install scripts by default
([npm install-scripts](https://docs.npmjs.com/cli/v11/commands/npm-install-scripts)). Prettier
3.10.3 is pinned exactly, as its [install page](https://prettier.io/docs/install) advises ([#5](https://github.com/Patajuade/librar-e-book/issues/5)).

The project uses .NET 10 (LTS, [ADR 0005](../decisions/0005-dotnet-version.md)), so the 10.x line of
the Npgsql provider, and PostgreSQL 18 ([ADR 0006](../decisions/0006-postgresql-and-ef-core.md)). The
newer releases in the table are kept for reference. The latest .NET 10 SDK is 10.0.405, with the
10.0.16 runtime, released on 2026-12-08
([official release metadata](https://builds.dotnet.microsoft.com/dotnet/release-metadata/releases-index.json)).

## On the developer's machine (2026-12-18)

| Tool       | Installed                                                        | Note                                                                                                                                                                          |
| ---------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Node.js    | 18.12.0 (system default); 24.22.0 and 26.15.1 through fnm 1.39.0 | `.nvmrc` pins `26`: fnm switches to 26.15.1 on `cd` into the repository                                                                                                       |
| npm        | 9.6.7 with Node 18; 11.21.3 with Node 26                         | comes with Node                                                                                                                                                               |
| .NET SDK   | 9.0.319, 10.0.402 and 10.0.405                                   | .NET 10 is the project's line ([ADR 0005](../decisions/0005-dotnet-version.md)); `global.json` pins it in Phase 3 ([#2](https://github.com/Patajuade/librar-e-book/issues/2)) |
| Docker     | 29.9.2, Compose v5.6.1                                           |                                                                                                                                                                               |
| GitHub CLI | 2.102.0                                                          |                                                                                                                                                                               |
| Git        | 2.37.1.windows.1                                                 |                                                                                                                                                                               |
| Python     | not installed                                                    | not needed by the stack                                                                                                                                                       |

## To check when the phase starts

- Phase 3: the `@nx/dotnet` docs. The nx.dev pages come out empty when a script reads them; their
  sources are in the [nrwl/nx repository](https://github.com/nrwl/nx/tree/master/astro-docs/src/content/docs).
- Phase 4: React Router 8's migration notes (React's docs still name v7); TanStack Query's major
  version; the react-i18next version and its React 19 support.
- Phase 8: a drag-and-drop library for React, with its accessibility support.
