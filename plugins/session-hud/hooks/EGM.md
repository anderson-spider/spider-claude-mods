# session-hud/hooks

## Overview
The Claude Code hooks module of the session-hud plugin. `hooks.json` loads only `./register.tsx`, which subscribes to host events and makes every `$` call. The other files are pure helpers:
- `card.ts`: state transitions
- `layout.ts` and `view.ts`: drawing
- `usage.ts`: rate-limit pace and cache share
- `palette.ts`: colour palette
- `steps.ts`: next steps and text cleaning
- `workspace.ts`: git workspace parsing

`steps.ts` adapts two MIT plugins. Their notice is in `LICENSE.next-steps.txt`.

## Interface
- `hooks.json`: `{ "modules": ["./register.tsx"] }` [hooks.json:modules]
- `register: Register`, called as `(on, options)`. It reads `options.cacheTtl` through `ttlOf` (only `'5m'` or `'1h'`) and enables next steps only when `options.nextSteps === true` [register.tsx:register, register.tsx:ttlOf]
- State atoms of plugin `session-hud`: `card` (default `EMPTY`), `now` (0), `palette` (`'theme'`), `steps` (`HIDDEN`), and the state value `tools`, read and written through `$.state.get` and `$.state.set` (`NO_TOOLS`, `{ edits: 0, errors: 0, countedIds: [] }`, while unwritten) [register.tsx:card, register.tsx:nowAtom, register.tsx:paletteAtom, register.tsx:stepsAtom, register.tsx:TOOLS, register.tsx:NO_TOOLS]
- Event handlers [register.tsx:register]:
  - `session.start`: starts the 30 s ticker if none runs [register.tsx:ensureTicker], then starts `prime`, `locate` and a tool count [register.tsx:countTools]
  - `session.end`: cancels the timers
  - `session.measure`: starts the 30 s ticker if none runs, applies `measured` and writes `now`
  - `turn.start`: hides the steps, applies `began` and `timed`, and starts the 1 s clock if none runs [register.tsx:startFast]
  - `turn.step` (generator): counts tool uses, applies `stepped`, and applies `cacheUsed` when the cache was touched
  - Two `turn.complete` handlers: one stops the 1 s clock, applies `completed`, counts tools and re-locates; the other calls `suggest` only when next steps are enabled and `earnsSteps` passes
  - `classic.PostModelSwitch`: applies `switched` with `cache_ttl`, `from_model` and `to_model`; a model change drops `cacheUsedAt` [card.ts:switched]
  - `classic.PostCompact`: applies `compactedNow`
  - `classic.CwdChanged`: runs `locate`
  - `config.set` with `{ key: 'theme' }`: sets the palette from `result.value`, unless the change was denied (`result.deny`)
  - `config.set` without a filter: re-reads the compaction window, unless the change was denied
  - `ui.render` with `{ component: 'AbovePrompt' }`: draws the card
- Host calls [register.tsx]:
  - Session: `$.session.usage`, `$.session.model`, `$.session.messages` and `$.session.cwd`
  - State: `$.state.get` and `$.state.set` for the `tools` value (the atoms go through `read` and `update`)
  - Configuration and commands: `$.config.list` and `$.command.list`
  - Clock and processes: `$.clock.every`, `$.clock.now` and `$.process.run`
  - Model and prompt: `$.model.fork`, `$.prompt.suggest` and `$.prompt.fill`
  - UI: `$.ui.copy`, `$.ui.toast`, `$.ui.log` and `$.ui.resolve`
- Helper exports:
  - `card.ts`: `EMPTY`, `HISTORY = 2`, `measured`, `stepped`, `switched`, `compactedNow`, `windowed`, `began`, `timed`, `completed`, `touchedCache`, `cacheUsed`, `unseen`, `counted` and `located`; types `Measured` and `ToolUse` [card.ts]
  - `layout.ts`: `CONTEXT_ALERT = 85`, `BAR_WIDTH`, `BAR_CELLS`, `barSvg`, `sentOf`, `barCells`, `lastTurnCells`, `cacheLine` and `layoutView`; types `Drawing`, `Piece`, `Group`, `CardLines`, `Draw` and `LayoutSnapshot` [layout.ts]
  - `view.ts`: `seg`, `modelName`, `tokens`, `finite`, `contextOf`, `cacheCells`, `headCells`, `workspaceCells`, `LABELS`, `shownLimits` and `turnCells`; types `Style`, `Segment` and `Row` [view.ts]
  - `usage.ts`: `WINDOW_MS`, `paceOf`, `cacheShare` and `span`; type `Pace` [usage.ts]
  - `palette.ts`: `paletteOf` and `paint`; types `Palette` and `Paint` [palette.ts]
  - `steps.ts`: `MAX_STEPS = 4`, `MIN_ANSWER_CHARS = 80`, `HIDDEN`, `clean`, `skillList`, `forkPrompt`, `parseSteps`, `earnsSteps`, `offered` and `isCommand` [steps.ts]
  - `workspace.ts`: `REV_PARSE`, `BRANCH`, `workspaceOf` and `sameWorkspace` [workspace.ts]
- State types come from [../types/EGM.md](../types/EGM.md).

## Invariants
- Code Mode stays available: the module registers no tool-call event (`tool.call`, `tool.run`, `agent.spawn`, and the like). Tool counts come from `$.session.messages()` [register.tsx:countTools]
- Subagent and teammate turns and compactions change nothing: turn handlers require `e.agentId === undefined`, and `PostCompact` requires `e.agent_id === undefined` [register.tsx:register]
- Observation never changes host answers. Every handler except `ui.render` returns the result of `next(e)` unchanged. Detached work runs in `observe`, which logs "session-hud: observation failed" to debug on error [register.tsx:observe]
- Rendering never hides other plugins. It reads the `card`, `now`, `palette` and `steps` atoms, the event's props (`hasSurvey`, `isWorking`, `bodyColumns`) and surface and the `cacheTtl` option, asks `$.ui.resolve(e)` for the components, and calls no `$.session` method. It always draws `below` (from `next(e)`) under the card. It returns `below` alone when `hasSurvey` is set, when there are no lines, or on error [register.tsx:register]
- The busy dot needs `turnStartedAt !== undefined && e.props.isWorking` [register.tsx:register, view.ts:headCells]. The steps section is never drawn while `e.props.isWorking` [register.tsx:register]
- The context percent is `tokens / window`. The window is the host's compaction window (`rawMaxTokens` from `$.session.usage({ breakdown: 'summary' })`) when it is positive, else `card.context.window`. When tokens or window are unusable, the host's `context.percent` is drawn instead. The bar turns to danger at 85% [view.ts:contextOf, register.tsx:readWindow, layout.ts:CONTEXT_ALERT]
- The cache TTL is never guessed. It comes from `classic.PostModelSwitch`, which stores only a reported `5m` or `1h`, or, only when the card holds none, from the `cacheTtl` option [register.tsx:ttlOf, card.ts:switched]
- A context, rate-limit or cache figure the host did not report is left out, never drawn as zero: these values pass `finite` checks before they are stored or drawn [card.ts:measured, view.ts:finite, view.ts:contextOf, usage.ts:cacheShare, view.ts:cacheCells]. A measurement without a finite window, or a step whose usage gives no cache share, leaves the figure stored earlier in place [card.ts:measured, card.ts:stepped]. The edit and error counts are the plugin's own tally and start at zero: the turn row, which is drawn only when the card has at least one other line, shows them even as `0 edits · 0 errors` [card.ts:EMPTY, view.ts:turnCells, layout.ts:layoutView]
- Text that comes from the host or the model reaches the card only as a figure or as one of these names:
  - Model ids: only `claude-(opus|sonnet|haiku|fable)-N...` ids or aliases are named; any other id is drawn as `?`, and with no id the head is not drawn [view.ts:modelName, view.ts:headCells]
  - Efforts: only `low`, `medium`, `high`, `xhigh` or `max` [view.ts:headCells]
  - Workspace: folder names and the branch, each passed through `clean`, never a whole path [workspace.ts:workspaceOf, view.ts:workspaceCells]
  - Rate limits: only `five_hour` (5h) and `seven_day` (7d) [view.ts:shownLimits]
  - Cache lifetime: only `5m` or `1h` [card.ts:switched, register.tsx:ttlOf]
  - Next-step labels: only after `clean` [steps.ts:parseSteps, register.tsx:register]
- Outside the card, the first offered step's prompt, which `parseSteps` also passes through `clean`, goes to the prompt box as a suggestion through `$.prompt.suggest` [steps.ts:parseSteps, register.tsx:suggest]
- `clean` drops text that holds Unicode tag characters. Otherwise it strips ANSI/OSC escapes, folds whitespace to single spaces, strips control, format, unassigned, private-use and surrogate code points, variation selectors and blank fillers, keeps at most 3 combining marks in a row, then truncates by code point with `…` [steps.ts:clean]
- Next steps:
  - Asked only for main turns with `reason === 'answer'` and at least 80 trimmed characters [register.tsx:register, steps.ts:earnsSteps]
  - Offered only while `steps` is still loading for the same `turnId` [steps.ts:offered]
  - At most 4 steps; labels are cut to 48 code points and prompts to 600 [steps.ts:parseSteps]
  - A slash step must name a command from `$.command.list()`; when that list fails, slash steps go unchecked [steps.ts:namesKnownCommand, steps.ts:parseSteps, register.tsx:suggest]
- A pressed step only fills the prompt box through `$.prompt.fill` and is never sent. Without a composer it is copied through `$.ui.copy` [register.tsx:fill]
- Each offered step is a `Button` on hotkey `1`..n that calls `fill`; hotkey `0` dismisses. A dismiss, or a step filled or copied, sets `steps` to `HIDDEN` [register.tsx:register, register.tsx:fill]
- Tool counting reads the newest 500 tool calls of the transcript the host returns (`RECENT_USES`) and counts an answered `tool_use_id` once while the id is in the `countedIds` of the `tools` value. That list holds at most 1000 ids (`COUNTED_MAX`, twice the calls read; the oldest leave first) and changes in the same `tools` write as the counts, a `$.state.set` with `ifVersion` that is tried again from a fresh read when the value changed meanwhile; the module keeps no copy and `session.end` leaves it alone, so a reload or a `session.end` does not count a call again. Each `tools` write asks the host to keep the value with the conversation (`lasts: 'transcript'`), so that a rewind puts back the counts and the ids that stood there. After each reading the card's `edits` and `errors` are set to the `tools` counts when they differ; they are a copy, never added to [register.tsx:countTools, register.tsx:TOOLS]. Edits count successful `Write`, `Edit` and `NotebookEdit` calls, and errors count `isError` [register.tsx:countTools, card.ts:unseen, card.ts:counted]
- Git output is used only on exit code 0. Git calls time out after 5000 ms [register.tsx:git]

## Side Effects
- Runs read-only `git --no-optional-locks` subprocesses (`rev-parse ...` and `branch --show-current`). They run on session start, every 30 s, on main `turn.complete` and on `classic.CwdChanged` [register.tsx:git, register.tsx:locate]
- Calls `$.model.fork` (a model request that shares the prompt cache) after a qualifying main turn, only when `nextSteps` is true [register.tsx:suggest]
- Writes the `card`, `now`, `palette` and `steps` atoms through `update` and the `tools` value through `$.state.set` with `lasts: 'transcript'`, and holds timers in memory that each `register` call creates [register.tsx:Held, register.tsx:register]
- Creates `$.clock.every` timers: the 30 s ticker (from `session.start` or `session.measure`) and the 1 s clock during main turns (from `turn.start`, or from `prime` after a reload mid-turn). The 1 s clock stops on main `turn.complete`; both are cancelled on `session.end` [register.tsx:ensureTicker, register.tsx:startFast, register.tsx:stopFast, register.tsx:prime]
- Changes the prompt and UI: `$.prompt.suggest` with the first step, `$.prompt.fill`, `$.ui.copy`, `$.ui.toast` [register.tsx:suggest, register.tsx:fill], and debug `$.ui.log` on a failed observation or render [register.tsx:observe, register.tsx:register]
- No direct disk or network access: all I/O goes through `$` [register.tsx]

## Verification
- Run: `pnpm --filter session-hud test` (and `pnpm --filter session-hud validate`, `pnpm --filter session-hud typecheck`)
