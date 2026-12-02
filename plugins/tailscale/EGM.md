# tailscale

## Overview
Claude Code plugin that reads or changes a tailnet through the Tailscale API (`https://api.tailscale.com/api/v2`), using the sensitive `apiKey` user option, or the `SPIDER_PLUGIN_OPTION_TAILSCALE_API_KEY` environment variable when the option is unset, `null` or blank. The plugin folder holds manifests (`.claude-plugin/plugin.json`, `package.json`), `tsconfig.json`, docs, and a `tests/` folder (`*.test.ts` run by `claude plugin test .` against `claude-code/testing`, shared path cases in `paths.ts`, and the tsc-only `schema-types.ts`). All runtime code lives in `hooks/`, and the tool input types live in `types/`.

## Subdirectories & Boundaries
- hooks: [./hooks/EGM.md](./hooks/EGM.md) - Hooks module (`register.tsx`, `api.ts`, `key.ts`) that registers `tailscale_get` and `tailscale_write` on `session.start`, resolves and vets the API key, validates paths, refuses whole-tailnet deletion, and calls the API through `$.http.fetch`.
- types: [./types/EGM.md](./types/EGM.md) - Ambient `McpToolInputs` augmentation of `claude-code` for the two tools' inputs, checked against their `inputSchema` through `SchemaFor`.
