# bin

## Overview

The `antigravity-delegate` launcher. Claude Code puts the plugin's `bin/` folder on the Bash tool's `PATH`, so the delegate skill calls the command by name. The file is an extensionless Node script that loads the TypeScript CLI in [`../cli/EGM.md`](../cli/EGM.md).

## Interface

- `[antigravity-delegate]` Executable `antigravity-delegate <command> [flags]`; passes `process.argv.slice(2)` to `cli/main.ts:cli` and sets `process.exitCode` to its result. Commands and flags are documented in [`../cli/EGM.md`](../cli/EGM.md).

## Invariants

- `[antigravity-delegate:import]` Loads `../cli/main.ts` with a dynamic `import()`, which works whether Node treats the extensionless file as CommonJS or as a module; it needs Node 22.18 or later for type stripping.
- `[antigravity-delegate:import]` If loading fails, it prints `antigravity-delegate could not start (it needs Node 22.18 or later): <message>` to stderr and exits with code 70.

## Side Effects

- Writes to stderr only on a load failure; all other effects come from `cli/main.ts`. A rejection of `cli(...)` itself is not caught here (the rejection handler covers only the `import()`), so Node reports it as an unhandled rejection and exits 1.

## Verification

- Run: `pnpm --filter antigravity test`
