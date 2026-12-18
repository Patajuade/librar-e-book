---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# Record decisions as ADRs with MADR

## Context and Problem Statement

In recip-e-book, decisions were a dated list inside the README ("Progress & log", section 7). The
list grew to dozens of entries in a README of about 190 KB. A decision was hard to find, hard to
link from a pull request, and its replacement was a sentence in italics ("_Replaced on…_"). How do
we keep the reasons behind our choices findable and up to date?

## Decision Drivers

- Learning: the reason behind a choice matters as much as the choice.
- One decision must be linkable from an issue, a pull request or another document.
- AI agents read the decisions: they must be short and separate.

## Considered Options

1. A dated list in the README, as in recip-e-book.
2. One file per decision with the MADR template.
3. No written record: the reasons live in pull request descriptions.

## Decision Outcome

Chosen option: "One file per decision with the MADR template", because each decision gets its own
page, status and history, and MADR is a documented, maintained template (version 4.0.0, released
2024-09-17, [adr.github.io/madr](https://adr.github.io/madr/)).

### Consequences

- Good, because a decision is replaced explicitly (`superseded by ADR-NNNN`) instead of being
  edited in place.
- Good, because an agent can read only the decisions it needs.
- Bad, because writing an ADR takes a few minutes; the `/record-decision` skill keeps it quick.

### Confirmation

Each pull request that makes a significant choice adds or updates an ADR; the reviewer checks it.

## More Information

- MADR expects files named `NNNN-title-with-dashes.md` in a `decisions` folder, and lists the
  statuses "proposed | rejected | accepted | deprecated | … | superseded by ADR-0123"
  ([MADR](https://adr.github.io/madr/)).
