# sonarqube/types

## Overview
`index.d.ts` is a declaration-only ambient augmentation of the host-provided `claude-code` module. It gives each of the eight sonarqube tools an `McpToolInputs` entry, so `{ tool: 'mcp__sonarqube__sonarqube_*' }` matchers type `e` before the engine regenerates `.claude-plugin/types/claude-code-mcp`.

## Interface
- `declare module 'claude-code' { interface McpToolInputs { ... } }` with `export {}` [index.d.ts:McpToolInputs]
- `mcp__sonarqube__sonarqube_quality_gate`: `{ projectKey?; branch?; pullRequest? }` [index.d.ts:McpToolInputs]
- `mcp__sonarqube__sonarqube_measures`: `{ metricKeys: string[]; projectKey?; branch?; pullRequest? }` [index.d.ts:McpToolInputs]
- `mcp__sonarqube__sonarqube_file_measures`: the measures fields plus `q?`, `sortMetric?`, `descending?: boolean`, `page?` and `pageSize?` [index.d.ts:McpToolInputs]
- `mcp__sonarqube__sonarqube_issues`: the scope fields plus `statuses?` (OPEN/CONFIRMED/REOPENED/RESOLVED/CLOSED), `severities?` (BLOCKER/CRITICAL/MAJOR/MINOR/INFO), `type?` (BUG/VULNERABILITY/CODE_SMELL), `page?` and `pageSize?` [index.d.ts:McpToolInputs]
- `mcp__sonarqube__sonarqube_issue`: `{ issueKey: string; projectKey?; branch?; pullRequest? }`. `mcp__sonarqube__sonarqube_rule`: `{ ruleKey: string }` [index.d.ts:McpToolInputs]
- `mcp__sonarqube__sonarqube_hotspots`: the scope fields plus `status?` (TO_REVIEW/REVIEWED), `page?` and `pageSize?`. `mcp__sonarqube__sonarqube_branches`: `{ projectKey?; branch? }` [index.d.ts:McpToolInputs]
- Consumed by `../hooks/register.tsx` through `import type { McpToolInputs } from 'claude-code'` [../hooks/register.tsx:Inputs]

## Invariants
- Keep in step with the `inputSchema` in `../hooks/register.tsx`. `satisfies SchemaFor<...>` fails `tsc` on a missing or extra property, a wrong `required` list or a mismatched enum [index.d.ts:header comment, ../hooks/schema.ts:SchemaFor]
- Enum unions must list exactly the runtime `STATUSES`, `SEVERITIES`, `TYPES` and `HOTSPOT_STATUSES`, which `allOf<...>()` enforces [../hooks/register.tsx:ISSUE_STATUSES, ../hooks/register.tsx:HOTSPOT_STATUS]

## Side Effects
- None

## Verification
- Run: `pnpm --filter sonarqube typecheck` (needs the git-ignored `.claude-plugin/types/` that an interactive `claude --plugin-dir plugins/sonarqube` session writes)
