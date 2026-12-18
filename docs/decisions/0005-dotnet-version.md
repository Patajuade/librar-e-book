---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# .NET 10 for the API

## Context and Problem Statement

recip-e-book runs on .NET 10, the current LTS. .NET 11 came out on 2026-11-10. Which version does
a project started on 2026-12-18 use?

Facts, as read on 2026-12-18:

- Support policy ([.NET support](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)):
  "LTS releases get free support and patches for three years. STS releases get free support and
  patches for two years."
  - .NET 10: LTS, released 2025-11-11, latest patch 10.0.16, **end of support 2028-11-14**.
  - .NET 11: STS, released 2026-11-10, latest patch 11.0.1, **end of support 2028-11-14**.
- C# 15 is "the default language version for projects that target .NET 11", with union types and
  closed hierarchies among its features
  ([What's new in .NET 11](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview)).
- The PostgreSQL provider `Npgsql.EntityFrameworkCore.PostgreSQL` has a stable 11.0.0 for .NET 11,
  and its 10.x line is still maintained (10.0.4)
  ([NuGet](https://www.nuget.org/packages/Npgsql.EntityFrameworkCore.PostgreSQL)).
- Microsoft Learn now shows the .NET 11 version of ASP.NET Core pages by default; the .NET 10
  versions say "This isn't the latest version of this article".
- On this machine: SDK 10.0.402 is installed, not 11.

## Decision Drivers

- A long-term-support release, the kind the support policy gives three years of patches.
- A proven combination: the version recip-e-book runs in production.
- A mature ecosystem of packages.
- Learn C# with a recent version.

## Considered Options

1. .NET 10 (LTS).
2. .NET 11 (STS).

## Decision Outcome

Chosen option: ".NET 10", the developer's choice on 2026-12-18, because it is the LTS release, it is
already installed, it runs recip-e-book in production, and its packages have had a year to mature.

### Consequences

- Good, because what works in recip-e-book (Identity, EF Core with Npgsql, Testcontainers, the
  container images) works here at the same version.
- Good, because every package supports it today.
- Bad, because C# 15 and the .NET 11 features are not available; the project uses the C# version
  that ships with .NET 10.
- Bad, because Microsoft Learn opens on the .NET 11 version of each page: the agent switches every
  doc link to `view=aspnetcore-10.0`, and checks that a feature exists in 10 before using it.
- Neutral: support ends on 2028-11-14 either way; the project moves to the next LTS before then.

### Confirmation

`global.json` pins the .NET 10 SDK; CI installs the same SDK from it; doc links in pull requests
point to the 10.0 version of each page.

## Pros and Cons of the Options

### .NET 11 (STS)

- Good, because C# 15, EF Core 11, and docs that open on the right version.
- Bad, because its ecosystem was five weeks old, and it differs from the version proven in
  recip-e-book.

## More Information

The agent recommended .NET 11 in the first draft of this ADR, for C# 15 and the identical end of
support; the developer chose the LTS.
