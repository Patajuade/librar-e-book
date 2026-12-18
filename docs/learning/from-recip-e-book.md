# What we keep from recip-e-book, and what we change

[recip-e-book](https://github.com/Patajuade/recip-e-book) is the developer's previous AI-assisted
project (Angular, ASP.NET Core, PostgreSQL, Nx, deployed on Azure Container Apps and Neon). It was
read on 2026-12-18 to reuse what worked.

## Kept: the working method

- **Teaching mode**: small steps, every concept explained, the developer writes parts of the code.
- **Official docs only**: follow and cite the tool's docs; ask when they are unclear; never guess a
  flag. Its README noted that its own plan "was written from memory" and had to be verified: this
  plan was written from pages read on 2026-12-18, with their links.
- **One issue, one branch, one pull request**; Conventional Commits in English; the agent never
  merges.
- **Conversation in French, everything written in English.**
- **A session log** with done, learned, next step and open questions.

## Kept: technical choices that worked

- Nx with `@nx/dotnet` for the API next to the frontend.
- Minimal APIs organized by feature, one file per use case, queries and commands kept apart, no
  generic repository.
- EF Core with PostgreSQL, integration tests on a real PostgreSQL started by Testcontainers.
- ASP.NET Core Identity with a cookie, rate limiting on sign-in and sign-up.
- One container image in which the API serves the frontend; actions pinned to a commit SHA in CI.
- TypeScript types generated from the API's OpenAPI document, checked in CI.
- .NET 10 (LTS) and PostgreSQL 18 ([ADR 0005](../decisions/0005-dotnet-version.md),
  [ADR 0006](../decisions/0006-postgresql-and-ef-core.md)).
- Hosting on Azure Container Apps and Neon
  ([ADR 0011](../decisions/0011-hosting-azure-container-apps-neon.md)), with the free-trial pitfall
  below in mind.

## Pitfalls it recorded

- `@nx/dotnet` v23.3.0 crashed the project graph on a `global.json` without any `.csproj`: follow
  the plugin's setup order.
- The local API answered 500 to everything because the PostgreSQL container had stopped (restart
  policy `no`); it suggested `restart: unless-stopped` in `compose.yaml`.
- The Azure free trial ends 30 days after sign-up; the subscription must be upgraded or Azure
  disables it, and the app with it.

## Changed, and why

| recip-e-book                                                        | librar-e-book                                                                                         | Why                                                                                     |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| One README of about 190 KB: plan, stack, decisions, log, agent rules | A short README, `AGENTS.md`, and `docs/` split by purpose                                             | Claude Code advises under 200 lines per instruction file ([ADR 0002](../decisions/0002-agent-instructions-in-agents-md.md)) |
| `CLAUDE.md` only                                                    | `AGENTS.md` for every agent, imported by `CLAUDE.md`                                                  | The cross-tool format the market adopted ([ADR 0002](../decisions/0002-agent-instructions-in-agents-md.md)) |
| Decisions as a dated list in the README                             | One ADR per decision (MADR)                                                                            | Findable, linkable, replaced explicitly ([ADR 0001](../decisions/0001-record-decisions-with-madr.md)) |
| Agent procedures in the README                                      | Skills that load only when used                                                                        | [Claude Code skills](https://code.claude.com/docs/en/skills)                            |
| Features described in issues                                        | Specs with numbered acceptance criteria, before code                                                   | Each criterion becomes a test the agent can run ([specs](../specs/README.md))          |
| CI in Phase 9                                                       | CI in Phase 2, before any feature                                                                       | DORA 2025 on AI and stability ([roadmap](../project/roadmap.md#phase-2--continuous-integration)) |
| Angular                                                             | React                                                                                                   | The developer's learning goal                                                           |
