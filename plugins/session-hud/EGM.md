# session-hud

## Overview
Claude Code plugin that draws a card above the prompt. The card shows the model and effort, the workspace (repo, folder, branch), context and cache, the five-hour and seven-day limits with pace, the last turn's figures, edits and errors, and optional next steps. The plugin folder holds manifests (`.claude-plugin/plugin.json` with the `cacheTtl` and `nextSteps` user options, `package.json`), `tsconfig.json` (extends the generated `.claude-plugin/types/tsconfig.json`), docs, and `tests/` (the shared host fake `host.ts` and `*.test.ts`, run by `claude plugin test .`, which supplies `claude-code/testing`). All runtime code lives in `hooks/`, and the state types live in `types/`.

## Subdirectories & Boundaries
- hooks: [./hooks/EGM.md](./hooks/EGM.md) - Hooks module (`register.tsx` plus pure helpers) that observes main-session events, keeps five `session-hud` state values, and renders the card on `ui.render` for `AbovePrompt`. With `nextSteps: true` it also offers next steps from a session fork.
- types: [./types/EGM.md](./types/EGM.md) - Declaration-only card, tool-count, step and limit types, plus the `PluginState['session-hud']` augmentation of `claude-code`.
