---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# One Nx monorepo for the React app and the .NET API

## Context and Problem Statement

The project has a React frontend and a C# API. Do they live in one repository, and with which tool
to run their tasks?

Facts, as read on 2026-12-18:

- Nx 24.1.1 is the latest stable release (2026-12-03, [releases](https://github.com/nrwl/nx/releases)).
- The `@nx/react:application` generator uses Vite by default (`--bundler`, default `"vite"`), and
  "When choosing `vite` as the bundler, your unit tests will be set up with `vitest`"
  ([generators](https://nx.dev/docs/technologies/react/generators)).
- `@nx/dotnet` detects .NET projects; recip-e-book used it from Nx 22. Its doc pages came back empty
  on 2026-12-18: to read again in Phase 1.
- `npx nx configure-ai-agents` sets up the Nx MCP server, agent files and skills
  ([AI setup](https://nx.dev/docs/getting-started/ai-setup)).
- "Nx comes with a generic mechanism for expressing constraints on project dependencies: tags"
  ([module boundaries](https://nx.dev/docs/features/enforce-module-boundaries)).

## Decision Drivers

- The developer already knows Nx: the effort goes to React, C#, CI/CD and Docker.
- CI should only test what a change can break.
- One repository keeps a feature's frontend, backend and docs in one pull request.

## Considered Options

1. One Nx monorepo with `@nx/react` and `@nx/dotnet`.
2. One repository, no monorepo tool: npm scripts for the frontend, the `dotnet` CLI for the API.
3. Two repositories.

## Decision Outcome

Chosen option: "1", because it is familiar, it runs both technologies in one task graph, and
`nx affected` keeps CI fast.

### Consequences

- Good, because `nx affected` runs only the checks a change can break.
- Good, because tags and module boundaries keep the frontend layers apart.
- Bad, because Nx adds a layer between the developer and Vite or MSBuild; when something breaks, it
  must be understood too.
- Bad, because recip-e-book hit an `@nx/dotnet` bug (v23.3.0 crashed the project graph on a
  `global.json` without any `.csproj`): follow the plugin's documented setup order.

### Confirmation

`nx graph` shows the React app, the API and the test projects (Phase 3 and 4 validations).
