# types

## Overview

The file-explorer state contract: self-contained TypeScript declarations for the values the pane draws from, which the host holds for the session as plugin state. `../hooks` imports these types and re-exports most of them under short names (`Entry`, `Listing`, `GitStatus`, `Activity`).

## Interface

- `FileExplorerActivityKind`: `'read' | 'searched' | 'modified' | 'created' | 'removed' | 'committed'` [index.d.ts:FileExplorerActivityKind]
- `FileExplorerActivity`: `{ path, kind, at }`, where `at` is ms since the epoch [index.d.ts:FileExplorerActivity]
- `FileExplorerEntry`: `{ name, kind: 'file' | 'dir' | 'other', isLink, size, mtimeMs }`; a link carries its target's kind, a dangling link is `other`, and a link past the first `LINK_STATS` (100) of a listing is `file` [index.d.ts:FileExplorerEntry, ../hooks/register.tsx:listDir]
- `FileExplorerListing`: `{ entries, omitted, mtimeMs }` [index.d.ts:FileExplorerListing]
- `FileExplorerGitCode`: `'M' | 'A' | 'D' | 'R' | '?' | 'U'` [index.d.ts:FileExplorerGitCode]
- `FileExplorerBranch`: `{ name, upstream?, ahead, behind }` [index.d.ts:FileExplorerBranch]
- `FileExplorerGit`: `{ branch, files, lines, dirs }`, keyed by absolute path [index.d.ts:FileExplorerGit]
- `FileExplorerPreview`: `{ path, text, isMarkdown, note? }` [index.d.ts:FileExplorerPreview]
- `FileExplorerView`: `root`, `isPinned`, `expanded`, `cursor`, `top`, `showHidden`, `mode: 'tree' | 'search' | 'preview'`, `query`, `hits`, `hitCursor`, `preview?`, `note?` [index.d.ts:FileExplorerView]
- Module augmentation: `declare module 'claude-code'` adds `PluginState['file-explorer']` with the keys `view`, `dirs`, `git` (nullable), `activity`, `tick` and `editing` [index.d.ts:PluginState]

## Invariants

- `PluginState['file-explorer']` keys must match the atom keys that `../hooks/register.tsx` declares (`view`, `dirs`, `git`, `activity`, `tick`, `editing`) [index.d.ts:PluginState]
- `FileExplorerListing.entries` holds at most `MAX_ENTRIES` items (2000, set in `../hooks/tree.ts`), and the rest are counted in `omitted` [index.d.ts:FileExplorerListing]
- `FileExplorerView.isPinned` is true only when `/file-explorer <path>` or the header's `up` action chose the root, so a cwd change leaves the root alone [index.d.ts:FileExplorerView, ../hooks/register.tsx:headerAction,register(command.run)]
- `FileExplorerView.hits` are paths relative to the root, best first [index.d.ts:FileExplorerView]
- `editing` holds absolute paths of files Claude is writing right now [index.d.ts:PluginState]

## Side Effects

- None: declarations only, no runtime code [index.d.ts]

## Verification

- Run: `pnpm --filter file-explorer typecheck` (needs the git-ignored `.claude-plugin/types/`; see the repository root `AGENTS.md`) and `pnpm --filter file-explorer test`
