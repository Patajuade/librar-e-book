# Commands

The commands that exist today, what each one does, and when to use it. Run them from the repository
root. This guide grows with each phase: `serve`, `test`, `lint` and `build` arrive with the first
projects, in Phases 3 and 4.

## Node version

| Command   | What it does                                    | When                                                                                                                                                 |
| --------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `node -v` | Shows the active Node version                   | To check that it is the one in `.nvmrc` (26)                                                                                                         |
| `fnm use` | Switches to the Node version pinned in `.nvmrc` | When `node -v` is not 26: the PowerShell hook switches on `cd`, but a shell that does not load it (an agent's shell, for example) needs this command |

In bash, load fnm first: `eval "$(fnm env --shell bash)"`, then `fnm use`.

## Install

| Command                  | What it does                                                                 | When                                                              |
| ------------------------ | ---------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `npm ci`                 | Installs exactly the versions written in `package-lock.json`                 | After a clone, or a pull that changed `package-lock.json`         |
| `npm install <package>`  | Adds or updates a dependency, and updates `package-lock.json`                | Only to change the dependencies, in their own commit              |
| `npm install-scripts ls` | Lists the dependencies whose install scripts are neither approved nor denied | After adding a dependency: npm 11 blocks these scripts by default |

## Format

| Command                     | What it does                            | When                                        |
| --------------------------- | --------------------------------------- | ------------------------------------------- |
| `npx nx format:check --all` | Checks that every file follows Prettier | Before pushing; the CI runs it from Phase 2 |
| `npx nx format:write --all` | Formats every file with Prettier        | When the check fails, before committing     |

Without `--all`, these commands only look at the files affected by the changes.

## Explore the workspace

| Command                | What it does                           |
| ---------------------- | -------------------------------------- |
| `npx nx --version`     | Shows the Nx version of the repository |
| `npx nx show projects` | Lists the projects Nx knows            |
| `npx nx graph`         | Opens the project graph in the browser |
