# tailscale/types

## Overview
`index.d.ts` is a declaration-only ambient augmentation of the host-provided `claude-code` module. It gives the two tailscale tools `McpToolInputs` entries, so `{ tool: 'mcp__tailscale__...' }` matchers type `e` and `SchemaFor` checks each `inputSchema`.

## Interface
- `declare module 'claude-code' { interface McpToolInputs { ... } }` with `export {}` [index.d.ts:McpToolInputs]
- `mcp__tailscale__tailscale_get`: `{ path: string; fields?: string[] }` [index.d.ts:McpToolInputs]
- `mcp__tailscale__tailscale_write`: `{ method: 'POST' | 'PUT' | 'PATCH' | 'DELETE'; path: string; body?: unknown; ifMatch?: string }` [index.d.ts:McpToolInputs]

## Invariants
- Keep in step with the `inputSchema` in `../hooks/register.tsx`. This is enforced by `satisfies SchemaFor<...>` and by `allOf<...>()(...WRITE_METHODS)` [index.d.ts:header comment, ../hooks/register.tsx:register, ../hooks/schema.ts:SchemaFor]

## Side Effects
- None

## Verification
- Run: `pnpm --filter tailscale typecheck`
