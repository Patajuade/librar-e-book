---
status: accepted
date: 2026-12-19
decision-makers: the developer
---

# Protect main: pull requests, merge commits only, resolved conversations

## Context and Problem Statement

One developer and AI agents work on this repository. AGENTS.md forbids agents to push or merge into
`main`, but an instruction is not a guarantee. GitHub rulesets can enforce rules on a branch
([About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)).
Which rules protect `main`, and how is a pull request merged?

## Decision Drivers

- Safety: nothing reaches `main` without a pull request that the developer reviewed.
- Learning: the history should show each pull request and its small commits.
- Review: a comment left on a pull request must not be forgotten.
- Simplicity: one developer, so no approval can be required from someone else.

## Considered Options

1. No protection: rely on AGENTS.md.
2. A ruleset that requires a pull request and allows the three merge methods.
3. A ruleset that requires a pull request, allows merge commits only and requires resolved
   conversations.

## Decision Outcome

Chosen option: "A ruleset that requires a pull request, allows merge commits only and requires
resolved conversations", because GitHub then enforces what AGENTS.md asks, and a merge commit keeps
the small commits of each pull request in the history.

The "Protect main" ruleset targets the default branch, is active, and has an empty bypass list. Its
rules
([Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)):

- Restrict deletions.
- Block force pushes (`non_fast_forward`).
- Require a pull request before merging, with 0 approvals: "The pull request doesn't necessarily
  have to be approved, but it must be opened".
- Require conversation resolution: "All conversations on code must be resolved before a pull
  request can be merged"
  ([REST API: rules](https://docs.github.com/en/rest/repos/rules), `required_review_thread_resolution`).
- Allowed merge methods: merge only (`allowed_merge_methods`, where "At least one option must be
  enabled", same page).

The repository settings match, since "Merge methods set on the repository that conflict with the
merge method rule will prevent merging"
([About merge methods on GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)):
squash and rebase merging are disabled. Head branches are deleted after a merge
([Managing the automatic deletion of branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)).

### Consequences

- Good, because an agent, or the developer by mistake, cannot push to `main` or rewrite it.
- Good, because each pull request shows in the history as a merge commit with its commits.
- Good, because a review comment blocks the merge until someone resolves it.
- Bad, because the history is not linear and holds every small commit; `git log --first-parent main`
  shows only the merges.
- Bad, because nobody can bypass the rules, not even the developer, for an urgent fix.

### Confirmation

The merge button of a pull request offers only "Create a merge commit", and stays blocked while a
conversation is unresolved. The ruleset can be read with
`gh api repos/{owner}/{repo}/rulesets` ([REST API: rules](https://docs.github.com/en/rest/repos/rules)).

## Pros and Cons of the Options

### No protection

- Good, because nothing to configure.
- Bad, because nothing stops a push to `main`.

### Pull request required, three merge methods

- Good, because each pull request can pick its method.
- Bad, because with squash merging "the pull request's commits are squashed into a single
  commit", and rebase merging adds them "individually without a merge commit", so the history no
  longer shows where a pull request starts and ends
  ([About merge methods on GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)).

## More Information

- Phase 2 adds a required CI status check to this ruleset (see the
  [roadmap](../project/roadmap.md)).
- Revisit if more people join: required approvals become possible then.
