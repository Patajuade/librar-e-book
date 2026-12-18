---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# React single-page app with Vite, React Router and TanStack Query

## Context and Problem Statement

How do we build the React frontend, knowing that the backend is a C# API (learning goal) and that
every page of a personal library sits behind a sign-in?

Facts, as read on 2026-12-18:

- React's docs: "If you want to build a new app or website with React, we recommend starting with a
  framework" (Next.js App Router, React Router, Expo…). They also allow building from scratch "if
  your app has constraints not well-served by existing frameworks, you prefer to build your own
  framework, or you just want to learn the basics of a React app"
  ([creating a React app](https://react.dev/learn/creating-a-react-app)).
- From scratch, React's docs list the build tools Vite, Parcel and Rsbuild, the routers React Router
  and TanStack Router, and for REST APIs TanStack Query, SWR and RTK Query. They warn that "fetching
  data directly in components can lead to slower loading times due to network request waterfalls"
  and recommend "prefetching data in router loaders"
  ([build from scratch](https://react.dev/learn/build-a-react-app-from-scratch)).
- React's latest version is 19.3 (2026-09-09, [versions](https://react.dev/versions)).
- React Router's latest version is 8.5.5. It has three modes; Data Mode "adds data loading, actions,
  pending states and more" for those who "want data features but also want to have control over
  bundling, data, and server abstractions" ([modes](https://reactrouter.com/start/modes)).
  React's docs still name "React Router (v7)": check the migration notes when installing.
- Microsoft's "ASP.NET Core with React" template uses the Vite CLI
  ([tutorial](https://learn.microsoft.com/en-us/visualstudio/javascript/tutorial-asp-net-core-with-react)).

## Decision Drivers

- Learn React itself in depth, with the patterns React's docs recommend (router loaders, server
  state library).
- One backend: the C# API. No second server to run, secure and deploy.
- Same origin for the app and the API, so cookie authentication stays simple (ADR 0007, ADR 0009).

## Considered Options

1. A Vite single-page app, React Router in Data Mode, TanStack Query.
2. React Router in Framework Mode with `ssr: false` (SPA mode).
3. Next.js.
4. A Vite single-page app with TanStack Router.

## Decision Outcome

Chosen option: "1", because the build output is static files the API can serve (one origin, one
deployment), Data Mode brings the loaders React's docs recommend while leaving the bundling to
Vite and Nx, and TanStack Query is already familiar, so the learning effort goes to routing with
data, React 19 and the React Compiler.

### Consequences

- Good, because the API serves the app: no CORS, no cross-site cookies.
- Good, because each library is named by React's own docs.
- Bad, because there is no server rendering; a private library behind a sign-in does not need it
  for search engines.
- Bad, because loaders and TanStack Query must be combined with care (who fetches, who caches): to
  learn in Phase 4.

### Confirmation

Phase 4 validation; the React app builds to static files that the API serves (Phase 9).

## Pros and Cons of the Options

### React Router Framework Mode, SPA mode

- Good, because it is a framework React's docs recommend, and `ssr: false` produces an `index.html`
  to serve as a SPA ([SPA mode](https://reactrouter.com/how-to/spa)).
- Bad, because it still needs a dependency on `@react-router/node` and its own Vite plugin, and the
  Nx generator's support for it (`--useReactRouter`) is not documented in detail. To revisit if
  route modules and type generation become wanted.

### Next.js

- Good, because it is the first framework React's docs list.
- Bad, because it brings a Node.js server next to the C# API: two backends for one app.

### TanStack Router

- Good, because React's docs name it too.
- Bad, because nothing in this project needs it over React Router, and React Router's modes give a
  path to a framework later.

## More Information

- React Compiler is stable (v1.0, 2025-10-07) and installs with Vite
  ([installation](https://react.dev/learn/react-compiler/installation)): evaluated in Phase 4.
