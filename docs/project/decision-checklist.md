# Decision checklist

> **Answered by the developer and applied on 2026-12-18.** Every ADR below is `accepted` (ADR 0005
> was rewritten for .NET 10, and ADR 0011 records the hosting); the product answers are in the
> [vision](vision.md#answered-questions-2026-12-18) and the specs. This page stays as the record of
> the answers.

Written on 2026-12-18 for the developer to tick. Tick **one box per question** (`[ ]` → `[x]`),
and add a comment under any question if needed. At the next session, the agent applies the answers:
ADR statuses become `accepted` or the ADR is rewritten, and the specs lose their open questions.

"Recommended" is the agent's proposal; each link explains the options and the reasons.

## Architecture decisions

### 1. How we record decisions — [ADR 0001](../decisions/0001-record-decisions-with-madr.md)

- [x] One ADR per decision with the MADR template (recommended: the ADR practice you want to learn)
- [ ] A dated list in the README, as in recip-e-book

### 2. Agent instructions and docs layout — [ADR 0002](../decisions/0002-agent-instructions-in-agents-md.md)

- [x] A short `AGENTS.md` imported by `CLAUDE.md`, skills for procedures, docs split by purpose (recommended)
- [ ] One large README as the single source of truth, as in recip-e-book

### 3. Monorepo — [ADR 0003](../decisions/0003-nx-monorepo.md)

- [x] Nx with `@nx/react` and `@nx/dotnet` (recommended: already familiar, fast CI with `affected`)
- [ ] One repository without a monorepo tool
- [ ] Two repositories

### 4. Frontend — [ADR 0004](../decisions/0004-react-spa-with-vite.md)

- [x] Vite single-page app, React Router in Data Mode, TanStack Query (recommended: one backend, one origin)
- [ ] React Router in Framework Mode, SPA mode
- [ ] Next.js (a Node.js server next to the C# API)

### 5. .NET version — [ADR 0005](../decisions/0005-dotnet-version.md)

- [ ] .NET 11 (recommended: same end of support as .NET 10, 2028-11-14; C# 15; docs default to 11)
- [x] .NET 10 (already installed, proven in recip-e-book, ecosystem one year older + LTS)

### 6. Database — [ADR 0006](../decisions/0006-postgresql-and-ef-core.md)

- [x] PostgreSQL 18, revisited with the hosting in Phase 9 (recommended)
- [ ] PostgreSQL 19 now

### 7. Authentication — [ADR 0007](../decisions/0007-cookie-authentication-identity.md)

- [x] ASP.NET Core Identity with a cookie, same origin (recommended: Microsoft's advice for browser apps)
- [ ] Identity bearer tokens kept by the React app
- [ ] An external OpenID Connect provider (Microsoft Entra ID or another)

### 8. Book catalog — [ADR 0008](../decisions/0008-open-library-book-source.md)

- [x] Open Library, called by the API (recommended: no key, no display constraints, the API can identify itself)
- [ ] Google Books (API key, "powered by Google" logo, results not reordered)
- [ ] Both from the start

### 9. Delivery — [ADR 0009](../decisions/0009-one-container-image.md)

- [x] One image from a hand-written multi-stage Dockerfile; the API serves the React build (recommended)
- [ ] Two images behind a reverse proxy
- [ ] An image built by the .NET SDK, without a Dockerfile

### 10. Translations — [ADR 0010](../decisions/0010-internationalization.md)

- [x] react-i18next with JSON files, ASP.NET Core localization in the API (recommended: no compile step, typed keys)
- [ ] Lingui (source text in the code, extract and compile steps)
- [ ] react-intl (ICU messages)

## Product questions

### 11. Where does a book's genre come from? — [book-apis.md](../research/book-apis.md#genres-and-subjects)

- [ ] The person chooses it for each book (recommended: Open Library's subjects mix genres, themes and lists)
- [ ] Taken from Open Library's subjects
- [X] Both: Open Library's subjects as suggestions, the person picks

### 12. What does "sort by year" mean? — [spec 0004](../specs/0004-bookshelf.md)

- [ ] The year of first publication
- [ ] The year the book was read
- [X] Both, as two sorts

### 13. A "currently reading" status? — [spec 0003](../specs/0003-reading-list.md)

- [ ] No: To be read and Read only
- [x] Yes, a third status

### 14. How is an account created on request? — [spec 0001](../specs/0001-accounts.md)

- [x] A configuration switch opens sign-up while the account is made, then closes it, as in recip-e-book (recommended: proven, simple)
- [ ] A command run by the developer creates the account

### 15. Hosting — needed in [Phase 9](roadmap.md#phase-9--container-image-and-continuous-deployment) only

- [ ] Decide in Phase 9 (recommended)
- [x] Azure Container Apps and Neon again, as in recip-e-book
- [ ] Another platform, to learn something new
