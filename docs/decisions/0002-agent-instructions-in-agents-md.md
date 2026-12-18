---
status: accepted
date: 2026-12-18
decision-makers: the developer
---

# Agent instructions in AGENTS.md, documentation split by purpose

## Context and Problem Statement

In recip-e-book, `CLAUDE.md` told every agent to read the whole README first, and that README held
the plan, the stack, the decisions, the session log and the agent rules: about 190 KB. How should
this project give its instructions to AI coding agents, in a way that also teaches a practice used
in the profession?

Facts, as read on 2026-12-18:

- Claude Code's docs: "target under 200 lines per CLAUDE.md file. Longer files consume more context
  and reduce adherence", and "Only write down what Claude can't find by reading the repo"
  ([memory](https://code.claude.com/docs/en/memory), [best practices](https://code.claude.com/docs/en/best-practices)).
- AGENTS.md is "a README for agents" ([agents.md](https://agents.md/)), stewarded by the Agentic AI
  Foundation under the Linux Foundation, and read by many tools (Codex, Cursor, GitHub Copilot
  coding agent, Gemini CLI, VS Code…).
- Claude Code "reads `AGENTS.md` only when you have no `CLAUDE.md`"; to share one file, the docs put
  `@AGENTS.md` at the top of `CLAUDE.md`, and on Windows advise the import rather than a symlink
  ([memory](https://code.claude.com/docs/en/memory)).
- Procedures belong in skills: "a skill's body loads only when it's used"
  ([skills](https://code.claude.com/docs/en/skills)).

## Decision Drivers

- Learn the cross-tool standard, not only one tool's file.
- Keep what every agent reads at the start short.
- Keep human documentation findable by need.

## Considered Options

1. As in recip-e-book: a large README as the single source of truth, and a short `CLAUDE.md` that
   points to it.
2. Everything for agents in `CLAUDE.md`.
3. `AGENTS.md` for every agent, a `CLAUDE.md` that imports it, procedures in skills, and the
   documentation split by purpose in `docs/`.

## Decision Outcome

Chosen option: "3", because it follows the documented practice of both Claude Code and AGENTS.md,
works with other agents too, and keeps each document small.

The `docs/` folder follows the four kinds of [Diátaxis](https://diataxis.fr/): tutorials,
how-to guides, reference, explanation ([map](../README.md)).

### Consequences

- Good, because each agent session starts with less than 200 lines of rules.
- Good, because the developer practices a format used across tools.
- Bad, because there are more files; the [documentation map](../README.md) lists them.
- Bad, because `nx configure-ai-agents` (Phase 1) also writes `AGENTS.md` and `CLAUDE.md`: its
  output must be merged by hand.

### Confirmation

`AGENTS.md` and `CLAUDE.md` stay under 200 lines each; checked at each end of session.
