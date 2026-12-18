---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# Azure Container Apps and Neon for hosting

## Context and Problem Statement

The app ships as one container image ([ADR 0009](0009-one-container-image.md)) backed by
PostgreSQL 18 ([ADR 0006](0006-postgresql-and-ef-core.md)). Where does it run? The roadmap planned
this choice for Phase 9; the developer made it on 2026-12-18.

What recip-e-book recorded when it chose the same platforms
([README, decisions of 2026-11-15 to 2026-12-11](https://github.com/Patajuade/recip-e-book#decisions)),
with the official pages it cited:

- Azure Container Apps has a monthly free grant ("The first 180,000 vCPU-seconds, 360,000
  GiB-seconds, and 2 million requests per subscription per month are free"), a France Central
  region, scale to zero, and HTTPS at its ingress
  ([pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/),
  [ingress](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview)).
- Neon has a permanent free plan with PostgreSQL 18 in Frankfurt
  ([regions](https://neon.com/docs/introduction/regions)). The app uses Neon's pooled connection
  string; migrations use the direct one
  ([connection pooling](https://neon.com/docs/connect/connection-pooling)).
- Trade-off noted there: after a quiet while, the app scales to zero and the next visit waits for a
  container to start.
- recip-e-book runs this way in production, with one app and one Neon project per environment, and
  deploys from GitHub Actions.

## Decision Drivers

- A platform already understood, so Phase 9 teaches continuous deployment rather than a new cloud.
- A free tier large enough for a personal project.
- An Azure deployment fits a .NET portfolio.

## Considered Options

1. Azure Container Apps for the app, Neon for PostgreSQL, as in recip-e-book.
2. Another platform, to learn something new.
3. Decide in Phase 9.

## Decision Outcome

Chosen option: "1", the developer's choice on 2026-12-18, because the platform is known, it runs
recip-e-book today, and its free grants cover a personal project.

### Consequences

- Good, because Phase 9 can reuse recip-e-book's deployment workflow as a model, and focus on
  understanding it.
- Good, because PostgreSQL 18 is available on Neon, which matches ADR 0006.
- Bad, because the developer learns no new platform.
- Bad, because the first visit after a quiet while is slow (scale to zero).
- To check in Phase 9: whether both projects share the Azure subscription and the free grant
  ("per subscription per month"); the state of the Azure subscription, since recip-e-book noted
  that a free trial must be upgraded to pay-as-you-go or Azure disables it.

### Confirmation

Phase 9 validation: a merge into `main` reaches a running environment on Azure Container Apps
without a manual step.

## More Information

The prices and limits above are those recip-e-book read in November 2026: read the official pages
again in Phase 9 before relying on them.
