# cli

## Overview

The `antigravity-delegate` command, written as type-stripped TypeScript that Node 22.18 or later runs directly (imports carry `.ts`, erasable syntax only). It drives Google's agy CLI over ACP (newline-delimited JSON-RPC 2.0 on stdio), answers every permission request agy sends through a mode policy, runs reviews and implementations in detached, locked git worktrees under a private state folder, and records each task in its own folder. `main.ts` parses arguments, `run.ts` runs one task, and the remaining files are its building blocks.

| File | Role |
| --- | --- |
| `main.ts` | Argument parsing, subcommands, signal handling |
| `run.ts` | One task end to end: brief, quota gate, worktree, ACP turn, result files, summary |
| `acp.ts` | One ACP turn against `agy acp`: session setup, prompt, permission answers, timeouts, retries |
| `jsonrpc.ts` | Pure JSON-RPC 2.0 peer over injected callbacks (write, request and notification handlers, log) |
| `policy.ts` | Permission decisions by mode and realpath scope |
| `agy.ts` | Locating agy, scrubbed environment, private agy home, models, redaction |
| `quota.ts` | Parsing and caching `agy -p /usage`, quota gate |
| `review.ts` | Hardened git wrapper, review target and worktree, findings parsing |
| `implement.ts` | Implementation worktree and patch collection |
| `tasks.ts` | Task records, ids, atomic JSON writes, session locks, pruning |
| `process.ts` | Bounded child process runner with process-group kill |
| `errors.ts` | Classifying a failed turn into a reason and message |

## Interface

- `[main.ts:cli]` `cli(argv, io)` returns an exit code; `[main.ts:Io]` is the injected `out`, `err`, `env`, `now`, `cwd?`. It accepts exactly one positional command:
  - `doctor`: checks Node (>= 22.18, `nodeOk`), agy, its version, sign-in, the agy home and quota; prints `ok`/`FAIL` lines or `{ok, checks}` with `--json`.
  - `models`: lists `id  name  (third party)` lines, Gemini first (`sortModels`), or a JSON array.
  - `quota`: prepares the agy home, reads usage, prints one `bucketLine` per bucket, or JSON.
  - `run`: starts a task through `run.ts:runTask`.
  - `follow --task <id>`: continues a finished task's agy session through `runTask` with `follow`.
- `[main.ts:OPTIONS]` Flags: `--agy-path`, `--json`, `--help`/`-h`, `--mode`, `--role`, `--brief-file`, `--model`, `--effort`, `--base`, `--commit`, `--minutes`, `--idle-minutes`, `--force`, `--task`.
- `[run.ts:RUN_EXIT]` (re-exported as `[main.ts:EXIT]`): `ok 0`, `failed 1`, `usage 2`, `unavailable 3`, `needsApproval 4`, `cancelled 130`.
- `[run.ts:runTask]` `runTask(io: RunIo, args: RunArgs)` runs one `run` or `follow` task and returns a `RUN_EXIT` code. `[run.ts:rulesOf]` returns the closing rules line of the prompt for a mode.
- `[tasks.ts:ROLES]` Roles `ask`, `search`, `analysis`, `review` (type `[tasks.ts:Role]`); `[policy.ts:MODES]` modes `read-only`, `implement` (type `[policy.ts:Mode]`).
- `[tasks.ts:Status]` Task status `running`, `completed`, `needs_approval`, `failed`, `cancelled`. `[tasks.ts:Task]` is the record stored as `task.json`.
- Task folder `<state>/tasks/<id>/` (`[tasks.ts:createTaskDir]`, `[run.ts:runTask]`): `brief.md`, `task.json`, `answer.md`, `findings.json` (reviews), `patch.diff` (implement, or copied from the parent on a follow-up of a change). Ids match `[tasks.ts:TASK_ID]` `^\d{8}-\d{6}-[0-9a-f]{6}$`.
- `[acp.ts:levelsOf]` returns the `thought_level` values a `configOptions` list offers (flat or grouped), none when it lists none. `[acp.ts:runTurn]` ACP requests sent, in order: `initialize` (protocol 1, no `fs` and no `terminal` capability, `clientInfo.name` `spider-antigravity`), `session/resume` or `session/new` (always `mcpServers: []`), `session/set_mode` (`default`), `session/set_model` when a model is given, `session/set_config_option` (`thought_level`) when an effort is given, `session/prompt`; notification `session/cancel`. Handled from agy: request `session/request_permission`, notification `session/update` (`agent_message_chunk` text, `tool_call` titles as progress). Takes `[acp.ts:TurnInput]` (agy argv, cwd, env, prompt, `resumeSessionId?`, `model?`, `effort?`, `decide`, `deadlineMs`, `idleMs`, `signal?`, `onUpdate?`, `clientVersion`). Returns `TurnResult` with `[acp.ts:Refusal]` `{kind, title, reason}` entries and `[acp.ts:ErrorKind]` `model_unavailable | effort_unavailable | timed_out | idle | agent_error | resume_failed | no_answer`.
- `[jsonrpc.ts:peer]` takes `[jsonrpc.ts:PeerDeps]` (`write`, `onRequest?`, `onNotification?`, `log?`) and returns a `[jsonrpc.ts:Peer]` with `request`, `notify`, `feed`, `close`; `[jsonrpc.ts:RpcError]` carries `code` and `data`.
- `[policy.ts:decide]` maps `(mode, Scope, toolCall)` to `Decision {allow, reason?}`; `[policy.ts:outcomeOf]` turns it into the `session/request_permission` result; `[policy.ts:canonicalPath]`, `[policy.ts:isWithin]`, `[policy.ts:isMode]`.
- `[agy.ts:pathsOf]` returns `[agy.ts:Paths]` `{state, geminiDir, tasks, worktrees}`: state folder `$XDG_STATE_HOME/spider-antigravity` (only when absolute) or `$HOME/.local/state/spider-antigravity`, with `gemini/`, `tasks/`, `worktrees/`. Also `locateAgy`, `agyEnv`, `agyVersion`, `parseModels`, `listModels` (`[agy.ts:Model]` `{id, name, thirdParty}`), `privateDir`, `prepareHome`, `redact`, `firstLine`, `PROFILE` (`spider-antigravity`), `PROFILE_SETTINGS`, `HOME_CONFIG`.
- `[quota.ts]` `parseUsage` (`[quota.ts:Bucket]` `{id, label, window, remaining, resetsAt?}`), `bucketsFor`, `gateOf` (`[quota.ts:Gate]` `{verdict: ok | warn | refuse, lowest?}`), `bucketLine`, `resetText`, `cachedUsage`, `readUsage`, `WARN_AT` 0.3, `REFUSE_AT` 0.1, `USAGE_CACHE_MS` 5 minutes.
- `[review.ts]` `git` (`[review.ts:GitResult]` `{code, stdout, stderr}`), `why`, `projectRoot`, `resolveTarget` and `rangeOf` (`[review.ts:Target]` `{base}` or `{commit, parent}`), `makeReviewWorktree` (`[review.ts:ReviewWorktree]` `{path, range, files, diffPath, untracked}`), `removeWorktree`, `sweepWorktrees`, `reviewPrompt`, `findingsOf` (`[review.ts:Finding]` `{priority, title, path, line, detail}`), `findingLine` (`[P#] <title> — <path>:<line>`), `DIFF`, `DIFF_FILE` (`.agy-review.diff`), `PRIORITIES` `P0`-`P3`.
- `[implement.ts]` `headOf`, `uncommittedOf`, `makeTaskWorktree`, `patchOf` (returns `[implement.ts:Patch]` `{diff, changed}`).
- `[tasks.ts]` `isRole`, `newTaskId`, `writeJson`, `saveTask`, `loadTask`, `createTaskDir`, `alive`, `lockSession`, `pruneTasks`.
- `[process.ts:runProcess]` bounded child process, `(argv, [process.ts:RunOptions] {cwd?, env?, timeoutMs, killGraceMs?, maxBytes?})`, returning `RunResult {code, signal, stdout, stderr, timedOut, truncated?, spawnError?}`.
- `[errors.ts:classify]` maps a failed turn to `Failure {reason, message}`, `Reason` one of `quota exhausted`, `signed out`, `timed out`, `idle`, `model unavailable`, `effort unavailable`, `resume failed`, `cancelled`, `no answer`, `agy error`. Also `durationMs` (Go duration to ms), `quotaResetOf` (reset time from agy's error texts), `resetSentence`.

## Invariants

- `[main.ts:given]` A flag value that is empty or contains `${user_config.` counts as not given (Claude Code can leave plugin-option placeholders unfilled).
- `[main.ts:task]` `--mode` defaults to `read-only`; `--role` defaults to `ask` for `follow` and `analysis` for `implement`, otherwise it is required. `--brief-file` is required; `follow` requires `--task` and refuses `--base`/`--commit`. `[main.ts:minutesOf]` `--minutes` (30) and `--idle-minutes` (15) must be in (0, 1440]. `run` refuses `--task`.
- `[main.ts:cli]` `run`/`follow` flags (`TASK_OPTIONS`) on `doctor`/`models`/`quota` are a usage error, as are an unknown flag, an unknown command and extra positionals; no command prints the usage and exits 2, `--help` exits 0. `models` exits 3 when agy is missing or `agy models` fails or lists no model; `quota` exits 3 when agy is missing, 1 when the home or the usage read fails; `doctor` exits 3 when agy is missing or the sign-in check fails, 1 on any other failed check.
- `[main.ts:task]` The first SIGTERM or SIGINT aborts the task (it ends `cancelled`, worktree removed); a second one exits with 130 at once.
- `[policy.ts:decide]` Every permission request is decided here, failing closed: `think` and `fetch` are allowed; `read`/`search` need named locations all inside the read roots (task cwd and agy home) by realpath; `edit`/`delete`/`move` only in `implement` and only inside the task worktree; `execute` and unknown kinds are refused. In a `read`/`search`/`edit`/`delete`/`move` call, a location with an empty path or a `..` segment refuses the whole call; no edit may touch a `.git` or `.gitattributes` segment, checked lexically and by realpath.
- `[acp.ts:runTurn]` Any agy request other than `session/request_permission` gets JSON-RPC error -32601. An effort not among the `thought_level` levels agy lists fails before it is set; when agy lists none, `session/set_config_option` is sent and only agy's rejection gives `effort_unavailable`. The deadline gives `timed_out`, inactivity gives `idle`. After a refusal followed by an empty `end_turn`, agy is prompted again with `RETRY_PROMPT`, up to `MAX_RETRIES` (4) times. Teardown always closes the peer, SIGTERMs the process group and SIGKILLs it after `EXIT_GRACE_MS`; `cancelTurn` SIGKILLs after `CANCEL_GRACE_MS`.
- `[agy.ts:agyEnv]` agy never inherits `GEMINI_*`, `GOOGLE_*`, `AGY_*` or `CLOUDSDK_*`.
- `[agy.ts:privateDir]` / `[agy.ts:prepareHome]` The state folder and agy home are private (created with mode 0700; a symlink, a non-directory or another owner is refused, a wider mode is narrowed to 0700); the agy home must configure no MCP servers, hooks, plugins or skills (`configuresNothing` fails closed on oversized or unparsable files).
- `[agy.ts:firstLine]` agy's error text shown to the user (`[errors.ts:classify]` messages, `agyVersion`, `listModels` and `readUsage` errors) is redacted (`redact`: project, location, region, zone, consumer) and cut to 300 characters; its answer, refusal titles and quota labels are shown unredacted.
- `[review.ts:git]` Every git call carries `[review.ts:SAFE]` (`-c core.fsmonitor=false -c core.hooksPath=/dev/null`), with `GIT_TERMINAL_PROMPT=0` and `GIT_OPTIONAL_LOCKS=0`; diffs use `[review.ts:DIFF]` (no external diff or textconv, fixed color, prefixes and relative settings). Output over `MAX_DIFF` (64 MB) is refused, never cut. `[review.ts:resolveTarget]` Refs must match `REF` (no leading `-`); diff argv ends with `--` (`[review.ts:makeReviewWorktree]`, `[implement.ts:patchOf]`).
- `[implement.ts:makeTaskWorktree]` The worktree's git folder is read before agy starts and later git calls name it (`--git-dir`/`--work-tree`), so a rewritten `.git` file is not followed.
- `[run.ts:runTask]` The person's checkout is never written: reviews, implementations and follow-ups of a change run in a detached, locked worktree under `<state>/worktrees/<id>`, removed in a `finally` that also releases the session lock. Each task first sweeps worktrees of tasks not running (`[review.ts:sweepWorktrees]`). `[review.ts:removeWorktree]` unlocks before removing.
- `[run.ts:runTask]` A brief must be non-empty and at most 200,000 characters. agy missing exits 3, a refused agy home 1; a review outside a git repository, a bad `--base`/`--commit`, or `implement` without a commit at HEAD ends `failed` with exit 2. A follow-up needs a parent task with an agy session (else exit 2). The quota gate refuses at or below 10% left unless `--force` (exit 1), warns at or below 30% (`[quota.ts:gateOf]`); an unreadable quota starts the task with a warning. On `run`, `--mode implement` with role `review` is a usage error (exit 2). A follow-up of a task still running with a live pid is refused; `review` becomes `ask` on a follow-up; the parent's `patch.diff` is applied in the new worktree. In `implement`, the patch is collected whatever the turn's end (failed or cancelled too). A failure `[errors.ts:classify]` calls `no answer`, with refused actions, ends `needs_approval` (exit 4).
- `[run.ts:save]` Saves of one task are chained so a progress save never lands after the final record.
- `[tasks.ts:writeJson]` JSON is written atomically (temp file mode 0600, then rename). `[tasks.ts:lockSession]` One live turn per agy session: the lock is created exclusively, a stale lock is taken over only under a `.takeover` guard file. `[tasks.ts:alive]` liveness is the pid alone. `[tasks.ts:pruneTasks]` keeps the newest 50 tasks and none older than 7 days, sparing named ids.
- `[process.ts:runProcess]` Children run detached with stdin ignored; on timeout the group gets SIGTERM then SIGKILL; output keeps only the last `maxBytes`.

## Side Effects

- Processes: `agy acp --gemini-dir=<state>/gemini --cli_dir_name=spider-antigravity --disable-telemetry` (`[run.ts:runTask]`, spawned by `[acp.ts:runTurn]`); `agy --version`, `agy models` (`[agy.ts]`); `agy -p /usage --output-format json` in `<state>/tasks`, without `--gemini-dir` (`[quota.ts:readUsage]`, cwd from `[run.ts:runTask]`, `[main.ts:quota]`, `[main.ts:doctor]`); `git` diff, rev-parse, symbolic-ref, ls-files, status, `worktree add --detach --lock`/`unlock`/`remove --force --force`/`prune`, `add -A`, `apply --index --binary` (`[review.ts]`, `[implement.ts]`); `rm -rf --` on a worktree folder when `git worktree remove` fails or no repository is known (`[review.ts:removeWorktree]`, `[review.ts:sweepWorktrees]`).
- Disk under the state folder: creates private directories and writes `gemini/antigravity-cli/spider-antigravity/settings.json` and `gemini/config/config.json` (`[agy.ts:prepareHome]`); task folders and their files (`[tasks.ts]`, `[run.ts]`); `usage.json` quota cache (`[quota.ts:cachedUsage]`); `locks/<session>.lock` and `.takeover` files (`[tasks.ts:lockSession]`); worktrees and `.agy-review.diff` inside them (`[review.ts:makeReviewWorktree]`); deletes old task folders (`[tasks.ts:pruneTasks]`); a follow-up whose changes cancel the parent's deletes the copied `patch.diff` (`[run.ts:runTask]`). Writes the project repository's git metadata through `git worktree` commands, and through `add -A` (`[implement.ts:patchOf]`) and `apply --index --binary` (`[implement.ts:makeTaskWorktree]`) run with `--git-dir` at the worktree's own git folder (`<repo>/.git/worktrees/<id>`); `add -A` also writes blobs into the shared object store.
- Signals: SIGTERM/SIGKILL to agy's process group (`[acp.ts:killGroup]`) and to the group of any child that passes its timeout (agy, git, `rm`; `[process.ts:runProcess]`); signal 0 liveness probes (`[tasks.ts:alive]`); SIGTERM/SIGINT handlers during `run`/`follow` (`[main.ts:task]`).
- Output: summary or `--json` record on stdout, errors on stderr (`[main.ts:defaultIo]`, `[run.ts:finish]`). Reads `../.claude-plugin/plugin.json` for the ACP client version.
- Network: none directly; agy itself talks to Google under the user's account, and agy's allowed `fetch` requests are not restricted.

## Verification

- Run: `pnpm --filter antigravity test`
- One file, from `plugins/antigravity`: `node --test tests/policy.test.ts`
