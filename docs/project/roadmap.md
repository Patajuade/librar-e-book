# Roadmap

Each phase teaches something and ends with a **validation**: a check anyone can run to see that the
phase is done. Phases are ordered so that safety nets (CI, tests) exist **before** the features, an
improvement over recip-e-book, where CI arrived in its ninth phase (see
[from-recip-e-book.md](../learning/from-recip-e-book.md)).

Tasks are GitHub issues since 2026-12-18: one [milestone](https://github.com/Patajuade/librar-e-book/milestones) per phase, one issue
per task, labels `area:frontend`, `area:backend`, `area:infra`, `area:ci`, `area:docs` and
`type:test`, and a project board. The task lists below give the plan; the issues track the work.

**Current phase: Phase 2** (Phase 0 done on 2026-12-18, Phase 1 on 2026-12-19). Progress is tracked in
[journal.md](journal.md).

## Phase 0 — Environment and repository

**Done on 2026-12-18** (see the [journal](journal.md)).

- **Learn**: one Node version per project with fnm and `.nvmrc`; GitHub Projects, milestones and
  labels; protecting `main` with a ruleset.
- **Tasks**
  - Install Node 26 LTS with fnm (the machine's default Node is 18.12.0). Check that Nx 24 supports
    it before pinning it. Done in [#1](https://github.com/Patajuade/librar-e-book/issues/1).
  - .NET 10 SDK ([ADR 0005](../decisions/0005-dotnet-version.md)): install the latest 10.0 patch. Done:
    10.0.405. The `global.json` pin moved to Phase 3 ([#2](https://github.com/Patajuade/librar-e-book/issues/2)).
  - Create the project board, the milestones and the labels with `gh`. Done.
  - First commit on `main`: this documentation, by the developer. Done.
  - Protect `main`: pull request required; required CI checks are added in Phase 2. Done: the
    "Protect main" ruleset.
- **Validation**: `node -v`, `dotnet --list-sdks`, `docker version` and `gh auth status` show the
  expected versions; the board lists the Phase 1 issues.

## Phase 1 — Nx workspace

**Done on 2026-12-19** (see the [journal](journal.md)).

- **Learn**: what Nx adds to npm scripts (project graph, inferred tasks, cache, `affected`); tags
  and module boundaries.
- **Tasks**
  - Add Nx to the existing repository following the
    [installation page](https://nx.dev/docs/getting-started/installation) (`npx nx@latest init`),
    or create a workspace with `npx create-nx-workspace@latest`: decide after reading both pages.
    Done with `nx init`, run by the developer, in [#4](https://github.com/Patajuade/librar-e-book/issues/4)
    ([PR #10](https://github.com/Patajuade/librar-e-book/pull/10)).
  - `.editorconfig`, `.gitignore` and Prettier from the official templates. Done in
    [#5](https://github.com/Patajuade/librar-e-book/issues/5)
    ([PR #11](https://github.com/Patajuade/librar-e-book/pull/11)), with a `.gitattributes` for LF
    line endings.
  - Run `npx nx configure-ai-agents` ([AI setup](https://nx.dev/docs/getting-started/ai-setup)):
    Nx MCP server and agent skills. Merge what it writes into `AGENTS.md` and `CLAUDE.md`. Done for
    Claude Code only in [#6](https://github.com/Patajuade/librar-e-book/issues/6)
    ([PR #13](https://github.com/Patajuade/librar-e-book/pull/13)); the Nx plugin is installed at
    project scope.
  - Fill the "Commands" section of `AGENTS.md`; start `docs/guides/commands.md`. Done in
    [#7](https://github.com/Patajuade/librar-e-book/issues/7)
    ([PR #12](https://github.com/Patajuade/librar-e-book/pull/12)).
- **Validation**: `nx graph` opens; `git status` is clean after the commit.

## Phase 2 — Continuous integration

- **Why this early**: the 2025 DORA report found that AI adoption "does continue to have a negative
  relationship with software delivery stability", and that without "strong automated testing,
  mature version control practices, and fast feedback loops", more changes lead to instability
  ([Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)).
- **Learn**: GitHub Actions (workflows, jobs, steps, triggers); `nx affected`; least-privilege
  `GITHUB_TOKEN` permissions; pinning actions to a commit SHA, or the newer workflow lockfile
  (`gh actions-lock`, [docs](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies));
  Dependabot.
- **Tasks**
  - CI workflow: format check, lint, test, build of the affected projects, on each pull request and
    on `main`.
  - Dependabot for GitHub Actions and npm, the ecosystems that exist now
    ([#17](https://github.com/Patajuade/librar-e-book/issues/17)). The others are added with their
    files, in Phase 3 and Phase 9.
  - Make the CI check required on `main`.
- **Validation**: a pull request with a formatting error is red; once fixed, it is green and can be
  merged.

## Phase 3 — Backend foundations

- **Learn**: the ASP.NET Core hosting model, dependency injection, middleware, configuration;
  Minimal APIs (`MapGroup`, `TypedResults`); OpenAPI; ProblemDetails; EF Core migrations with
  PostgreSQL; Docker Compose; integration tests with `WebApplicationFactory` and Testcontainers;
  picking the .NET SDK with `global.json`.
- **Tasks**
  - API and test projects from `dotnet new` templates, detected by `@nx/dotnet`.
  - `global.json` for the .NET 10 SDK, in the same pull request as the first `.csproj`
    ([#2](https://github.com/Patajuade/librar-e-book/issues/2)): the `@nx/dotnet` analyzer fails on a `global.json` without any project
    file.
  - `/health`, the OpenAPI document and a UI to browse it.
  - `compose.yaml` with PostgreSQL; connection string in user secrets.
  - `DbContext`, first migration.
  - Request localization: the API answers in English or French (`.resx` files).
  - Integration test base on a PostgreSQL container; CI runs it.
  - Dependabot: add the `nuget`, `dotnet-sdk` (`global.json`) and `docker-compose` ecosystems.
- **Validation**: the API starts, `/health` answers 200, the tests pass locally and in CI.

## Phase 4 — Frontend foundations

- **Learn**: an Nx React app with Vite; React Router in data mode (loaders, actions, pending
  states); TanStack Query; Tailwind CSS; the dev server proxy; Vitest and Testing Library;
  TypeScript types generated from the OpenAPI document; translations with react-i18next
  ([ADR 0010](../decisions/0010-internationalization.md)); React Compiler (evaluate).
- **Tasks**
  - Generate the React app (`@nx/react:application`, Vite).
  - Layout, router, Tailwind, query client.
  - English and French with a language switch; a CI check for missing keys; the app sends
    `Accept-Language` to the API.
  - Proxy `/api` to the API in development.
  - Types generated from the API's OpenAPI document, checked in CI.
  - First component test; CI runs it.
- **Validation**: `nx serve` shows the layout and a page displays the API's health through the proxy.

## Phase 5 — Accounts

Spec: [0001-accounts.md](../specs/0001-accounts.md). Decision: [ADR 0007](../decisions/0007-cookie-authentication-identity.md).

- **Learn**: ASP.NET Core Identity; cookies (`HttpOnly`, `Secure`, `SameSite`); CSRF and
  antiforgery; OWASP password and login-error advice; rate limiting; protected routes in React;
  sign-up closed by default, accounts made on request.
- **Validation**: every acceptance criterion of spec 0001 passes, each covered by a test.

## Phase 6 — Find a book

Spec: [0002-book-search.md](../specs/0002-book-search.md). Decision: [ADR 0008](../decisions/0008-open-library-book-source.md).

- **Learn**: calling an external API from .NET (`HttpClient` through `IHttpClientFactory`), headers,
  timeouts and failures; caching; testing against a fake external API; search-as-you-type in React.
- **Validation**: every acceptance criterion of spec 0002 passes.

## Phase 7 — My reading list

Spec: [0003-reading-list.md](../specs/0003-reading-list.md).

- **Learn**: EF Core relationships and per-user filtering; mutations and cache updates with
  TanStack Query; filters kept in the URL; a genre field that offers suggestions and accepts free
  text (the [combobox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)).
- **Validation**: every acceptance criterion of spec 0003 passes.

## Phase 8 — The interactive bookshelf

Spec: [0004-bookshelf.md](../specs/0004-bookshelf.md).

- **Learn**: CSS 3D transforms and `perspective`
  ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms/Using_CSS_transforms));
  `prefers-reduced-motion`; keyboard navigation from the
  [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/patterns/grid/); drag and drop
  with an alternative that needs no dragging
  ([WCAG 2.5.7](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)), the library
  chosen with an ADR; saving an order chosen by hand; testing a custom widget's accessibility.
- **Validation**: every acceptance criterion of spec 0004 passes, with the mouse and with the
  keyboard only.

## Phase 9 — Container image and continuous deployment

Decisions: [ADR 0009](../decisions/0009-one-container-image.md) (one image) and
[ADR 0011](../decisions/0011-hosting-azure-container-apps-neon.md) (Azure Container Apps and Neon).

- **Learn**: multi-stage Dockerfiles, `.dockerignore`, the .NET images (port 8080, the non-root `app`
  user), publishing to ghcr.io, GitHub environments and secrets, migrations at deployment; Azure
  Container Apps and Neon, starting with the points ADR 0011 leaves to check.
- **Tasks**
  - Dependabot: add the `docker` ecosystem for the Dockerfile.
- **Validation**: a merge into `main` reaches a running environment without a manual step on the
  server.

## Ideas, not planned

Met during the research; each needs the developer's request before it becomes a phase.

- **Passkeys**: ASP.NET Core Identity supports them since .NET 10
  ([docs](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/passkeys/?view=aspnetcore-10.0)).
- **Google Books** as a second catalog (an API key and its attribution rules, see
  [book-apis.md](../research/book-apis.md)).
- **End-to-end tests** with Playwright (the default e2e runner of the Nx React generator).
