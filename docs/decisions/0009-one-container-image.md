---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# One container image: the API serves the React build

## Context and Problem Statement

How do the React app and the C# API reach production, knowing that the developer wants to learn
Docker and that cookie authentication is simplest on one origin (ADR 0007)?

Facts, as read on 2026-12-18:

- Docker's build best practices: use multi-stage builds, choose a small base image from a trusted
  source, exclude files with `.dockerignore`, "use `USER` to change to a non-root user" when a
  service can run without privileges, and pin base image versions
  ([best practices](https://docs.docker.com/build/building/best-practices/)).
- .NET images listen on port 8080 by default since .NET 8, because port 80 "is a privileged port"
  ([port change](https://learn.microsoft.com/en-us/dotnet/core/compatibility/containers/8.0/aspnet-port)),
  and include a non-root user named `app` that can be opted into
  ([app user](https://learn.microsoft.com/en-us/dotnet/core/compatibility/containers/8.0/app-user)).
- The .NET SDK can also build an image without a Dockerfile, with `dotnet publish /t:PublishContainer`
  ([containers overview](https://learn.microsoft.com/en-us/dotnet/core/containers/overview)).
- recip-e-book ships one image built in three stages (Node build of the frontend, `dotnet publish`,
  ASP.NET Core runtime running as `app`), and it runs in production.

## Decision Drivers

- Learn Docker by writing and understanding a Dockerfile.
- One origin for the app and the API.
- One thing to build, scan, version and deploy.

## Considered Options

1. One image from a multi-stage Dockerfile; ASP.NET Core serves the React build.
2. Two images (a web server for the static files, the API) behind a reverse proxy.
3. One image built by the .NET SDK (`PublishContainer`), without a Dockerfile.
4. The React build on a static host, the API elsewhere (two origins).

## Decision Outcome

Chosen option: "1", because a hand-written multi-stage Dockerfile is the best Docker lesson, and
one image gives one origin with nothing else to configure.

### Consequences

- Good, because no CORS and no cross-site cookies.
- Good, because the image tested in CI is the image deployed.
- Bad, because the app and the API scale and deploy together; fine for this project.

### Confirmation

Phase 9: the image builds in CI, runs as a non-root user, and serves both `/` and `/api/health`.

## Pros and Cons of the Options

### Two images behind a reverse proxy

- Good, because each part can be deployed on its own; a common setup in companies.
- Bad, because it adds a proxy to configure for one origin. Could be a later Docker Compose exercise.

### SDK container publishing

- Good, because no Dockerfile to maintain.
- Bad, because the React build still needs Node, and the developer would learn less about images.

### Two origins

- Bad, because cookies would cross sites (`SameSite=None`) and CORS would have to be configured.
