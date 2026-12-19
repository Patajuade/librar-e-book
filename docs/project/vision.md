# Vision

## Pitch

An online library. People record the books they **want to read**, are **reading** and **have read**.
The books they have read stand as spines on an **interactive bookshelf**, which they arrange as they
like; a **classic list** shows everything. Books come from an existing external catalog, so nobody
types a title, an author or a cover by hand. The interface is in **English and French**.

The developer's request, on 2026-12-18 (kept in French, as written):

> _« Dans ce projet, j'aimerais une bibliothèque en ligne. Les gens renseigneraient les livres qu'ils
> veulent lire, doivent lire, ont lu. J'aimerais que la vue soit une bibliothèque interactive qui
> affiche les livres lus de la personne. Il faudrait aussi une vue en liste classique. Il faudrait du
> coup pouvoir récupérer les livres depuis une API externe qui existe potentiellement déjà. Il
> faudrait un système d'authentification aussi. On peut commencer par ça. »_

Answers given the same day, after the first plan:

> _« Pour les livres à lire, on peut juste faire un statut "to be read", retire la notion
> d'obligatoire. Pour l'ordre des livres, on peut laisser l'utilisateur les trier comme il le
> souhaite : en drag and drop, par auteur, par genre, par année... Il faudrait montrer les tranches.
> Pour la langue, on peut faire anglais et français. L'inscription peut se faire sur demande pour
> commencer. »_

## First version (MVP)

| Feature           | What it means                                                                                                            | Spec                                                  |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| Accounts          | Accounts made on request; sign in, sign out; each person sees only their books                                           | [0001](../specs/0001-accounts.md)                     |
| Find a book       | Search an external catalog by title or author, see covers, add a book                                                    | [0002](../specs/0002-book-search.md)                  |
| My reading list   | Three statuses, **To be read**, **Reading** and **Read**; a genre; change or remove a book; the list view                | [0003](../specs/0003-reading-list.md)                 |
| Interactive shelf | The books read, as spines on shelves, sorted by hand (drag and drop), by author, genre, year of publication or year read | [0004](../specs/0004-bookshelf.md)                    |
| Two languages     | Every screen and message in English and French, switched without reloading                                               | [ADR 0010](../decisions/0010-internationalization.md) |

Anything else waits until the developer asks for it. The [roadmap](roadmap.md#ideas-not-planned)
keeps a short list of ideas met during the research, none of them planned.

## Learning goals

The project is a playground: how a thing is built matters as much as the thing.

| Topic                       | Starting point                                                                    | What to learn here                                                                                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **React**                   | Modern React apps, Expo, Nx, Tailwind, TanStack Query                             | React 19 (Actions, `use`, Suspense), React Compiler, routing with data loading, server state, testing with Testing Library, an accessible custom widget with drag and drop |
| **C# / .NET**               | An ASP.NET Core API with EF Core and Identity, built in recip-e-book with Angular | The C# language itself (recent versions), Minimal APIs, EF Core with PostgreSQL, Identity with a React client, calling an external API from the backend                    |
| **CI/CD**                   | GitHub Actions workflows built in recip-e-book, late in that project              | CI from the first commit, required checks, dependency updates, supply-chain hardening, then continuous deployment                                                          |
| **Docker**                  | PostgreSQL in Compose and one production image, in recip-e-book                   | Writing the Dockerfile and Compose files with understanding: layers, cache, multi-stage builds, non-root users, image publishing                                           |
| **ADRs**                    | Decisions listed in recip-e-book's README                                         | Writing Architecture Decision Records the way teams do: one per decision, options weighed, status, sources ([docs/decisions](../decisions/README.md))                      |
| **AI-assisted development** | Two projects built with Claude Code                                               | The practices the market expects, from the research in [ai-assisted-development.md](../research/ai-assisted-development.md): specs, verification, review, security         |

## Answered questions (2026-12-18)

Answered in two rounds: the developer's message quoted above, then the
[decision checklist](decision-checklist.md).

| Question                      | Answer                                                                                                                     |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| What is "arp"?                | A typo for **ADR** (Architecture Decision Record): a learning goal above                                                   |
| "Must read" vs "want to read" | No obligation: one status **To be read** for every book not read yet, plus **Read**                                        |
| Order of the shelf            | Chosen by the person: by hand with drag and drop, by author, by genre, by year                                             |
| Covers or spines              | **Spines**                                                                                                                 |
| Interface language            | **English and French**                                                                                                     |
| Who can sign up               | **On request**, to start with                                                                                              |
| A third status                | **Yes**: **Reading**, between To be read and Read                                                                          |
| Genre                         | **The person picks it**; the Open Library subjects of the book are offered as suggestions                                  |
| "By year"                     | **Two sorts**: year of first publication, and year read                                                                    |
| How an account is made        | A **configuration setting** opens sign-up while the account is made, as in recip-e-book                                    |
| Hosting (Phase 9)             | **Azure Container Apps and Neon**, as in recip-e-book ([ADR 0011](../decisions/0011-hosting-azure-container-apps-neon.md)) |

## Open questions

None at product level. The details left to settle live in each [spec](../specs/README.md), under
"Open questions", and are answered in the phase that builds it.
