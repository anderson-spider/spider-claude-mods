# subagent-effort types

## Overview

`types/index.d.ts` is an empty type module for the `subagent-effort` plugin. Its only
content is a comment and `export {}`.

## Interface

- `[types/index.d.ts:export {}]` exports no symbols. The comment in the file says that the plugin registers no tool and keeps no session state.

## Invariants

- None

## Side Effects

- None. The comment's "no session state" refers to state the host persists. The hooks module still keeps in-memory state while it is loaded, and a JSONL ledger file. See [../hooks/EGM.md](../hooks/EGM.md).

## Verification

- Run: `pnpm --filter subagent-effort typecheck`. It needs the git-ignored `.claude-plugin/types/` folder, which an interactive `claude --plugin-dir plugins/subagent-effort` session writes.
