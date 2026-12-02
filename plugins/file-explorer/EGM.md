# file-explorer

## Overview

A Claude Code plugin that adds a `Files` pane. The pane shows a file tree that marks the files Claude reads, finds with `Grep` or `Glob`, edits, creates, removes or commits, and opens to the ones it reads, edits or creates when `follow` is on, the pane is in `tree` mode and no part of the file's path below the root is a hidden name while hidden files are off [hooks/activity.ts:touchedBy, hooks/register.tsx:touched,markCommitted, hooks/explorer.ts:revealed], with git status, search, preview, editor opening and `@path` references. The plugin folder holds manifests (`.claude-plugin/plugin.json`, `package.json`), `tsconfig.json`, docs, and `tests/` (the shared host fake `tests/host.ts` and the `*.test.ts` files, run by `claude plugin test .`). All runtime code is in `hooks/`: one hooks module and the `rows.tsx` client module it mounts. The shared state contract is in `types/`. Its user options are declared under `userConfig` in `.claude-plugin/plugin.json` and validated by `hooks/config.ts:configOf`.

## Subdirectories & Boundaries

- hooks: [./hooks/EGM.md](./hooks/EGM.md) - The hooks module (`hooks.json` loads `./register.tsx`). It registers the session, command, classic, tool, prompt and pane hooks. It lists folders with `$.fs`, runs `git`, `uname` and the editor or platform opener by argv with `$.process.run`, and renders the pane. Pure helper modules hold the tree, search, git parsing, activity, paths and view logic.
- types: [./types/EGM.md](./types/EGM.md) - `index.d.ts`, the state contract: the `FileExplorer*` types and the `PluginState['file-explorer']` augmentation of the host `claude-code` module.
