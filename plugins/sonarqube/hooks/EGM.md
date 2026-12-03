# sonarqube/hooks

## Overview
The Claude Code hooks module of the sonarqube plugin. `hooks.json` loads only `./register.tsx`. On `session.start` it registers eight read-only tools. Each `tool.call` handler resolves the SonarQube url and token and answers a refusal text when no source is accepted. Otherwise it validates its input and, when that passes, sends HTTPS GET requests with Basic auth to a fixed set of Web API endpoints, returning compact JSON unless the tool throws [register.tsx:run]. `register.tsx` makes every host (`$`) call. `access.ts`, `api.ts`, `project.ts` and the tool files are pure modules with injected I/O.

## Interface
- `hooks.json`: `{ "modules": ["./register.tsx"] }` [hooks.json:modules]
- `register: Register`, called as `(on, options)` with the `url`/`token` user options [register.tsx:register]
- `on('session.start')`: awaits eight `$.tool.register` calls, then returns `next(e)` [register.tsx:register]
- One `on('tool.call', { tool: 'mcp__sonarqube__sonarqube_<name>' })` handler per tool, each with `.catch(failed)` [register.tsx:register]

| Tool | Inputs | Endpoint(s) |
| --- | --- | --- |
| `sonarqube_quality_gate` | projectKey?, branch?, pullRequest? | `/api/qualitygates/project_status` [quality.ts:qualityGate] |
| `sonarqube_measures` | metricKeys (required), projectKey?, branch?, pullRequest? | `/api/measures/component` [quality.ts:measures] |
| `sonarqube_file_measures` | metricKeys (required), scope, q?, sortMetric?, descending?, page?, pageSize? | `/api/measures/component_tree` with `qualifiers=FIL`, `strategy=all` [quality.ts:fileMeasures] |
| `sonarqube_issues` | scope, statuses?, severities?, type?, page?, pageSize? | `/api/issues/search` [issues.ts:issues] |
| `sonarqube_issue` | issueKey (required), scope | `/api/issues/search` with `issues=` [issues.ts:issue] |
| `sonarqube_rule` | ruleKey (required) | `/api/rules/show` [issues.ts:rule] |
| `sonarqube_hotspots` | scope, status?, page?, pageSize? | `/api/hotspots/search` [hotspots.ts:hotspots] |
| `sonarqube_branches` | projectKey?, branch? | `/api/project_branches/list` and `/api/project_pull_requests/list` [branches.ts:branches] |

"scope" in the table means the inputs projectKey?, branch? and pullRequest?. `scope()` checks only `branch`/`pullRequest`; `projectKey()` resolves the key separately [input.ts:scope, input.ts:projectKey].

- Module exports:
  - `access.ts`: `ENV_NAMES`, `OFF_TEXT`, `checkToken`, `checkUrl`, `declaredOptions`, `declaredEnv`, `repoChose` and `resolveAccess`, and the types `EnvName`, `Settings`, `AccessIo`, `Off`, `Source` and `Access` [access.ts:resolveAccess]
  - `api.ts`: `ENDPOINTS`, `SonarError`, `urlOf` and `sonar`, and the types `Endpoint`, `Params`, `Fetch` and `Sonar` [api.ts:sonar]
  - `input.ts`: `InputError`, `text`, `required`, `list`, `oneOf`, `integer`, `PAGE_SIZE_MAX`, `paging`, `scope`, `projectKey`, `json`, `isObject` and `arrayOf`, and the types `Ctx` and `Input` [input.ts:paging]
  - `project.ts`: `PROPERTIES_FILE = 'sonar-project.properties'`, `propertyKey`, `parentOf`, `foldersUp` and `findProjectKey`, and the type `ProjectIo` [project.ts:findProjectKey]
  - `issues.ts`: the tools `issues`, `issue` and `rule`, and `STATUSES`, `OPEN_STATUSES`, `SEVERITIES`, `TYPES`, `RULE_TEXT_MAX`, `issueOf` and `htmlText` [issues.ts:STATUSES]
  - `hotspots.ts`: the tool `hotspots` and `HOTSPOT_STATUSES` [hotspots.ts:HOTSPOT_STATUSES]
  - `branches.ts`: the tool `branches` and `LISTED_MAX` [branches.ts:LISTED_MAX]
  - `quality.ts`: the tools `qualityGate`, `measures` and `fileMeasures`, and `METRIC_KEYS_MAX` [quality.ts:METRIC_KEYS_MAX]
- `schema.ts`: the `AllOf` and `SchemaFor` types and the runtime identity `allOf`, which tie each `inputSchema` to `McpToolInputs` from [../types/EGM.md](../types/EGM.md) [schema.ts:SchemaFor]

## Invariants
- Credential order: the `url`/`token` options first. With neither option set, the first whole environment pair is used: `SPIDER_PLUGIN_OPTION_SONARQUBE_URL`/`_TOKEN`, then `SONARQUBE_URL`/`SONARQUBE_TOKEN`, then `SONAR_URL`/`SONAR_TOKEN`. A url and a token never come from different sources [access.ts:pick, access.ts:ENV_PAIRS]
- Only one option set refuses the call with `half-option`, without falling back to the environment. No whole source refuses it with `none` [access.ts:pick]
- The token must match `/^[\x21-\x7e]{1,512}$/` after trimming (`bad-token`). The url must parse as `https:` with no credentials, query or hash (`bad-url`). The base is the origin plus the pathname without trailing slashes, so a context path is kept [access.ts:checkToken, access.ts:checkUrl]
- Settings are read only after a whole, valid source is picked. A url or token value of the picked source that project or local settings declare and user settings do not refuses the call with `repo-option` or `repo-env`. A settings read that throws refuses it with `unreadable` [access.ts:resolveAccess, access.ts:repoChose]
- `OFF_TEXT` messages name options and variables, never the url or token values [access.ts:OFF_TEXT]
- Every request is a GET to a fixed `ENDPOINTS` path. Inputs set only query parameters [api.ts:urlOf, api.ts:ENDPOINTS]
- Requests carry `Authorization: Basic btoa(token + ':')` and `Accept: application/json` [api.ts:sonar]
- Error mapping. HTTP 401/403 becomes "SonarQube refused the token". 404 becomes "Not found in SonarQube". Other statuses of 400 and above become "SonarQube answered HTTP n" with the API errors or a 500-character body preview. A non-JSON body or a network failure also raises `SonarError` [api.ts:sonar, api.ts:BODY_PREVIEW]
- `InputError` and `SonarError` become `{ result, isError: true }`. Anything else reaches `failed`, which answers "The sonarqube tool failed before it could answer..." [register.tsx:run, register.tsx:failed]
- Output over `MAX_CHARS = 60_000` is cut with a `[cut at 60000 characters: page or filter for less]` note [register.tsx:reply]
- Inputs:
  - `branch` and `pullRequest` are mutually exclusive [input.ts:scope]
  - Values checked against an `allowed` set are matched case-insensitively and upper-cased; a list without one (`metricKeys`) is only trimmed [input.ts:list, input.ts:oneOf, quality.ts:metricKeysOf]
  - `page` must be 1-10000 (default 1) and `pageSize` 1-100 (default 20) [input.ts:paging]
  - `metricKeys` must hold 1-20 strings [quality.ts:metricKeysOf, quality.ts:METRIC_KEYS_MAX, input.ts:list]
- Defaults: issues use statuses `OPEN,CONFIRMED,REOPENED`, and hotspots use status `TO_REVIEW` [issues.ts:OPEN_STATUSES, hotspots.ts:hotspots]
- A missing `projectKey` is read from the nearest `sonar-project.properties` that yields a non-empty `sonar.projectKey`; a file without one is skipped. The search runs from `$.session.cwd()` up to the first folder that holds `.git` (directory or file), or covers only cwd outside a work tree. It uses the last `sonar.projectKey` in the file, read with Java properties rules [project.ts:findProjectKey, project.ts:foldersUp, project.ts:propertyKey, register.tsx:projectIo]
- `sonarqube_issue` detects a missing `projectKey` only when `branch` or `pullRequest` is given, always filters on `OPEN_STATUSES`, and answers `{ issue: null }` for a resolved, closed or absent issue [issues.ts:issue]
- `sonarqube_branches` lists at most `LISTED_MAX` (30) branches and 30 pull requests, the main branch first when it is listed (a `branch` filter keeps only the branches of that name and the pull requests whose source branch has it). A pull-request listing that fails with a `SonarError` becomes `{ error }` instead of failing the tool; other errors are rethrown [branches.ts:branches]
- Rule descriptions are cut at `RULE_TEXT_MAX = 6000` characters [issues.ts:rule]
- `schema.ts` is byte-identical to `plugins/tailscale/hooks/schema.ts` and `plugins/gitlab/server/schema.ts`; edit one and copy to all [schema.ts:header comment]
- The module subscribes to `tool.call`, which the repository's AGENTS.md says turns Code Mode off [register.tsx:register]

## Side Effects
- Registers eight host tools through `$.tool.register` on every `session.start` [register.tsx:register]
- Reads the `user`, `project` and `local` settings through `$.settings.read` [register.tsx:accessIo]
- Reads six environment variables through `$.env.get` [register.tsx:accessIo]
- Disk reads only: `$.session.cwd()`, `$.fs.exists('<dir>/.git')` and `$.fs.read('<dir>/sonar-project.properties')`. Read errors count as absent [register.tsx:projectIo]
- Network: HTTPS GET through `$.http.fetch` to the configured base. `sonarqube_branches` makes at most two requests and every other tool at most one. Nothing is written [register.tsx:run, api.ts:sonar, branches.ts:branches]

## Verification
- Run: `pnpm --filter sonarqube test`, which runs `claude plugin test .` from the plugin folder (and `pnpm --filter sonarqube validate`, `pnpm --filter sonarqube typecheck`)
