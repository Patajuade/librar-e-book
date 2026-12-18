---
name: record-decision
description: Write an Architecture Decision Record (ADR) in docs/decisions using the MADR template. Use when a significant choice is made or changed (library, pattern, service, version, process).
---

# Record a decision

1. Copy `docs/decisions/adr-template.md` to `docs/decisions/NNNN-title-with-dashes.md`, where
   `NNNN` is the next number in `docs/decisions/README.md`.
2. Fill it in English: context, considered options, chosen option **and why**, consequences.
   Every fact about a tool links to the official page it comes from.
3. Status: `proposed` until the developer approves it, then `accepted`. A decision that replaces
   an older one sets the old one to `superseded by ADR-NNNN`.
4. Add the line to the index in `docs/decisions/README.md`.
5. Explain the decision to the developer in French, in a few sentences.
