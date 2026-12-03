# subagent-effort hooks

## Overview

The Claude Code hooks module of the `subagent-effort` plugin. `hooks.json` loads one
module, `./register.tsx`, which intercepts every native `Agent` tool call, asks Jev
(an external rating API) to rate the task brief (not for a fork, a blank prompt or a call
that comes back to its cached pick, nor while Jev is off, its breaker is open or its gate
is full), and refuses a call whose `effort` differs from Jev's pick after the agent type's cap, at most
`ASK_AGAIN` times for one rating of the task, telling the model to call again with that effort. It never
rewrites the call. It also keeps a local JSONL ledger of decisions and outcomes and
registers two slash commands: one for stats and one for evaluation. Every file other
than `register.tsx` is a pure module; the ones that need host access take it injected
(`EffortIo`, `KeyIo`, `JevIo`, `FileIo`).

## Interface

### Entry point and host wiring (`register.tsx`)

- `[hooks.json:modules]` declares `["./register.tsx"]`.
- `[register.tsx:register]` is the `Register` entry point. It reads `options.caps` (through `capsOf`) and `options.apiKey`, and registers these handlers:
  - `on('session.start')`: registers the commands `STATS_COMMAND` and `EVAL_COMMAND` through `$.command.register`, and writes a debug log listing any ignored caps entries.
  - `on('tool.call', { tool: 'Agent' })`: the routing handler. See Invariants.
  - `on('turn.complete', {})`: records the outcome line of a background subagent run that it tracked earlier.
  - `on('command.run', { command: EVAL_COMMAND })`: returns `{ text }` from `evaluate(...)`, or a fixed text when it throws.
  - `on('command.run', { command: STATS_COMMAND })`: returns the Jev access status line followed by `formatSummary(summarize(parseLedger(readAll(...))))`, or by `no home directory, so no routing records.` when `HOME` is unset, or by `the routing records could not be read.` when reading or summarizing the records throws; when reading `HOME` throws, the answer is `the routing records could not be read.` alone. The access line itself reads `Jev access in this session: could not be checked.` when resolving the access throws [register.tsx:accessLine].
- `[register.tsx:STATS_COMMAND]` is `'subagent-effort-stats'` and `[register.tsx:EVAL_COMMAND]` is `'subagent-effort-eval'` (arguments `[1-5] [dev|holdout]`). Each has a description constant, `[register.tsx:STATS_DESCRIPTION]` and `[register.tsx:EVAL_DESCRIPTION]`.
- `[register.tsx:DEFAULT_TYPE]` is `'general-purpose'`, used when `subagent_type` is empty.
- `[register.tsx:ASK_AGAIN]` is `2`, the most refusals that follow one rating of a task.
- `[register.tsx:askText(effort, cappedFor?)]` builds the refusal text, which names the effort to come again with (Jev's pick after the cap, and the agent type when the cap lowered it) and asks the model to call `Agent` again with the same input.

### Effort selection (`effort.ts`, `caps.ts`)

- `[effort.ts:assessEffort(io, { task, keys, home, root })]` returns a `Choice`. It resolves the key, then asks Jev `QUESTION` about the head of the redacted task (`TASK_CHARS` = 800, `[effort.ts:clipped]`). When the redacted task is longer, it also asks, in parallel, about up to `FULL_CHARS` (4000) characters. The level is `min(max(head, full), head + MAX_RAISE)`. A failure of the head's call, or Jev being off, gives `effort: null` with a `jevReason`; a failure of the full call is dropped and the head's level decides.
- `[effort.ts:distribution]` and `[effort.ts:levelOf]` validate Jev's `reasoning.probabilities` and pick the level with the lowest expected penalty under `POLICY` (`{ under: 1, over: 1.5 }`). Ties go to the lower level.
- `[effort.ts:clipped(text, key, ctx, chars?)]` replaces the key with `REDACTED`, runs `redact`, and cuts the result to `chars`.
- Constants:
  - `[effort.ts:CALIBRATION]` is `4`.
  - `[effort.ts:JEV_MODEL]` is `'jev-1.13.0'`.
  - `[effort.ts:EFFORTS]` is `['low','medium','high','xhigh']`.
  - `[effort.ts:MAX_RAISE]` is `1`.
  - `[effort.ts:JEV_INPUT_USD_PER_MTOK]` is `0.042`, used by `jevCostOf(usage)` as an estimate.
- Types: `Effort`, `Choice`, `JevReason`, `EffortIo`.
- `[caps.ts:Caps]` is the type of the parsed caps.
- `[caps.ts:capsOf(option)]` parses `type=effort` pairs separated by commas. An empty option uses `DEFAULT_CAPS` (`Explore=medium,web-fetch=medium,claude-code-guide=low,statusline-setup=low`), and `none` gives no caps. It returns `{ caps, invalid }`.
- `[caps.ts:capped(effort, agentType, caps)]` lowers an effort to the agent type's cap, if one is set.

### Key resolution (`key.ts`)

- `[key.ts:resolveAccess(io, sources)]` returns either `{ key, source }` or `{ off }`. It uses `pickSource`, then `checkKey`, then `repoDeclares`.
- `[key.ts:ENV_NAMES]` is `['SPIDER_PLUGIN_OPTION_SUBAGENT_EFFORT_API_KEY', 'JEV_API_KEY']`. `[key.ts:pickEnv]` returns the first one that is set and not blank.
- `[key.ts:OFFS]` is `['no-key','bad-key','unreadable-settings','repo-declared-key']`. Related symbols: `isOff` and `OFF_TEXT`, a user-facing message for each reason.
- Also exported: `checkKey`, `pickSource`, `declaresOption`, `repoDeclares`, `PLUGIN`, `OPTION`, and the types `KeyIo`, `KeySource`, `KeySources`, `Off`, `Access`.

### Jev client (`jev.ts`)

- `[jev.ts:createJev(io, key, { model, breaker?, gate?, deadlineMs?, holdMs?, answerIds? })]` returns an `AskFn`. Each call that passes the key check, the gate and the breaker (else `config`, `busy` or `breaker`, with no request) sends `POST` to `JEV_URL` (`https://api.typesafe.ai/v1/systemone`) with the headers `Authorization: Bearer <key>` and `Content-Type: application/json`, and the body `{ model, state, questions }`. Whatever the attempts throw is rethrown as a `JevFailure` (`[jev.ts:classifyFailure]`); a throw of the injected `now` or `timer` when the call starts, before that `try`, is not converted.
- `[jev.ts:createBreaker(now, opts?)]` opens after `BREAKER_FAILURES` (3) failures that count with no success between them (a success resets the count), stays open until `BREAKER_PAUSE_MS` (5 min) after the last failure counted, then lets one probe through. `[jev.ts:createGate(max = MAX_CONCURRENT)]` caps calls in flight at 4.
- `[jev.ts:parseBody]` keeps only `answers` and the token counts in `usage`. `[jev.ts:classifyFailure]` maps an error to a `JevFailure` and to whether it counts against the breaker.
- `[jev.ts:JevFailure]` is the error type. `[jev.ts:JevFailureReason]` is `'http' | 'timeout' | 'network' | 'malformed' | 'breaker' | 'busy' | 'config'`.
- Constants: `JEV_DEADLINE_MS` (3000), `SLOT_HOLD_MS` (60000), `RETRY_MIN_LEFT_MS` (1000).
- Types: `JevIo`, `JevInit`, `JevResponse`, `Breaker`, `Gate`, `Answers`, `JevUsage`, `JevReply`, `AskFn`, `JevOptions`.

### Ledger and stats (`ledger.ts`)

- `[ledger.ts:LEDGER_FILE]` is `'.claude/subagent-effort/routes.jsonl'` under `HOME`. `[ledger.ts:ledgerPath(home)]` builds the full path, and `[ledger.ts:rotatedPath]` gives the `.1.jsonl` name of the previous generation.
- `[ledger.ts:decisionLine]` builds a `DecisionLine` (`kind: 'decision'`, with `calibration`, `source` from `SOURCES` = `['jev','off']`, `received`, `effort`, `cap`, levels, Jev time, tokens and cost, and `sentBack`). `[ledger.ts:afterAgentCall]` and `[ledger.ts:afterTurn]` build an `OutcomeLine` (`kind: 'outcome'`, foreground or background `mode`, `status` from `STATUSES`, `errorClass` from `ERROR_CLASSES` via `errorClassOf`). `afterAgentCall` builds one only for a completed foreground run or a returned error other than a permission denial; a background launch that names its `agentId` gives `{ launched: agentId }`, and anything else gives `null`.
- `[ledger.ts:appendLine]` appends one line, one write at a time. `[ledger.ts:readAll]` returns the rotated generation followed by the current file. `[ledger.ts:parseLedger]` reads lines back.
- `[ledger.ts:summarize]` and `[ledger.ts:formatSummary]` produce the stats text. They group runs by `familyOf(model)/effort` and by agent type, and leave out groups with fewer than `MIN_RUNS` (3) runs.
- Also exported: `runsInBackground`, `createPending(limit = 200)`, `usd`, `ROTATE_AT` (2,000,000 characters), and the types `Line`, `DecisionInput`, `Source`, `Status`, `ErrorClass`, `Context`, `TurnEnd`, `FileIo`, `Summary`, `Group`, `JevSpend`.

### Redaction (`redact.ts`)

- `[redact.ts:redact(text, { home, root })]` runs `redactSecrets` and then applies its path rules. A POSIX path here is a `/` not followed by a second `/`, with what follows it up to the next whitespace, quote, backtick, `<` or `>` (right after a quote or backtick, or after a flag glued right after one, up to the next quote of that kind that no backslash comes right before, or the line's end, spaces included). The rules apply to it where it starts the text or follows whitespace, a quote, a backtick, `(`, `[`, `{`, `<`, `=`, `,`, `:`, or a flag glued to it in one of those positions; a `file://` that starts a word in front of a `/` is dropped first, so `see file:///usr/lib/x` becomes `see <path>`. After another character (as in `2>/dev/null`, or the `/b/c.ts` of the relative `a/b/c.ts`), and where it starts with `//`, the path rules leave it alone, except that what is left of the root or the home becomes `~/<path>` when no name character continues it. A literal `~/a/b` (a `~/`, a name and a further `/`) that starts the text or follows one of those characters becomes `~/<path>`. Where the rules apply, trailing `.,;:!?)]}` characters and then up to two `:<digits>` groups before them are cut off the path first and stay in place after the result (`[redact.ts:pathEnd]`, so `/usr/lib/x:10:5).` becomes `<path>:10:5).`), and the root itself becomes `.` and a path under it becomes relative to it, the home becomes `~` and a path under it `~/<path>`, any other POSIX path of two or more segments becomes `<path>`, and a single-segment one (`/tmp`) stays unless it is glued to a flag (`-I/tmp` becomes `-I<path>`, `[redact.ts:mapAbsolute]`). A Windows drive path (even the single-segment `C:\tmp`) or a UNC path (`\\host\share\f`) becomes `<path>`. The home username becomes `<user>` only when it has 3 or more characters and is not in `GENERIC_USERNAMES`.
- `[redact.ts:redactSecrets(text)]` replaces private keys, known token shapes, URL userinfo, auth headers, Bearer and Basic credentials, presigned URL parameters, secret-named assignments and CLI flags with `[redacted]`, and emails with `<email>`.
- `[redact.ts:head(text, n)]` returns the first `n` characters, adds `…` only when it cut the text, and never splits a surrogate pair.
- Placeholders: `REDACTED`, `PATH_PLACEHOLDER`, `EMAIL_PLACEHOLDER`, `USER_PLACEHOLDER`. Type: `RedactContext`.

### Evaluation (`evaluate.ts`, `eval-briefs.ts`)

- `[eval-briefs.ts:EVAL_BRIEFS]` holds 20 fixed briefs: 12 in the `dev` split and 8 in `holdout`. Each brief has an `expected` level from 0 to 3. Types: `EvalBrief`, `EvalSplit`.
- `[evaluate.ts:evalArgs(args)]` reads `[rounds 1-MAX_ROUNDS] [dev|holdout]` (`MAX_ROUNDS` = 5, `DEFAULT_ROUNDS` = 3).
- `[evaluate.ts:rated]` gives each brief a `Rated` result with a `Verdict` (`hit|over|under|failed|partial`). `[evaluate.ts:formatEval]` renders the table, the verdict counts and the cost estimate.

## Invariants

- `[register.tsx:on('tool.call')]` never modifies the `Agent` input. The handler either returns `{ deny: askText(...) }` or calls `next(e)` with the original event.
- `[register.tsx:on('tool.call')]` passes these calls through without a rating: fork calls (`agentType === 'fork'`) and calls whose `prompt` is not a non-blank string.
- `[register.tsx:on('tool.call')]` refuses a call only when Jev's pick, after the agent type's cap (`capped`), differs from `call.effort`. A refused call waits in `asked` under `askedKey` (type + description + prompt). The next call with that key takes the entry: its cached choice is reused, so Jev is not asked again, and after `ASK_AGAIN` refusals the call goes as it came. A call that finds no entry (`asked` keeps 100 and drops the oldest, and each entry is taken once) is rated as a new call.
- `[register.tsx:on('tool.call').catch]`, `[effort.ts:assessEffort]`: if Jev is off, the head's Jev call fails, or routing fails, the call goes as it came (`effort: null`, `next(e)`).
- `[register.tsx:pool]`: one breaker and one gate are shared by every routed call in a load. `[register.tsx:evaluate]` uses its own breaker and gate, records nothing, and applies no caps.
- `[caps.ts:capped]`: a cap only lowers Jev's pick and never raises it. `[register.tsx:on('tool.call')]`: it applies only to an effort Jev picked.
- `[effort.ts:EFFORTS]`: `max` is never picked. `[effort.ts:CALIBRATION]` must be bumped when `QUESTION`, `EFFORTS`, `POLICY` or the way the head and full ratings combine changes. `[ledger.ts:summarize]`: the stats compare head and full ratings, and sent-back counts, only for the current calibration.
- `[effort.ts:clipped]`: only redacted text leaves the machine, and the key is removed before redaction and truncation.
- `[key.ts:pickSource]`, `[key.ts:pickEnv]`: the `apiKey` option takes precedence over `SPIDER_PLUGIN_OPTION_SUBAGENT_EFFORT_API_KEY`, which takes precedence over `JEV_API_KEY`. A non-blank but invalid option does not fall back to the environment.
- `[key.ts:resolveAccess]`: a key that the `project` or `local` settings declare for the source in use is refused (`repo-declared-key`). The settings are read only for a key that passes `checkKey` (a missing or invalid key gives `no-key` or `bad-key` first); if they cannot be read then, the result is `unreadable-settings`.
- `[key.ts:checkKey]`: a key must match `KEY_SHAPE` (1-512 printable ASCII characters, no spaces).
- `[key.ts:OFF_TEXT]`: messages never include a key value.
- `[jev.ts:createJev]`, `[jev.ts:attempts]`: the key is sent only in the `Authorization` header. One 3 s deadline covers all attempts. There is at most one retry, only for a network error or for status 429/500/502/503/504/529, and only if at least 1 s is left. The retry pause is capped at 1 s.
- `[jev.ts:classifyFailure]`: `malformed` and HTTP 400/422 do not count against the breaker.
- `[jev.ts:once]`, `[jev.ts:parseBody]`: fetch error messages and response metadata are dropped.
- `[ledger.ts:decisionLine]`: a ledger line never holds the task, a prompt, an answer, a path or a key. Every field is projected one by one: `tool_use_id`, `agentType`, `jevReason` (and `resolvedModel` on an outcome line, `[ledger.ts:outcome]`) must match `/^[A-Za-z0-9._:-]+$/` within a length cap (80, or 40 for `jevReason`), efforts must be known efforts, and `ts` is kept as the caller passes it.
- `[ledger.ts:errorClassOf]`: host error text is stored only as its class.
- `[ledger.ts:appendLine]`: a ledger whose read throws is never overwritten: the append rejects. Before an append would make the file longer than `ROTATE_AT`, the current file moves to `routes.1.jsonl`. Only one previous generation is kept.
- `[ledger.ts:afterAgentCall]`: a denied call or a permission denial produces no outcome line.
- `[redact.ts]` is pure, has no `throw` of its own (a run of several MiB that matches one token shape, about 5.4 MiB of `sk-aaa…` on Node 24, overflows the regular expression engine's stack with a `RangeError`), and uses only regular expressions that run in linear time on hostile input (some quantifiers are open-ended, such as `{16,}`). When in doubt it redacts more.

## Side Effects

- Network: `$.http.fetch` POSTs to Jev at `https://api.typesafe.ai/v1/systemone` (`[register.tsx:io]`, `[jev.ts:createJev]`). A rated `Agent` call sends up to 4 requests (the head call and, for a longer task, the full call, each retried at most once); a call that comes back and finds its entry in `asked` reuses the cached choice and sends none, and `/subagent-effort-eval` sends up to 4 requests (none while Jev is off or its own breaker is open) for every brief of the named split (all of `EVAL_BRIEFS` when none is named) in every round (`[register.tsx:evaluate]`). A fetch cannot be aborted, so after a timeout it keeps holding a gate slot for up to `SLOT_HOLD_MS`.
- Filesystem: `$.fs.exists`, `$.fs.read` and `$.fs.write` on `~/.claude/subagent-effort/routes.jsonl` and `routes.1.jsonl` (`[register.tsx:files]`, `[ledger.ts:appendLine]`, `[ledger.ts:readAll]`). Each append rewrites the whole file. Nothing is written when `HOME` is unset.
- Host reads:
  - `$.env.get` for `HOME`, `SPIDER_PLUGIN_OPTION_SUBAGENT_EFFORT_API_KEY` and `JEV_API_KEY`.
  - `$.settings.read({ source: 'project' | 'local' })`.
  - `$.session.root()` and `$.session.surfaces()`.
  - `$.clock.now()` and `$.clock.after(ms, fn)`.
- Host UI and commands:
  - `$.command.register` for the two commands.
  - `$.ui.log(..., { to: 'debug' })` for routing decisions, failures and ignored caps.
  - `$.ui.toast(...)` once per off reason per load (`[register.tsx:warnOff]`).
- In-memory state:
  - At module level: `pool` (the Jev breaker and gate, `[register.tsx:pool]`) and the `tail` promise that serializes appends (`[ledger.ts:tail]`).
  - Per registration: `asked` (a map bounded at 100 entries that drops the oldest put, `[register.tsx:createAsked]`), `background` (`createPending(200)`) and `warned`.
  - All of it is lost when the plugin reloads.
- The module subscribes to `tool.call` (`[register.tsx:register]`), which the repository `AGENTS.md` (Code rules) says turns Code Mode off.

## Verification

- Run: `pnpm --filter subagent-effort test` (`claude plugin test .`)
- Also: `pnpm --filter subagent-effort validate` and `pnpm --filter subagent-effort typecheck`. `typecheck` needs the git-ignored `.claude-plugin/types/` folder, which an interactive `claude --plugin-dir plugins/subagent-effort` session writes.
- Single test: none. `claude plugin test .` takes a folder and has no file or name filter, and `node --test <file>` does not work because the tests import `claude-code/testing`, which only `claude plugin test` supplies.
