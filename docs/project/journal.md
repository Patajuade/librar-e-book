# Journal

**Current phase: planning done; next is [Phase 0](roadmap.md#phase-0--environment-and-repository).**

One entry per work session, most recent first. Format:

```markdown
### YYYY-MM-DD — <short title>

- Done: …
- Learned: …
- Next step: …
- Open questions: …
```

## Sessions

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
