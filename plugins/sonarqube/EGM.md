# sonarqube

## Overview
Claude Code plugin that diagnoses SonarQube 9.x analyses (quality gate, measures, issues, rules, hotspots, branches and pull requests) through the read-only Web API. The plugin folder holds manifests (`.claude-plugin/plugin.json` with the `url` and sensitive `token` user options, `package.json`), `tsconfig.json` (extends the git-ignored `.claude-plugin/types/tsconfig.json`) and docs. All runtime code lives in `hooks/`, and the tool input types live in `types/`. `tests/` holds the `*.test.ts` files run by `claude plugin test .`, the host fake `host.ts`, the SonarQube `Ctx` fake `fake-api.ts`, and the tsc-only `schema-types.ts`.

## Subdirectories & Boundaries
- hooks: [./hooks/EGM.md](./hooks/EGM.md) - Hooks module (`register.tsx`) that registers eight read-only `sonarqube_*` tools on `session.start`, resolves the url and token from options or environment pairs, refuses repository-chosen credentials, and sends GET requests to fixed SonarQube endpoints.
- types: [./types/EGM.md](./types/EGM.md) - Ambient `McpToolInputs` augmentation of `claude-code` that types the eight tools' inputs and is checked against each `inputSchema` through `SchemaFor`.
