# gitlab MCP server

## Overview

A stdio MCP server that Claude Code starts from `../.mcp.json` (`node ${CLAUDE_PLUGIN_ROOT}/server/main.ts`). It exposes six GitLab tools to the main agent over JSON-RPC 2.0 on stdin/stdout. For each call it resolves the GitLab host, token and project from the call's `host` and `project` inputs, the repository's git remote and the plugin options (or their environment variables), then runs the tool against the GitLab REST API v4; a host, token or project refusal ends the call before the tool runs [run.ts:run]. Node runs the `.ts` files through type stripping; there is no build step.

Layering:

| Layer | Files | Role |
| --- | --- | --- |
| Entry / transport | `main.ts`, `mcp.ts` | Read options, speak JSON-RPC, dispatch `tools/call` |
| Host wiring | `node.ts` | Real `git`, `ssh`, `fetch`, env, settings reads and clock (`Deps`) |
| Call pipeline | `run.ts`, `remote.ts`, `tokens.ts`, `errors.ts` | Host/token/project resolution, refusals, error text, token masking |
| API client | `api.ts`, `context.ts` | `Api` over `https://<host>/api/v4`, `Ctx` and shared input helpers |
| Tools | `tools.ts`, `inputs.ts`, `schema.ts`, `mr.ts`, `comments.ts`, `pipelines.ts`, `joblog.ts`, `labels.ts`, `users.ts` | Tool specs and per-tool action dispatchers |

## Interface

### MCP surface

- JSON-RPC methods handled: `initialize`, `ping`, `tools/list`, `tools/call`, `notifications/roots/list_changed`; other notifications are ignored; replies to the server's own `roots/list` requests are matched by id [mcp.ts:server]
- `initialize` echoes the client's `protocolVersion` when it is a string, without checking it, else answers `PROTOCOL = '2025-06-18'`; `serverInfo {name: 'gitlab', version: '1'}`, capabilities `{tools: {}}` [mcp.ts:server, mcp.ts:PROTOCOL]
- Tools, listed in `SPECS` and bound in `TOOLS` [tools.ts:SPECS, tools.ts:TOOLS]:

| Tool | Handler | `action` / mode values |
| --- | --- | --- |
| `gitlab_mr` | `mr` [mr.ts:mr] | `list`, `get`, `status`, `create`, `update`, `diff`, `commits`, `approve`, `unapprove`, `rebase`, `merge` |
| `gitlab_mr_comment` | `comment` [comments.ts:comment] | `list`, `unresolved`, `drafts`, `comment`, `reply`, `line`, `edit`, `resolve`, `unresolve`, `publish` |
| `gitlab_pipeline` | `pipeline` [pipelines.ts:pipeline] | `list`, `jobs`, `wait`, `run`, `retry`, `cancel`, `play`, `artifacts` |
| `gitlab_job_log` | `jobLog` [joblog.ts:jobLog] | `mode`: `errors` (default), `tail`, `full`; `jobId` required |
| `gitlab_label` | `label` [labels.ts:label] | `list`, `create` |
| `gitlab_user` | `user` [users.ts:user] | no action; optional `username` (absent, `me` or `@me` = token owner) |

- `ToolInputs` is the typed input of every tool [inputs.ts:ToolInputs]; `ToolSpec` is a tool's `{name, description, inputSchema}` [tools.ts:ToolSpec]

### Module exports

- `server(deps: ServerDeps): Server`, `folderOf(roots)`, `PROTOCOL`, types `CallContext {cwd, progress}`, `Server {receive}`, `ServerDeps {write, call, log?, rootsTimeoutMs?}` [mcp.ts:server]
- `run(deps, tool, input, options): Promise<Reply>`; types `Deps {git, ssh, fetch, env, settings, clock}`, `Options {tokens?, defaultHost?}`, `Reply {text, isError?}`, `Tool = (ctx, input) => Promise<string>` [run.ts:run]
- `nodeDeps(cwd, beat): Deps`, `nodeFetch(url, init, fetcher?)`, `settingsAt(cwd, read?)` [node.ts:nodeDeps]
- `gitlab(fetch, host, project, token): Api`; `GitlabError(status, message, method)`, `NoProjectError`, `errorMessage`, `nextPage`; types `Fetch`, `FetchResponse`, `Query`, `Page`, `Api` [api.ts:gitlab]
- `makeCtx(api, branch, clock, foreign?)`, `InputError`, `NoMrError`, `MAX_CHARS`, `MAX_PER_PAGE`, `clip`, `json`, `str`, `strings`, `bool`, `id`, `need`, `paging`, `items`, `more`, `mrIid`, `writable`, `username`, `userIds`; types `Ctx`, `Clock`, `User` [context.ts:makeCtx]
- `parseRemote`, `projectPath`, `hostName`, `sshHostname`, `locate`, `currentBranch`, `NO_REMOTE`; types `Git`, `Ssh`, `Location` [remote.ts:parseRemote]
- `parseTokens`, `resolveToken`, `resolveDefaultHost`, `declaresOption`, `declaresEnv`, `isSet`, `offText`, `ENV_NAME`, `DEFAULT_HOST_ENV`; types `TokenIo`, `Off` [tokens.ts:resolveToken]
- `hint(err, project, host)`, `errorText(err, project, host)` [errors.ts:errorText]
- `allOf`, types `AllOf`, `SchemaFor` (compile-time schema checks) [schema.ts:allOf]
- View and helper exports: `summary`, `withDraft`, `statusView` [mr.ts:summary]; `draftView`, `discussionView`, `unresolvedView` [comments.ts:discussionView]; `pipelineView`, `jobView`, `variables`, `POLL_MS` [pipelines.ts:pipelineView]; `cleanLog`, `errorExcerpt`, `failureSnippet`, `ERROR_LINE`, `SNIPPET_CHARS` [joblog.ts:cleanLog]; `labelView`, `findLabel`, `ensureLabel`, `requireLabels`, `DEFAULT_COLOR` [labels.ts:ensureLabel]; `userView` [users.ts:userView]
- Per-tool input types, derived from `ToolInputs`: `MrAction`, `MrInput` [mr.ts:MrInput]; `CommentAction`, `CommentInput` [comments.ts:CommentInput]; `PipelineAction`, `PipelineInput` [pipelines.ts:PipelineInput]; `LogInput` [joblog.ts:LogInput]; `LabelAction`, `LabelInput` [labels.ts:LabelInput]; `UserInput` [users.ts:UserInput]

## Invariants

### Credentials and host resolution

- `main.ts` reads `SPIDER_GITLAB_OPTION_TOKENS` and `SPIDER_GITLAB_OPTION_DEFAULT_HOST` (set by `.mcp.json` from `${user_config.*}`), treats empty as unset, and deletes both from `process.env` so `git`/`ssh` children do not inherit them [main.ts:options]
- The `tokens` option is a whole source: when set, the `SPIDER_PLUGIN_OPTION_GITLAB_TOKENS` environment variable is ignored, and pairs from the two sources are never mixed [tokens.ts:resolveToken, tokens.ts:ENV_NAME]
- Tokens are `host=token` pairs split on whitespace or commas; one malformed pair, bad host, bad token or repeated host refuses the whole source as `bad-tokens` [tokens.ts:parseTokens]
- Token format is printable ASCII without space, `,` or `=`, at most 512 chars; token-list host format is `/^[a-z0-9.-]+(:\d{1,5})?$/` [tokens.ts:TOKEN, tokens.ts:HOST]
- A token goes only to the host it is paired with; an unpaired host is `no-host` [tokens.ts:resolveToken]
- A tokens or defaultHost source that the repository's `.claude/settings.json` or `.claude/settings.local.json` declares (as a `pluginConfigs` option for `gitlab`/`gitlab@*` or as an `env` entry) is refused (`repo-tokens`, `repo-env`, `repo-default-host`); settings are read only once a token for the host, or a defaultHost value, was found, and settings that then cannot be read or parsed refuse the call (`unreadable`); a missing file declares nothing [tokens.ts:resolveToken, tokens.ts:resolveDefaultHost, node.ts:settingsAt]
- Refusal texts name the option or variable, never a token value [tokens.ts:offText]
- Host order: explicit `host` input (must pass `hostName`, never a URL), else the git remote's host (`origin`, else the first remote), resolving an SSH remote's alias via `ssh -G` when its host has no paired token; the `defaultHost` option or `SPIDER_PLUGIN_OPTION_GITLAB_DEFAULT_HOST` is used only when there is no remote, the remote is not a GitLab project URL `locate` can parse, or the remote host is `no-host` [run.ts:run, run.ts:fromRemote, run.ts:onHost, remote.ts:locate]
- The project defaults to the remote's project only when the remote host equals the target host, directly or as an SSH alias `ssh -G` resolves to it; an explicit `project` must be `group/project` or a numeric id, never a URL [run.ts:onHost, remote.ts:projectPath]
- A call is `foreign` when there is no current project or the named project differs (case-insensitive); in a foreign project the current branch is never used, so MR-scoped actions need an explicit `iid` [run.ts:run, context.ts:makeCtx, context.ts:mrIid]
- Whatever a tool run answers, success or error, has the token replaced by `[token]`; refusals issued before the tool runs (host, token, project) are fixed texts plus host names and are not masked [run.ts:run]
- The remote URL is never echoed in errors [remote.ts:locate]

### MCP transport

- Invalid JSON gets `-32700` with id `null`; valid JSON that is not an object (`null`, a number, a string, an array) gets `-32600` with id `null`; an unknown method with an id gets `-32601`; an unknown tool name gets `-32602`; non-object arguments become `{}` [mcp.ts:server]
- A tool that throws is answered by `run`, unlogged, as an `isError` text: an `InputError` message as is, a `GitlabError` through `errorText`, `NoProjectError` as a request to name the project, anything else as `Call to <host> failed: <message>` [run.ts:run]
- A `call` that rejects (an error `run` did not turn into a reply) is logged to stderr and answered with a generic `isError` text, never a stack [mcp.ts:server]
- `tools/call` is not awaited, so calls run concurrently [mcp.ts:server]
- The working folder comes from the client's first root (`roots[0]`) only when it is a `file://` URI, requested only when the client supports roots, on each call until a `file://` first root is found and again after `notifications/roots/list_changed`; the request times out after `rootsTimeoutMs` (default 2000 ms); a timeout or a non-`file://` first root falls back to the last known folder, then `process.cwd()` [mcp.ts:folderOf, mcp.ts:server, main.ts:mcp]
- Progress notifications are sent only when `_meta.progressToken` is a string or number [mcp.ts:server]

### API and input handling

- Every URL the `Api` builds starts with `https://<host>/api/v4` (a redirect hop goes where the response points, see below); project paths go through `encodeURIComponent`; a project-scoped call with no project throws `NoProjectError` [api.ts:gitlab]
- A non-ok response throws `GitlabError`; its message is cut to 500 chars; `errorText` adds a per-status hint (401, 403 by method, 404, 405/406, 409) [api.ts:errorMessage, errors.ts:hint]
- Redirects: at most 3 hops; `PRIVATE-TOKEN` is dropped on any hop whose origin differs from the original request's [node.ts:nodeFetch, node.ts:REDIRECTS]
- `git` runs with a 10 s timeout, `ssh` with 5 s, both with a 1 MiB buffer [node.ts:nodeDeps, node.ts:processRun]
- `clip` cuts at `MAX_CHARS = 60_000` with a hint: MR `list` and `diff`, comment `list`, `unresolved` and `drafts`, label `list`, pipeline `jobs` and an ended `wait` (a `finished: false` answer is not clipped), job log `errors` and `full`; job log `tail` keeps its last lines within `MAX_CHARS`; other replies are not clipped [context.ts:clip, joblog.ts:numberedTail]; `perPage` above `MAX_PER_PAGE = 100` is an `InputError` [context.ts:paging]
- `id()` accepts only positive safe integers or digit strings; `str()` rejects blank strings; `bool()` accepts only real booleans [context.ts:id, context.ts:str, context.ts:bool]
- The current branch's MR is found only among open, non-fork MRs; zero matches is `NoMrError`, more than one is refused, never guessed [context.ts:mrIid]
- Writes on an MR whose author is not the token's user are refused unless `allowOthers === true` [context.ts:writable]; this covers MR `update`, `approve`, `unapprove`, `rebase`, `merge`, every comment write (drafts included) and MR pipeline runs [mr.ts:mr, comments.ts:comment, pipelines.ts:run]

### Tool rules

- `merge` needs an explicit `iid` and the full head `sha` (40 or 64 hex); it refuses a non-open MR, a draft, conflicts, unresolved blocking discussions, or a head that moved [mr.ts:merge]
- `merge` target guard: `main`, `master` and `develop` are allowed; any `release*` target is refused; any other target is refused unless GitLab reports it unprotected, and a failed branch lookup refuses; `allowProtectedTarget: true` bypasses [mr.ts:checkTarget]
- `create` defaults `sourceBranch` to the current branch, `targetBranch` to the project's default branch, and assignees to the token's user; `draft` adds or strips a `Draft:`-style prefix [mr.ts:create, mr.ts:withDraft]
- Missing labels are refused unless `createMissingLabels`, so GitLab never creates a label silently [labels.ts:requireLabels, mr.ts:checkLabels]
- `status` reports blockers (state, draft, conflicts, blocking discussions, approvals left, merge status) and reports the pipeline without judging it; 403/404 on approvals become absent [mr.ts:statusView, mr.ts:optional]
- No tool deletes comments, drafts or labels [comments.ts:comment, labels.ts:label]
- `draft: true` is allowed only for `comment`, `reply`, `line` and `edit`; discussion ids match `/^[0-9a-f]{1,64}$/i`; line comments need `path` and `line` or `oldLine` [comments.ts:comment, comments.ts:DISCUSSION, comments.ts:spot]
- `unresolved` reads at most 20 pages of discussions and cuts note bodies at 1500 chars [comments.ts:unresolved, comments.ts:BODY_CHARS]
- `gitlab_pipeline run` refuses `iid` with `ref`; with `variables` it refuses `iid` and runs a pipeline on `ref` (branch or tag) or the current branch, never an MR pipeline; variables are `KEY=value` with a key matching `/^[A-Za-z_][A-Za-z0-9_]{0,254}$/` [pipelines.ts:run, pipelines.ts:variables]
- `wait` polls every 15 s (`POLL_MS`) for 10 minutes by default, 30 at most, while the status is active; a pipeline still active at the deadline is answered `finished: false` with no logs, an ended one with logs of at most 5 failed jobs, non-allowed failures first [pipelines.ts:wait]
- `gitlab_job_log` `pattern` is a case-insensitive regex (invalid is an `InputError`); excerpts keep 3 lines of context around each match, at most 300 lines of matches and context together, then the log's last 30 lines; logs are cleaned of ANSI codes and section markers [joblog.ts:jobLog, joblog.ts:cleanLog, joblog.ts:errorExcerpt]
- Label `color` must be `#rgb` or `#rrggbb` (default `#428BCA`); a 409 on create returns the existing label when a second lookup finds it, else the 409 is rethrown [labels.ts:COLOR, labels.ts:ensureLabel]
- `gitlab_user` usernames match `/^[\w.-]{1,255}$/` after stripping `@`; `gitlab_mr list` filters (`author`, `assignee`, `reviewer`) are not checked against it [users.ts:USERNAME, context.ts:username]
- Each tool's `inputSchema` satisfies `SchemaFor` of its `ToolInputs` entry and every action enum is built with `allOf`, so a missing or duplicate action fails `tsc` [tools.ts:SPECS, schema.ts:allOf]; `schema.ts` is a shared copy kept identical across plugins (see the repository `AGENTS.md`)

## Side Effects

- Reads JSON-RPC lines from stdin, writes one JSON message per line to stdout, logs to stderr [main.ts:mcp, mcp.ts:server]
- Sends `roots/list` requests and `notifications/progress` (`waiting` while a pipeline wait sleeps) to the client [mcp.ts:server, main.ts:mcp, node.ts:nodeDeps]
- Reads and deletes `SPIDER_GITLAB_OPTION_TOKENS` / `SPIDER_GITLAB_OPTION_DEFAULT_HOST`; reads `SPIDER_PLUGIN_OPTION_GITLAB_TOKENS` / `SPIDER_PLUGIN_OPTION_GITLAB_DEFAULT_HOST` [main.ts:options, run.ts:run]
- Reads `<cwd>/.claude/settings.json` and `<cwd>/.claude/settings.local.json` [node.ts:settingsAt]
- Runs `git remote get-url origin`, `git remote`, `git remote get-url <first>`, `git rev-parse --abbrev-ref HEAD`, and `ssh -G <alias>` (config lookup only, no connection) [remote.ts:locate, remote.ts:currentBranch, remote.ts:sshHostname]
- HTTPS requests to `https://<host>/api/v4` with the `PRIVATE-TOKEN` header [api.ts:gitlab]:
  - Reads: `/user`, `/users`, `/merge_requests` at the API root (`list` with `allProjects`), merge requests (list, get, approvals, approval_state, diffs or changes, commits, discussions, draft_notes, pipelines), `/repository/branches/:name`, project root, labels, pipelines, pipeline jobs and bridges, jobs and job traces [context.ts:makeCtx, mr.ts:mr, comments.ts:comment, labels.ts:label, pipelines.ts:pipeline, joblog.ts:jobLog, users.ts:user]
  - MR writes: `POST merge_requests`, `PUT merge_requests/:iid`, `PUT .../merge`, `POST .../approve|unapprove`, `PUT .../rebase` [mr.ts:mr]
  - Comment writes: `POST`/`PUT` on notes, discussions and draft_notes, `PUT .../draft_notes/:id/publish`, `POST .../draft_notes/bulk_publish` [comments.ts:comment, comments.ts:draft]
  - Label writes: `POST /labels` (directly or through `createMissingLabels`) [labels.ts:ensureLabel]
  - Pipeline writes: `POST merge_requests/:iid/pipelines`, `POST /pipeline`, `POST /jobs/:id/retry|cancel|play`, `POST /pipelines/:id/retry|cancel` [pipelines.ts:run, pipelines.ts:pipeline]
  - A redirect (a job log in object storage) is followed as `GET` to its `Location`, any origin, at most 3 hops, without `PRIVATE-TOKEN` to an origin other than the request's [node.ts:nodeFetch]
- Sleeps through `setTimeout` while polling a pipeline, for up to 30 minutes [node.ts:nodeDeps, pipelines.ts:wait]

## Verification

- Run: `pnpm --filter gitlab test` (from the repository root; `node --test 'tests/*.test.ts'` in `plugins/gitlab`)
- Type check: `pnpm --filter gitlab typecheck` (`tsc`)
