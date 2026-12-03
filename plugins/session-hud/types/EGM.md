# session-hud/types

## Overview
`index.d.ts` is declaration-only. It defines the card, tool-count, step and limit shapes that the hooks keep in host-held session state, and it types the `session-hud` state values by augmenting `PluginState` in `claude-code`.

## Interface
- `SessionHudLimit = { kind: string; percentUsed: number; resetsAt?: string }` [index.d.ts:SessionHudLimit]
- `SessionHudTurn = { before; after; output; compacted?: true }` [index.d.ts:SessionHudTurn]
- `SessionHudWorkspace = { repo: string; sub?; branch?; worktree?: true }` [index.d.ts:SessionHudWorkspace]
- `SessionHudCard` [index.d.ts:SessionHudCard]:
  - Optional: `model`, `effort`, `context`, `contextWindow`, `cache`, `cacheUsedAt`, `cacheTtl`, `turnStartedAt`, `lastTurnMs`, `pending`, `compacted` and `workspace`
  - Required: `turns`, `limits`, `history`, `edits` and `errors`
- `SessionHudTools = { edits: number; errors: number; countedIds: string[] }` [index.d.ts:SessionHudTools]
- `SessionHudStep = { label: string; prompt: string }` [index.d.ts:SessionHudStep]
- `SessionHudSteps` is one of `{ kind: 'hidden' }`, `{ kind: 'loading'; turnId: string }` or `{ kind: 'offer'; steps: SessionHudStep[] }` [index.d.ts:SessionHudSteps]
- `PluginState['session-hud']`: `{ steps; card; tools: SessionHudTools; now: number; palette: 'mockup' | 'theme' }`, matching the state keys in `../hooks/register.tsx` [index.d.ts:PluginState]

## Invariants
- `cacheTtl` is only `'5m' | '1h'` [index.d.ts:SessionHudCard]
- Steps state is a union discriminated on `kind`, and `loading` carries the `turnId` it was asked for [index.d.ts:SessionHudSteps]

## Side Effects
- None

## Verification
- Run: `pnpm --filter session-hud typecheck`
