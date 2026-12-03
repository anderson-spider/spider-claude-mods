# hooks

## Overview

The file-explorer hooks module. `hooks.json` (`{ "modules": ["./register.tsx"] }`) loads `register.tsx`, the only file that touches the host (`$`). It registers the hooks, does the I/O (`$.command`, `$.fs`, `$.process.run`, `$.clock`, `$.ui`, `$.prompt`), keeps the pane state in host atoms, and renders the `Files` pane. `rows.tsx` is a client module that draws the tree rows and their shimmer on the terminal and desktop surfaces. Every other file is a pure helper: the caller passes in the data and the time, and the helper returns values or `Effect` descriptors for `register.tsx` to carry out. The state shapes come from [`../types/EGM.md`](../types/EGM.md).

## Interface

### Module entry (`register.tsx`)

- `register: Register`, the module export: `(on, options)` builds `held` state from `configOf(options)` [register.tsx:register]
- Hooks registered with `on(...)` [register.tsx:register]:
  - `session.start`: registers the command, clears `editing`, keeps or resets the view, starts the refresh timer when `refreshSeconds > 0` and the age timer when `mtime` is on, auto-opens the pane when `autoOpen` is on
  - `session.end`: cancels the timers, unless its reason is `clear` or `resume`
  - `command.run` `{ command: 'file-explorer' }`: handles the args `close`, `refresh` (in every mode: drops the search index and the cached repository, lists the shown folders again, schedules a git status, searches again in `search` mode, sets the footer note `Refreshed.` and answers `File explorer refreshed.`), `hidden` (flips `showHidden` in every mode, searches again in `search` mode, and answers `Hidden files shown.` or `Hidden files hidden.`), `unpin`, `<folder>` (pins it as the root when it stats as a directory, else only answers `Not a folder: <arg>`), or none; a directory `<folder>` and none open and focus the pane
  - `classic.SessionStart`: when `repoOf` finds a git dir for the cwd, adds `${gitDir}/index` and `${gitDir}/HEAD` to `watchPaths`
  - `classic.FileChanged`: schedules a git refresh when the changed file is inside the repo's git dir
  - `classic.CwdChanged`: updates the cwd and re-roots an unpinned view
  - `tool.call`: before the call, lists the file a `Write`, `Edit`, `MultiEdit` or `NotebookEdit` call names, when it is inside the root, in `editing` so its row shimmers (only with `animations` on [view.ts:rowSegments]); after it, records the activity inside the root of a call that was neither denied nor failed, for the tools listed under Invariants [activity.ts:writing, register.tsx:touched]
  - `prompt.mention`: reveals a mentioned `@path` in the tree when it lies below the root and no part of its path below the root is a hidden name while hidden files are off [register.tsx:reveal, explorer.ts:revealed], unless the mention was denied, came from a subagent, or the view is in `preview` mode
  - `ui.message`, `ui.scroll`, `ui.render`, all `{ component: 'Pane', requestId: 'file-explorer' }`: pane input, scrolling and drawing
- Command `file-explorer`, argument hint `[folder|unpin|close|refresh|hidden]` [register.tsx:register]
- Pane id `file-explorer` (`PANE`), title `Files` (`TITLE`) [register.tsx:PANE,TITLE]
- Atoms for plugin `file-explorer`: `view`, `dirs`, `git`, `activity`, `tick`, `editing` [register.tsx:viewAtom,dirsAtom,gitAtom,activityAtom,tickAtom,editingAtom]
- Pane controls: header actions `up` (pins the root's parent as the root), `reveal` (label "last file"), `collapse`, `hidden` (label "dotfiles"); footer hotkeys `j k h l o s a r` (`s`, label `find`, is pressed as `/`); preview hotkeys `q` (back) and `e` (editor); search `Input` key `query` [register.tsx:HEADER,KEYS,headerAction,register(ui.render)]
- `rows.tsx`: default export `Rows: ClientModule<RowsProps, { live }>`, `RowsProps = { lines: Segment[][] }`, mounted as `<Client module="./rows.tsx">` [rows.tsx:Rows, register.tsx:register(ui.render)]

### Pure helpers

- `config.ts`: choice tuples `SORTS`, `ENTER_ACTIONS`, `ICON_SETS`, `THEMES`, `GIT_MODES`, `SEARCH_MODES`; `Config`; `DEFAULT_IGNORE`; `DEFAULTS`; `configOf` validates the raw options [config.ts:configOf]
- `paths.ts`: `normalize`, `isAbsolute`, `join`, `resolve`, `parent`, `base`, `isInside`, `relative`, `ancestors`, `mention` (`@path`, or `@"..."` with any `"` stripped when the path has whitespace or `"`) [paths.ts:mention]
- `tree.ts`: `Entry`, `Listing`, `Row`, `MAX_ENTRIES`, `MAX_ROWS`, `MAX_DEPTH`, `isHiddenName`, `sortEntries`, `listingOf`, `FlattenOptions`, `flatten`, `scrollTop` [tree.ts:flatten]
- `explorer.ts`: `EMPTY_VIEW`, `viewAt`, `treeRows`, `hitRows`, `markedDirs`, `rowStates`, `Effect` (load/activate/preview/editor/mention/copy/reveal/search/refresh/back), `Step`, `cursorIndex`, `navigate` (key to next view plus effect), `collapse`, `collapseAll`, `revealed`, `settled` [explorer.ts:navigate,Effect]
- `activity.ts`: `ActivityKind`, `Activity`, `FLASH_MS`, `MARK_MS`, `MAX_ACTIVITY`, `MAX_SEARCH_MARKS`, `ShellEffects`, `commandsOf`, `shellEffects`, `touchedBy`, `writing`, `recorded`, `marksAt`, `nextFlashEnd` [activity.ts:touchedBy]
- `git.ts`: `GitCode`, `Branch`, `GitStatus`, `parseBranch`, `codeOf`, `parseStatus`, `parseNumstat`, `rollUp`, `totals` [git.ts:parseStatus]
- `search.ts`: `MAX_INDEX`, `MAX_HITS`, `score`, `SearchOptions`, `rank`, `withDirectories` [search.ts:rank]
- `open.ts`: `Platform`, `openArgv` (argv for the editor template or the platform opener), `platformOf` [open.ts:openArgv]
- `icons.ts`: `iconOf` (unicode or nerd glyph per row) [icons.ts:iconOf]
- `view.ts`: `Tone`, `Segment`, `colorOf`, `shimmerOf`, `ACTIVITY_LABEL`, `width`, `cut`, `RowState`, `RowContext`, `rowSegments`, `branchSegments`, `age`, `ago` [view.ts:rowSegments]

## Invariants

- Observing hooks (`classic.*`, `tool.call`, `prompt.mention`, `ui.scroll`) return the result of `next(e)` unchanged, except `classic.SessionStart`, which adds to its `watchPaths` when it finds a git dir, and end in `.catch((_$, e, next) => next(e))`. `observe()` turns background failures into a single debug log line [register.tsx:register,observe]
- `tool.call` returns a denied (`result.deny !== undefined`) or failed (`result.isError`) call without recording it. Only `Write`, `Edit`, `MultiEdit`, `NotebookEdit`, `Bash`, `Read`, `Grep` and `Glob` are recorded. Folders and git are refreshed only for `CHANGING` tools that are not read-only [register.tsx:CHANGING,register(tool.call),touched]
- The module registers a `tool.call` hook, which the repo `AGENTS.md` (code rules) says turns Code Mode off [register.tsx:register(tool.call)]
- The `editing` entry is removed in a `finally` after `next(e)`, and `editing` is reset to `[]` on `session.start` [register.tsx:register(tool.call,session.start)]
- `prompt.mention` reveals the path only when the mention was not denied, did not come from a subagent (`e.agentId === undefined`), and the view is not in `preview` mode [register.tsx:register(prompt.mention)]
- A commit is detected from the `commit` verb that `shellEffects` reads after skipping the leading `-` words (and the value after `-C` or `-c`), never from a text pattern. The commit's files come from `git show` and are capped at 50. An `init` or `clone` verb drops the cached repo [register.tsx:touched,markCommitted, activity.ts:shellEffects]
- Every git call is prefixed with `git --no-optional-locks -c core.fsmonitor=false`, and `diff`/`show` add `--no-ext-diff --no-textconv` [register.tsx:GIT,refreshGit,markCommitted]
- Git status is asked for 300 ms after the last trigger (`GIT_DEBOUNCE_MS`), and only one run goes at a time: a request that arrives during a run makes it run once more when it ends (`gitBusy`/`gitAgain`). `git: 'off'` or a folder outside a repo sets `git` to `null`. Numstat runs only when `git: 'full'` [register.tsx:scheduleGit,refreshGit]
- Processes run by argv only, with timeouts: rev-parse 5 s, status/diff/ls-files 15 s, show 10 s, editor 10 s, `uname` 3 s [register.tsx:repoOf,refreshGit,buildIndex,markCommitted,openExternally]
- `openArgv` refuses an editor template that is not exactly one simple command, or whose program is a shell, multiplexer, remote or wrapper (`LAUNCHERS`). With no editor set, it refuses files the default app would run (`RUNNABLE`) [open.ts:openArgv,LAUNCHERS,RUNNABLE]
- `mentionInPrompt` never reads the file, and does not fill when the draft already names the path [register.tsx:mentionInPrompt]
- Preview refuses non-files, files over 512 KiB (`PREVIEW_BYTES`) and text containing `\u0000`, and keeps the first 2000 lines (`PREVIEW_LINES`) [register.tsx:showPreview]
- Caps: `MAX_ENTRIES` 2000 per listing (the rest counted in `omitted`), `MAX_ROWS` 20,000, `MAX_DEPTH` 32 [tree.ts]; `MAX_INDEX` 50,000, `MAX_HITS` 200 [search.ts]; `MAX_ACTIVITY` 200, `MAX_SEARCH_MARKS` 50 [activity.ts]; `LINK_STATS` 100 link stats per listing [register.tsx:listDir]
- Only the root and expanded folders are listed into the `dirs` cache (the search walk lists others without caching them). `refreshDirs` drops the listings of folders no longer shown and re-reads only folders whose mtime changed, unless forced [register.tsx:ensureLoaded,listDir,refreshDirs,buildIndex]
- The search index is `git ls-files -co --exclude-standard` in a repo, its paths dropped when a part is an `ignore` name and cut to `MAX_INDEX`; outside a repo, or when `ls-files` fails, a breadth-first walk at most 8 levels deep (`WALK_DEPTH`) that skips links and `ignore` names. A generation counter keeps a build started before `dropIndex` out of `held.index` (the searches awaiting it still get its result), and requests for one root made while a build runs share its job, until `dropIndex` forgets it [register.tsx:buildIndex,ensureIndex,dropIndex]
- Timers stop at `session.end` unless its reason is `clear` or `resume`, since no `session.start` follows those. The refresh timer runs only when `refreshSeconds > 0`, the age redraw (60 s) only when `mtime` is on, and both act only while the pane is open [register.tsx:register(session.start,session.end)]
- `configOf` falls back to `DEFAULTS` for a wrong type, an unknown choice or a non-finite `refreshSeconds`. `ignore` drops empty names and names containing `/`. A finite `refreshSeconds` of 0 or less means off, and any other finite value is rounded and clamped to [2, 600] [config.ts:configOf]
- Nerd Font icons draw only on the `terminal` surface. The `Rows` client and the search `Input` render only on `terminal` or `desktop` [register.tsx:register(ui.render)]
- Rows from `rowSegments` are exactly `columns` wide, counting each code point as one cell (`width`). Right-hand columns are dropped until the left part (mark, indent, icon and name) keeps at least 8 cells [view.ts:rowSegments,fit,width]
- Git codes roll up to folders by strength `U > D > M > R > A > ?` [git.ts:STRENGTH,rollUp]
- `activity.ts`, `config.ts`, `explorer.ts`, `git.ts`, `icons.ts`, `open.ts`, `paths.ts`, `search.ts`, `tree.ts` and `view.ts` do no I/O and never touch `$`. The caller passes in time and process output [explorer.ts, tree.ts, view.ts, git.ts, search.ts]

## Side Effects

- Command: `$.command.register` of `file-explorer` on every `session.start` [register.tsx:register(session.start)]
- File system reads: `$.fs.list` and `$.fs.stat` for listings, link targets and mtime checks; `$.fs.stat` of a preview's target and of a `<folder>` argument; `$.fs.list` for the search index walk; `$.fs.read` for preview [register.tsx:listDir,refreshDirs,buildIndex,showPreview,register(command.run)]
- Processes (`$.process.run`): `git rev-parse --show-cdup --absolute-git-dir`; `git status --porcelain=v1 -b -z --untracked-files=normal`; `git diff --no-ext-diff --no-textconv --numstat -z HEAD`; `git show --no-ext-diff --no-textconv --name-only --pretty=format: -z HEAD`; `git ls-files -co --exclude-standard -z`; `uname -s` at the first request to open a file in the editor or opener after each load of the module, unless the pane's root starts with a drive letter; and the editor or platform opener argv, run with `cwd` set to the file's folder [register.tsx:repoOf,refreshGit,markCommitted,buildIndex,openExternally]
- Timers: `$.clock.after` for the git debounce and the flash end; `$.clock.every` for the `refreshSeconds` check and the 60 s age redraw [register.tsx:scheduleGit,scheduleFlash,register(session.start)]
- Host state: writes to the `view`, `dirs`, `git`, `activity`, `tick` and `editing` atoms; module-held state in `held` [register.tsx:Held]
- UI: `$.ui.open`/`$.ui.close` of the pane, `$.ui.panes()` in the refresh and age timers to check the pane is open, `$.ui.focus` on the search input, `$.ui.copy` of a relative path, `$.ui.resolve(e)` for the surface's components in `ui.render`, `$.ui.log` to debug [register.tsx:register,apply,observe]
- Prompt: `$.prompt.read`, then, unless the draft already names the path, `$.prompt.fill({ text: '@path ', mode: 'insert' })` [register.tsx:mentionInPrompt]
- Host hook output: adds the git `index` and `HEAD` paths to `watchPaths` when a git dir is found for the cwd [register.tsx:register(classic.SessionStart)]
- `rows.tsx` posts `{ key, ctrl?, shift?, meta? }` and `{ click: y }` back to the module, and redraws every 90 ms while a row shimmers [rows.tsx:Rows,FRAME_MS]

## Verification

- Run: `pnpm --filter file-explorer test` (or `claude plugin test .` from `plugins/file-explorer`; it takes the folder, with no file or name filter, and `node --test <file>` fails because the tests import `claude-code/testing`); also `pnpm --filter file-explorer validate` and `pnpm --filter file-explorer typecheck`
