# antigravity

## Overview

Claude Code plugin that delegates a task to Google's Antigravity CLI (agy) over ACP. It has no hooks and no MCP server, so Code Mode stays available: the `delegate` skill runs the `antigravity-delegate` executable from `bin/` with the Bash tool, passing the plugin options as flags (`agyPath` as `--agy-path` on `run` and `follow`, `defaultModel` as `--model` on `run` only). Every read, edit and command agy asks for is answered by the task's mode: `read-only` for questions, analysis, search and reviews, or `implement` in a throwaway worktree whose changes come back as a patch. Plugin guidance and the agy behavior the code relies on live in `AGENTS.md`. The folder also holds `tsconfig.json` (`tsc` over `cli` and `tests`) and `tests/`: Node tests (`*.test.ts`) against a stand-in agy (`fake-agy.ts`) and a scripted ACP agent (`fake-acp.mjs`), run with `pnpm --filter antigravity test` (`node --test 'tests/*.test.ts'`).

## Subdirectories & Boundaries

- bin: [`./bin/EGM.md`](./bin/EGM.md) - Extensionless Node launcher `antigravity-delegate` that loads `cli/main.ts` and exits 70 on any failure to load it (missing file, syntax error); the message suggests Node 22.18 or later.
- cli: [`./cli/EGM.md`](./cli/EGM.md) - The `antigravity-delegate` CLI (`doctor`, `models`, `quota`, `run`, `follow`): ACP client for `agy acp`, mode policy for permission requests, private state folder, git worktrees for reviews and implementations, task records and session locks.
- skills/delegate: [`./skills/delegate/SKILL.md`](./skills/delegate/SKILL.md) - When to delegate, how to write the brief, the flags per task, and how to read the result and exit codes.

## Verification

- Run: `pnpm --filter antigravity test`
