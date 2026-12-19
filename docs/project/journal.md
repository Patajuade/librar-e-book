# Journal

**Current phase: [Phase 1](roadmap.md#phase-1--nx-workspace)** (Phase 0 done on 2026-12-18).

One entry per work session, most recent first. Format:

```markdown
### YYYY-MM-DD — <short title>

- Done: …
- Learned: …
- Next step: …
- Open questions: …
```

## Sessions

### 2026-12-18 — Phase 0: environment and repository

- Done:
  - The developer made the first commit on `main`, with the planning docs.
  - `main` is protected by the "Protect main" ruleset:
    - no deletion and no force push;
    - a pull request is required, with 0 approvals, since one developer works on the project;
    - nobody is on the bypass list.

    Head branches are deleted automatically after a merge.

  - GitHub now has labels (`area:*`, `type:test`), one milestone per phase, a private project board
    linked to the repository, and issues #1 to #7. Issues #6 and #7 are blocked by the Nx issue
    (#4).
  - [#1](https://github.com/Patajuade/librar-e-book/issues/1): Node 26 is pinned in `.nvmrc`
    ([PR #8](https://github.com/Patajuade/librar-e-book/pull/8)). Nx 24 supports Node 26.x
    according to its official compatibility matrix.
  - [#2](https://github.com/Patajuade/librar-e-book/issues/2): the .NET 10 SDK was upgraded to
    10.0.405. The `global.json` pin moved to Phase 3: according to its source, the `@nx/dotnet`
    analyzer fails on a `global.json` without any project file.
  - Commits in this repository use the GitHub noreply address.
  - Phase 0 validation:
    - `node -v` shows v26.15.1 in the repository.
    - `dotnet --list-sdks` lists 10.0.405.
    - `gh auth status` shows the developer signed in.
    - `docker version` shows client 29.9.2, but the engine did not answer: Docker Desktop was not
      running. The engine is needed from Phase 3.
- Learned:
  - Node runs the JavaScript tools here (npm, Nx, Vite), not the app in production.
  - fnm switches Node on `cd`. In PowerShell it replaces the `cd` alias, so `Set-Location` alone
    does not switch. `fnm install` can change fnm's default version.
  - A ruleset can require a pull request without any approval: "The pull request doesn't
    necessarily have to be approved, but it must be opened".
  - Conventional Commits: the colon follows the type directly (`docs: …`). Several small commits
    make a pull request easier to review.
  - The nx.dev pages come out empty when a script reads them. Their sources in the nrwl/nx
    repository can be read instead.
  - Git for Windows (`core.autocrlf=true`) checks files out with CRLF line endings, while the
    repository stores LF.
- Next step: Phase 1.
  - [#4](https://github.com/Patajuade/librar-e-book/issues/4): add Nx.
  - [#5](https://github.com/Patajuade/librar-e-book/issues/5): `.editorconfig`, `.gitignore` and
    Prettier. This issue also settles the line endings.
- Open questions, to decide before Phase 2 makes CI checks required:
  - The ruleset allows all three merge methods, and PR #8 used a merge commit. Keep all three, or
    choose one?
  - Must review conversations be resolved before a merge?

### 2026-12-18 — Decisions made

- Done: the developer answered the [decision checklist](decision-checklist.md), and the answers were
  applied.
  - Every ADR is `accepted`. ADR 0005 was rewritten: .NET 10 (LTS, already installed) instead of
    .NET 11; ADR 0006 follows with the Npgsql 10.x line; the new ADR 0011 records the hosting
    (Azure Container Apps and Neon, as in recip-e-book).
  - Product answers, in the [vision](vision.md#answered-questions-2026-12-18), the specs 0001 to 0004,
    the [data model](../architecture/data-model.md) and the [roadmap](roadmap.md): a third status,
    **Reading**; a genre picked by the person, with the book's Open Library subjects as suggestions;
    two year sorts on the shelf (year of first publication, year read, from a new `ReadAt` date);
    sign-up opened by a configuration setting while an account is made.
- Learned: why a single-page app ([ADR 0004](../decisions/0004-react-spa-with-vite.md)), and that
  recip-e-book is one too: an Angular browser build, served by the API with a fallback to
  `index.html`.
- Next step: [Phase 0](roadmap.md#phase-0--environment-and-repository): Node 26 with fnm, the GitHub
  board, the first commit by the developer, protecting `main`.
- Open questions: none at product level; the details are in each spec, under "Open questions".

### 2026-12-18 — Answers to the open questions

- Done: recorded the developer's answers in [vision.md](vision.md#answered-questions-2026-12-18):
  "arp" meant ADR; two statuses, To be read and Read; spines on the shelf, sorted by hand (drag and
  drop), by author, by genre or by year; English and French; accounts on request. Specs 0001 to 0004,
  the data model and the roadmap updated; ADR 0010 (translations) proposed.
- Found: Open Library has no readable genre per book (subjects are a free mix); WCAG 2.2 requires an
  alternative to dragging (2.5.7, level AA); the ARIA Authoring Practices have no drag-and-drop
  pattern.
- Next step: the developer ticks the [decision checklist](decision-checklist.md); then Phase 0.
- Open questions: in the checklist.

### 2026-12-18 — Research and plan

- Done:
  - Read recip-e-book (README, CLAUDE.md, commands guide, workflows, Dockerfile) to reuse its
    working method; what carries over is in [from-recip-e-book.md](../learning/from-recip-e-book.md).
  - Researched the market and the good practices of AI-assisted development:
    [ai-assisted-development.md](../research/ai-assisted-development.md).
  - Read the official docs of each tool of the planned stack and recorded the current versions:
    [stack-versions.md](../research/stack-versions.md).
  - Compared Open Library and Google Books: [book-apis.md](../research/book-apis.md).
  - Wrote the documentation structure, ADRs 0001 to 0009 (all `proposed`), the specs of the four
    MVP features, the roadmap and the agent instructions (`AGENTS.md`, `CLAUDE.md`, three skills).
- Found: since recip-e-book, .NET 11 (2026-11-10), PostgreSQL 19 (2026-11-19), React Router 8 and
  Nx 24 were released, and Node 26 became the latest LTS. ADRs 0005 and 0006 weigh the new
  versions.
- Next step: the developer reviews the ADRs, the specs and the open questions; then Phase 0.
- Open questions: see [vision.md](vision.md#open-questions).
