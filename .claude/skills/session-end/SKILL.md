---
name: session-end
description: End a work session on librar-e-book by recording it in the journal. Use when the developer says the session is over, or before stopping after a large piece of work.
---

# End a session

1. Add an entry at the top of the "Sessions" section of `docs/project/journal.md`, in English:

   ```markdown
   ### YYYY-MM-DD — <short title>

   - Done: <issues and pull requests, with their numbers>
   - Learned: <concepts the developer met, with the doc pages that explain them>
   - Next step: <the next task>
   - Open questions: <what the developer must decide>
   ```

2. If a phase changed, update "Current phase" at the top of the journal.
3. If a decision was made during the session, check that it has its ADR in `docs/decisions/`.
4. Do not commit to `main`: the journal entry goes in the current branch, or in a `docs/` branch
   and pull request.
