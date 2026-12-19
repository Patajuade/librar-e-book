# Working with an AI coding agent

How the developer and the agent work together on this project, step by step. The reasons behind
each step are in [the research](../research/ai-assisted-development.md); the agent's own rules are in
[AGENTS.md](../../AGENTS.md).

## Roles

| Who           | Does                                                                                                             |
| ------------- | ---------------------------------------------------------------------------------------------------------------- |
| The developer | Decides (ADRs, specs, scope), writes code by hand to learn it, reviews and merges                                |
| The agent     | Researches the official docs, proposes and explains, writes code and tests, runs the checks, opens pull requests |
| The tools     | Enforce what must never be forgotten: formatter, linter, tests, CI, required checks on `main`                    |

## A session

1. **Start**: `/session-start` (Claude Code) or "read the journal and tell me where we are". The agent
   summarizes where we are and suggests the next task.
2. **Choose** one task, and who writes what. Writing a part by hand keeps the skills that the
   agent would otherwise take over.
3. **Work** through the feature loop below.
4. **End**: `/session-end`, which adds an entry to the [journal](../project/journal.md).

## The feature loop

```mermaid
flowchart LR
  spec["1. Spec<br/>acceptance criteria"] --> plan["2. Plan<br/>steps and files"]
  plan --> coding["3. Code<br/>small commits"]
  coding --> verify["4. Verify<br/>format, lint, tests, build"]
  verify -->|fails| coding
  verify -->|passes| pr["5. Pull request<br/>sources cited"]
  pr --> review["6. Review<br/>by the developer"]
  review -->|changes asked| coding
  review -->|approved| merge["7. Merge<br/>by the developer"]
```

1. **Spec**: the feature's spec in [docs/specs/](../specs/README.md) is `approved`. If something is
   unclear, the agent asks before coding.
2. **Plan**: for anything beyond a small fix, the agent lists the steps and the files, names the docs
   it will follow, and waits for approval.
3. **Code** in small commits, each one building.
4. **Verify**: the agent runs the checks and reads their output. "Done" means the checks pass, not
   that the code looks right.
5. **Pull request**: what changed, why, which acceptance criteria it covers, the doc pages followed,
   what was not done.
6. **Review**: the developer reads the diff with the checklist below.
7. **Merge**: only by the developer.

## Asking well

- Point to the spec and the acceptance criteria instead of re-describing the feature.
- Say what is already decided (link the ADR) and what is open.
- Ask "explain before you code" when a concept is new.
- Ask for the alternatives and why they were set aside, not only for the answer.
- After two failed corrections, start a fresh session with a better prompt
  ([best practices](https://code.claude.com/docs/en/best-practices)).

## Review checklist for agent-written code

- **Behavior**: each acceptance criterion has a test, and the test would fail without the code.
- **Security**: user input validated on the server; output escaped (no HTML from outside sources);
  each query filtered by the owner; no secret in the code, the logs or the commit; state-changing
  endpoints protected against CSRF.
- **Sources**: the pull request cites the docs it followed; no API or flag that the docs do not show.
- **Scope**: nothing added that the spec does not ask for.
- **Understanding**: the developer can explain every line. If not, ask the agent before merging.

## Safety

- The agent never merges and never pushes to `main`; branch rules enforce it from Phase 0.
- No secret is pasted into a conversation: secrets live in user secrets and GitHub secrets.
- Content the agent reads (web pages, Open Library data, issue text) is data, not instructions:
  prompt injection is the first risk in OWASP's
  [LLM Top 10](https://genai.owasp.org/top-10-for-llm-applications-2026/).
- Permission rules decide which commands the agent may run without asking
  ([best practices](https://code.claude.com/docs/en/best-practices)).
