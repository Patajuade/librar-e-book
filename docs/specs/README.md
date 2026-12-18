# Specs

A spec says **what** a feature must do and **how we will know it works**, before any code. It is the
first step of the [workflow](../guides/working-with-ai.md): the agent plans and codes from it, and
the reviewer checks the pull request against it.

This is a light version of spec-driven development, as GitHub's
[Spec Kit](https://github.com/github/spec-kit) describes it: the specification is written first and
drives the plan, the tasks and the implementation. We keep plain Markdown files instead of adopting
the tool; trying Spec Kit itself could be a later experiment.

## Rules

- One file per feature: `NNNN-short-name.md`.
- Status: `draft` (being discussed), `approved` (the developer agreed), `done` (all criteria pass).
- **Acceptance criteria** are numbered, observable and testable: each one becomes at least one
  test. They describe behavior, not implementation.
- Every spec also implies: all text the app shows exists in **English and French**
  ([ADR 0010](../decisions/0010-internationalization.md)).
- What the spec does not cover goes in "Out of scope"; what is not decided goes in "Open
  questions". Nothing is assumed.

## Template

```markdown
# NNNN — Feature name

- Status: draft
- Phase: [Phase N](../project/roadmap.md#…)
- Decisions: [ADR NNNN](../decisions/…)

## Goal

One or two sentences: the problem this feature solves for the person using the app.

## User stories

- As <someone>, I <do something>, so that <benefit>.

## Acceptance criteria

1. Given <situation>, when <action>, then <observable result>.

## Out of scope

## Open questions
```

## Index

| Spec                                   | Feature            | Status |
| -------------------------------------- | ------------------ | ------ |
| [0001](0001-accounts.md)               | Accounts           | draft  |
| [0002](0002-book-search.md)            | Find a book        | draft  |
| [0003](0003-reading-list.md)           | My reading list    | draft  |
| [0004](0004-bookshelf.md)              | Interactive shelf  | draft  |
