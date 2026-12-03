# subagent-effort

## Overview

`subagent-effort` (version 0.8.2 in `.claude-plugin/plugin.json`) is a Claude Code plugin. It has native subagent (`Agent`) calls made with the reasoning effort Jev rates the task at, held to the agent type's cap, by refusing a call with another effort (forks and blank prompts excepted, at most twice for one rating of the task; when Jev is off or fails the call goes as it came), leaves the model unchanged, and keeps local records for comparing efforts. All of its code is in one hooks module. This folder holds the manifests (`.claude-plugin/plugin.json`, `package.json`, `tsconfig.json`), the docs, and the `tests/` folder (the host fakes in `tests/host.ts` and nine `*.test.ts` files).

Plugin options (`userConfig`):

- `apiKey` (sensitive): the Jev key. When it is unset, the plugin uses `SPIDER_PLUGIN_OPTION_SUBAGENT_EFFORT_API_KEY`, then `JEV_API_KEY`.
- `caps`: the highest effort for each agent type, as `type=effort` pairs.

Commands: `/subagent-effort-stats` and `/subagent-effort-eval`.

## Subdirectories & Boundaries

- hooks: [./hooks/EGM.md](./hooks/EGM.md). The hooks module, loaded from `register.tsx`. It refuses an `Agent` call whose effort differs from Jev's pick after the agent type's cap, at most `ASK_AGAIN` (2) times for one rating of the task, and it never rewrites the call. It also resolves and checks the key, sends a redacted brief to Jev with a breaker, a gate and a deadline, writes the `~/.claude/subagent-effort/routes.jsonl` ledger, and serves the stats and eval commands.
- types: [./types/EGM.md](./types/EGM.md). An empty type module (`export {}`).

## Verification

- Run: `pnpm --filter subagent-effort test`
