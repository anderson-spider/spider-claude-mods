# tailscale/hooks

## Overview
The Claude Code hooks module of the tailscale plugin. `hooks.json` loads only `./register.tsx`. On `session.start` it registers a read tool and a write tool. The `tool.call` handlers resolve the API key, check the path, and call the Tailscale API through `$.http.fetch`. JSON read responses lose their secret-named fields and can be filtered by `fields`; a body that is not JSON is not transformed. The reply carries at most `MAX_CHARS` (60,000) characters of the body. `api.ts` and `key.ts` are pure modules with injected fetch, settings and environment access.

## Interface
- `hooks.json`: `{ "modules": ["./register.tsx"] }` [hooks.json:modules]
- `register: Register`, called as `(on, options)` with `options.apiKey` [register.tsx:register]
- `on('session.start')`: registers the two tools through `$.tool.register`, then returns `next(e)` [register.tsx:register]
- Tool `tailscale_get`: `{ path: string (required), fields?: string[] }`. Its request is always `method: 'GET'` with `redact: true`. A non-array `fields` becomes `undefined`, and non-string `fields` entries are dropped [register.tsx:register]
- Tool `tailscale_write`: `{ method (required, enum POST/PUT/PATCH/DELETE), path (required), body?, ifMatch?: string }`. The method is upper-cased, and an invalid one returns `{ deny: 'Invalid method: ... Use POST, PUT, PATCH, DELETE.' }`. A non-string `ifMatch` becomes `undefined`. Write responses are not redacted [register.tsx:register]
- Handlers are `on('tool.call', { tool: 'mcp__tailscale__tailscale_get' | 'mcp__tailscale__tailscale_write' })` [register.tsx:register]
- Apart from the write tool's `deny`, handlers return `{ result: string }`, plus `isError: true` only on failure; a key refusal returns its `OFF_TEXT` that way [register.tsx:reply, register.tsx:run]
- Host calls: `$.tool.register`, `$.settings.read({ source })`, `$.env.get('SPIDER_PLUGIN_OPTION_TAILSCALE_API_KEY')` and `$.http.fetch` [register.tsx:register, register.tsx:keyIo, register.tsx:run]
- `api.ts` exports `BASE = 'https://api.tailscale.com/api/v2'`, `WRITE_METHODS`, `Fetch`, `Request`, `buildUrl`, `forbidden`, `transform`, `buildInit`, `format` and `call` [api.ts:BASE, api.ts:WRITE_METHODS, api.ts:Fetch, api.ts:Request, api.ts:buildUrl, api.ts:forbidden, api.ts:transform, api.ts:buildInit, api.ts:format, api.ts:call]
- `key.ts` exports `ENV_NAME`, `KeyIo`, `Off` (`no-key`, `bad-key`, `unreadable`, `repo-key`, `repo-env`), `OFF_TEXT`, `checkKey`, `declaresOption`, `declaresEnv` and `resolveKey` [key.ts:ENV_NAME, key.ts:KeyIo, key.ts:Off, key.ts:OFF_TEXT, key.ts:checkKey, key.ts:declaresOption, key.ts:declaresEnv, key.ts:resolveKey]
- `schema.ts` provides the `AllOf` and `SchemaFor` types and the runtime identity `allOf`, which tie the `inputSchema`s to [../types/EGM.md](../types/EGM.md) [schema.ts:AllOf, schema.ts:SchemaFor, schema.ts:allOf]

## Invariants
- Check order: invalid method (write only), then the key, then the path, then `forbidden`, then the fetch [register.tsx:register, key.ts:resolveKey, api.ts:call]
- The `apiKey` option wins as a whole. The environment variable `SPIDER_PLUGIN_OPTION_TAILSCALE_API_KEY` is read only when the option is unset, `null` or blank [key.ts:isSet, key.ts:resolveKey]
- `checkKey` gives `no-key` for `undefined`, `null` and blank strings, and `bad-key` for any other non-string. Otherwise the trimmed key must match `/^[\x21-\x7e]{1,512}$/` [key.ts:checkKey]
- Project and local settings are read only for a valid key, project first; both are read unless the project read throws. The call is refused in three cases:
  - `repo-key`: the key came from the option, and either settings file declares `pluginConfigs[tailscale|tailscale@*].options.apiKey`
  - `repo-env`: the key came from the environment variable, and either settings file declares the variable in `env`
  - `unreadable`: a settings read throws
  [key.ts:declaresOption, key.ts:declaresEnv, key.ts:resolveKey]
- `OFF_TEXT` names the option or variable, never the key [key.ts:OFF_TEXT]
- `buildUrl` refuses a path in any of these cases. The refusal reads "Invalid path: ... Use something like /tailnet/-/devices." [api.ts:buildUrl, api.ts:call]:
  - the path is not a string or does not start with `/`
  - it contains `..`, whitespace, a backslash, `#` or a control character
  - it has `%` before the `?`
  - it has an empty or `.` segment, other than one trailing slash
  - its URL pathname changes when parsed
- `forbidden` refuses only `DELETE /tailnet/{tailnet}` (whole-tailnet deletion) [api.ts:forbidden]
- Headers: `Authorization: Bearer <key>` and `Accept: application/json`, plus `If-Match` when `ifMatch` is non-empty. A string body is sent as-is, as `application/json` if it parses as JSON and as `application/hujson` otherwise. Any other body is sent through `JSON.stringify` as `application/json`; no body, no `Content-Type` [api.ts:buildInit]
- Read redaction drops `machineKey`, `nodeKey`, `tailnetLockKey`, `secret`, `s3SecretAccessKey`, `token` and any key ending in `Key`, `Secret` or `Token`. Redaction runs before `fields` picking, and a body that is not JSON passes through unchanged [api.ts:REDACTED_FIELDS, api.ts:isSecret, api.ts:transform]
- Output is `HTTP <status>`, then `ETag` when present, then the body. A body past `MAX_CHARS = 60_000` is cut there and gets a newline plus `…(truncated; use "fields" to request less)`, and `isError` is set when the response is not `ok` [api.ts:format]
- A throwing fetch returns `Call failed: <message>` with `isError` [api.ts:call]
- The write tool's description asks for user confirmation, but the code does not; beyond the key and path checks both tools share, it enforces only the method check and `forbidden` [register.tsx:register, register.tsx:run, api.ts:call]
- The module subscribes to `tool.call`, which the repository's AGENTS.md says turns Code Mode off [register.tsx:register]

## Side Effects
- Registers `tailscale_get` and `tailscale_write` through `$.tool.register` on every `session.start` [register.tsx:register]
- Reads the project and local settings through `$.settings.read`, and the key's environment variable through `$.env.get` [register.tsx:keyIo]
- Network: HTTPS requests to `https://api.tailscale.com/api/v2` + path through `$.http.fetch`. `tailscale_write` changes real tailnet state [api.ts:call, register.tsx:run]

## Verification
- Run: `pnpm --filter tailscale test` (and `pnpm --filter tailscale validate`, `pnpm --filter tailscale typecheck`)
