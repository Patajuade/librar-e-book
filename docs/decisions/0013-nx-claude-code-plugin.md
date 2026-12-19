---
status: accepted
date: 2026-12-20
decision-makers: the developer
---

# Nx plugin for Claude Code, installed at project scope

## Context and Problem Statement

`npx nx configure-ai-agents`
([AI setup](https://nx.dev/docs/getting-started/ai-setup)) registered the `nx-claude-plugins`
marketplace and enabled its `nx` plugin in `.claude/settings.json`
([#6](https://github.com/Patajuade/librar-e-book/issues/6)). Enabling a plugin in the project
settings "doesn't download it": each person also runs `claude plugin install` once per clone
([install plugins](https://code.claude.com/docs/en/plugins/install)). A plugin "can execute
arbitrary code on your machine with your user privileges"
([plugin security](https://code.claude.com/docs/en/plugins/security)). Do we install it, and at
which scope?

## Decision Drivers

- Learning: Nx is new to this project; the agent should follow Nx's own conventions instead of
  guessing commands.
- Security: a plugin runs code and adds instructions to the agent's context.
- Shared setup: the repository says which tools an agent uses.

## Considered Options

1. No plugin: the agent relies on `CLAUDE.md`, `AGENTS.md` and the Nx docs.
2. The plugin at user scope: enabled in every project of this machine.
3. The plugin at project scope: enabled for this repository, recorded in `.claude/settings.json`.

## Decision Outcome

Chosen option: "The plugin at project scope", because the agent gets Nx's skills and tools in this
repository only, and the committed settings show which plugin is in use. The developer approved the
install on 2026-12-19 (`claude plugin install nx@nx-claude-plugins --scope project`).

What version 0.2.36 brings, read in its installed copy:

- 10 skills (such as `nx-workspace`, `nx-generate`, `nx-run-tasks`), 1 agent (`ci-monitor-subagent`)
  and no hooks.
- An MCP server started with `npx nx-mcp@latest --minimal`.

### Consequences

- Good, because the agent can query the project graph and run generators the documented way.
- Good, because the plugin's files do not change on their own: auto-update is "Off by default" for
  third-party marketplaces
  ([keep plugins updated](https://code.claude.com/docs/en/plugins/install#keep-plugins-updated)).
- Bad, because the MCP server is not pinned: `nx-mcp@latest` can resolve to a newer version than
  the one reviewed. It runs outside the sandbox, but each call to its tools follows the permission
  rules ([plugin security](https://code.claude.com/docs/en/plugins/security)).
- Bad, because the skills add instructions to every session's context.
- Bad, because each clone needs its own `claude plugin install … --scope project`.

### Confirmation

`claude plugin list` shows `nx@nx-claude-plugins` with "Scope: project". A plugin update is a
choice: read what changed before running `claude plugin update`.

## Pros and Cons of the Options

### No plugin

- Good, because nothing runs and nothing enters the context.
- Bad, because the agent rebuilds Nx knowledge from the docs each time.

### Plugin at user scope

- Good, because it is installed once for every project.
- Bad, because it also loads in projects without Nx, and nothing in this repository records it.

## More Information

- `claude plugin list` shows the note "The packages it lists are not installed". According to the
  [troubleshooting page](https://code.claude.com/docs/en/plugins/troubleshooting), it means the
  dependency install "didn't finish" and leaves no `node_modules`; `claude plugin update` retries
  it. The only package listed is `smol-toml`, which, in the installed copy, only the plugin's own
  tests use. So the skills, the agent and the MCP server should not need it: an inference from the
  files, not a documented fact.
- Revisit if the plugin adds hooks, or if Nx documents a way to pin the MCP server's version.
