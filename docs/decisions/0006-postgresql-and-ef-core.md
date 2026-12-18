---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# PostgreSQL 18 with EF Core and the Npgsql provider

## Context and Problem Statement

The app stores accounts, a shared catalog of books and each person's reading list. Which database,
and which version?

Facts, as read on 2026-12-18:

- PostgreSQL supports "a major version for 5 years after its initial release"
  ([versioning](https://www.postgresql.org/support/versioning/)):
  - 19.0, released 2026-11-19, supported until 2031-11-19;
  - 18.7, first released 2025-09-25, supported until 2030-11-14.
- EF Core's PostgreSQL provider is `Npgsql.EntityFrameworkCore.PostgreSQL`; its 10.x line (10.0.4)
  matches .NET 10, chosen in [ADR 0005](0005-dotnet-version.md)
  ([NuGet](https://www.nuget.org/packages/Npgsql.EntityFrameworkCore.PostgreSQL)).
- recip-e-book chose PostgreSQL after comparing it with MongoDB, and ran PostgreSQL 18 in Docker and
  on Neon with the Npgsql provider.

## Decision Drivers

- Relational data: users, books, the link between them with a status.
- Code-first migrations with EF Core (already familiar), learned further with C#.
- The same engine locally (Docker), in tests (Testcontainers) and in production.

## Considered Options

1. PostgreSQL 18.
2. PostgreSQL 19.
3. SQLite.

## Decision Outcome

Chosen option: "PostgreSQL 18", because it is a known-good combination with the Npgsql provider and
with Neon, the hosting chosen in [ADR 0011](0011-hosting-azure-container-apps-neon.md), and it is
supported until 2030-11-14. The major version is reconsidered in Phase 9, before any real data
exists, when moving to 19 costs nothing.

### Consequences

- Good, because local, test and production databases run the same engine.
- Good, because the developer reuses the Docker Compose and Testcontainers setup understood in
  recip-e-book.
- Bad, because PostgreSQL 19's novelties are not used; none is needed for the MVP.

### Confirmation

`compose.yaml` and the Testcontainers image use the same major version; checked in Phase 3.

## Pros and Cons of the Options

### PostgreSQL 19

- Good, because it has the longest support (2031).
- Bad, because its support by the hosting platforms we may use is not verified yet.

### SQLite

- Good, because it needs no server.
- Bad, because the production database would differ from the one in development and tests.
- Bad, because SQLite allows "only one writer at any instant in time" and needs a persistent disk
  next to a single instance of the API ([sqlite.org](https://www.sqlite.org/whentouse.html)): the
  reason recip-e-book left it before its first deployment.
