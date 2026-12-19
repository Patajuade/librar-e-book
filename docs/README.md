# Documentation map

The documentation is split by **what the reader needs**, following the four kinds of the
[Diátaxis](https://diataxis.fr/) framework: tutorials (learning), how-to guides (a goal), reference
(information) and explanation (understanding). Each file stays short and has one purpose.

## Project

| File                                                           | Kind        | Content                                                          |
| -------------------------------------------------------------- | ----------- | ---------------------------------------------------------------- |
| [project/vision.md](project/vision.md)                         | Explanation | Pitch, users, features, learning goals, answered questions       |
| [project/roadmap.md](project/roadmap.md)                       | Reference   | Phases: what each one teaches, its tasks, how we know it is done |
| [project/journal.md](project/journal.md)                       | Reference   | Where we are, and one entry per work session                     |
| [project/decision-checklist.md](project/decision-checklist.md) | Reference   | The developer's answers to the first decisions (2026-12-18)      |

## Architecture and decisions

| File                                                     | Kind        | Content                                              |
| -------------------------------------------------------- | ----------- | ---------------------------------------------------- |
| [architecture/overview.md](architecture/overview.md)     | Explanation | Target architecture, diagrams, folders, principles   |
| [architecture/data-model.md](architecture/data-model.md) | Reference   | Draft entities and endpoints                         |
| [decisions/](decisions/README.md)                        | Explanation | Architecture Decision Records (ADRs), one per choice |

## Specs

| File                      | Kind      | Content                                                    |
| ------------------------- | --------- | ---------------------------------------------------------- |
| [specs/](specs/README.md) | Reference | One spec per feature: user stories and acceptance criteria |

## Research

| File                                                                       | Content                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [research/ai-assisted-development.md](research/ai-assisted-development.md) | The market and the good practices of AI-assisted development, with sources |
| [research/book-apis.md](research/book-apis.md)                             | Open Library and Google Books compared, from their docs                    |
| [research/stack-versions.md](research/stack-versions.md)                   | Current versions of every tool, verified on their official pages           |

## Guides and learning

| File                                                           | Kind        | Content                                                               |
| -------------------------------------------------------------- | ----------- | --------------------------------------------------------------------- |
| [guides/working-with-ai.md](guides/working-with-ai.md)         | How-to      | How the developer and the agent work together, step by step           |
| [guides/commands.md](guides/commands.md)                       | How-to      | The commands that exist today, what each one does, and when to use it |
| [learning/glossary.md](learning/glossary.md)                   | Reference   | Terms met in the project, each with its official definition           |
| [learning/from-recip-e-book.md](learning/from-recip-e-book.md) | Explanation | What we keep from the previous project and what we change             |

A commands guide (how-to) is added in Phase 1, once there are commands to run.

## Rules for every document

- **Sources**: a fact about a tool links to the official page it comes from. Anything not verified
  says so ("to verify").
- **Dates**: absolute (2026-12-18), never "yesterday" or "last week".
- **Size**: one subject per file. When a file grows past what a reader can scan, split it.
- **Language**: English.
