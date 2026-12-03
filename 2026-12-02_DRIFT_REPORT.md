# Drift Report: EGM contracts (2026-12-02)

> **Status: resolved.** Every finding below was fixed:
>
> - The **[code/docs]** items were fixed in #460.
> - The contract findings were fixed before the contracts landed in #461.
> - Second and third independent drift passes then found further gaps; #462 fixes them.
> - A final check of the last edits found only two incomplete citations, both completed in #462.
> - Fourteen full re-verification rounds over all 22 contracts found 31, 12, 7, 3, 2, 1, 1, 1, 9, 3, 1, 8, 7 and 3 further gaps; #463 fixes them.
> - A per-group loop then repeated the five groups that still changed in rounds 13 and 14 until each had two consecutive clean rounds; #464 fixes the five statements it found (gitlab/server 1, subagent-effort/hooks 4).
> - The three groups left out of that loop (file-explorer, session-hud, sonarqube) were then re-verified: file-explorer and sonarqube had no finding; session-hud/hooks had two, fixed in #465, and was clean in two further rounds. Each of the eight groups ended on at least two consecutive rounds with no finding.
> - Full round 24 over all 22 contracts plus a mechanical check of every export and citation found citation paths that did not resolve and four overstated statements; #466 fixes them.
> - Full round 25, with "a dropped condition is drift" made explicit, found 29 summary lines missing a guard; #467 adds the conditions.
> - Full round 26, under the criterion the owner then chose (false statement, citation that does not resolve or support, omitted export/event/tool/command/side effect; an omitted condition in a summary is polish), found one citation path and one wrong term in subagent-effort; #468 fixes them.
> - Full round 27 on `main` at `795119c`: no finding in any of the eight groups, and the mechanical check reports 0 missing exports (604) and 0 unresolved citations (695).
> - The comment on `FileExplorerView.isPinned` in `plugins/file-explorer/types/index.d.ts` named only `/file-explorer <path>`; #469 adds the header's `up` action, which pins the root too.
> - An independent second reading of the notes round 27 set aside as polish ruled two of them false statements (antigravity/cli: git stdout over the limit is "never cut"; session-hud/hooks: an unreported figure is "never drawn as zero", which the edit and error counts break); #471 fixes both and sharpens eight more lines.
> - Full round 28 over all 22 contracts, read with those fixes in place: six groups had no finding; session-hud/hooks and subagent-effort/hooks each had one false clause in a sentence just rewritten, fixed in #471. The ten lines edited after that reading were then checked clause by clause against the code by two fresh checkers: no finding. The mechanical check reports 0 missing exports (604) and 0 unresolved citations (705).
> - A second independent reading of the notes round 28 set aside ruled four of them false, and full round 29 (every checker told that an unqualified always/never/only/every/each/once/all/any broken in a reachable case is false) found five more statements in session-hud, subagent-effort, antigravity/cli and the two top-level contracts; #472 fixes all nine.
> - Rounds 30 to 32 repeated the full reading after each batch of fixes. They found that `redact.ts` in subagent-effort had three regular expressions that took quadratic time on long runs of blanks or slashes, against its own "linear on hostile input" rule; #472 rewrites them with identical output on 700,000 generated inputs and adds timing tests. They also found six narrow statements (refusals counted per call, where a POSIX path is rewritten, `never throws`, the end of a quoted path, `answer.md` "any text") and a dozen absolutes that an edge case broke; #472 rewords them.
> - Those rounds also named three code defects the contracts described truthfully; #473 fixes them and the contract lines that described them: session-hud counted edits and errors again after a reload (the counted ids now live in the card, written with the counts), file-explorer's `/file-explorer refresh` and `hidden` answered as done in a preview without acting (and search hits stayed stale after either), and the gitlab server dropped a line of valid JSON that is no object (`null`) without a reply (now `-32600`).
> - The reading after #473 found three more code details, fixed in #474: session-hud looked for uncounted calls in the last 50 messages, which the answers of one step of many parallel calls could fill (it now reads the newest 500 calls); file-explorer's search index could pass 50,000 paths by a few folders; and a refresh during a search searched for the text the box held before the folders were read.
> - The reading after #474 named one remaining limit: after a rewind, session-hud could count a call a second time once its id had left the bounded list. #475 keeps the counts and the ids in a value the host keeps with the conversation, so a rewind puts both back, and raises the Claude Code version the repository is checked with to 2.1.334 (under 2.1.322 the tests did not see that option). `pnpm -r typecheck` ran for the seven packages that have it and passed.
> - Final state: every one of the eight groups was read in full after its last edit with no finding, and the mechanical check reports 0 missing exports (605) and 0 unresolved citations (725).
>
> The `file:line` references in this report came from the first pass, and several are wrong. The contracts cite by `[file:symbol]` instead. Keep this report as history only.

Scope: the 22 `EGM.md` contracts written by `egm-bootstrap`, each checked against the current source by a fresh read-only checker; the two top-level contracts were checked in the main session. Only divergences are listed. Items marked **[code/docs]** are drift between the repository's own code and its existing docs or comments, not in the generated contracts.

## Cross-cutting

- **[code/docs]** `AGENTS.md:8` says one Node test runs with `node --test --test-name-pattern=<regex> <file>` from the plugin folder. That holds only for `antigravity` and `gitlab` (`"test": "node --test 'tests/*.test.ts'"`). The five hooks-module plugins (`file-explorer`, `session-hud`, `sonarqube`, `subagent-effort`, `tailscale`) run `claude plugin test .`, and their tests import `claude-code/testing`, which only that command supplies; plain `node --test <file>` cannot resolve it.
- The same wrong single-test command was copied into `plugins/file-explorer/hooks/EGM.md:82` and `plugins/subagent-effort/hooks/EGM.md:128`.
- Every plugin-level contract (`plugins/<name>/EGM.md`) omits the plugin's `tests/` folder (host fakes, `schema-types.ts`, `*.test.ts`), and several say the folder holds "only manifests and docs" while leaving out `tsconfig.json`.
- **[code/docs]** `plugins/sonarqube` and `plugins/tailscale` have no `CHANGELOG.md`, while the root `AGENTS.md` "Done for a plugin change" rule requires a changelog line for every shipped change. (Already corrected in `plugins/EGM.md`.)
- **[code/docs]** `hooks/schema.ts` (sonarqube, tailscale) and `server/schema.ts` (gitlab) say in their header that they are copies of `scripts/plugin-template/hooks/schema.ts.tmpl`, checked by `scripts/check-consistency.mjs`; neither path exists. (The contract claim was already corrected in `plugins/sonarqube/hooks/EGM.md`.)

## EGM.md

No drift detected.

## plugins/EGM.md

- Said every plugin has its own `CHANGELOG.md`; `sonarqube` and `tailscale` do not. Corrected in place during this run.

## plugins/antigravity/EGM.md

- The `bin` summary says the launcher "exits 70 when Node is too old". It exits 70 on any failure to load `../cli/main.ts` (missing file, syntax error); the message only suggests Node 22.18+ (`bin/antigravity-delegate:6-9`).

## plugins/antigravity/bin/EGM.md

No drift detected.

## plugins/antigravity/cli/EGM.md

- "Writes the project repository's git metadata only through `git worktree` commands" is wrong: `patchOf` runs `git add -A` (`implement.ts:42`) and `makeTaskWorktree` runs `git apply --index --binary` (`implement.ts:29`), both with `--git-dir` at `<repo>/.git/worktrees/<id>`; `add -A` also writes blobs into the shared object store.
- "Private (0700, owned, not a symlink) or the command refuses": `privateDir` refuses only a symlink, a non-directory or another owner; a wider mode is narrowed with `chmod 0o700` (`agy.ts:98-100`).
- "An effort not offered by `thought_level` fails before it is set" holds only when agy lists at least one level; with none, `session/set_config_option` is sent and only agy's rejection gives `effort_unavailable` (`acp.ts:186-190`).
- Quota gate thresholds are inclusive (`<=`), not "below" (`quota.ts:69`).
- The run-only-flag usage check is cited as `[main.ts:task]`; it is in `cli` (`main.ts:91-95`).
- Missing usage rules: `run --task` is refused (`main.ts:128`); `--mode implement --role review` is refused (`run.ts:121`); an unreadable quota starts the task with a warning (`run.ts:116`).
- Missing exports: `acp.ts:levelsOf`, `errors.ts:durationMs|quotaResetOf|resetSentence`, `policy.ts:isMode`, `tasks.ts:isRole`.
- Missing disk side effect: a follow-up whose changes cancel the parent's deletes the copied `patch.diff` (`run.ts:247`).

## plugins/file-explorer/EGM.md

- Omits the `tests/` folder (11 test files and `tests/host.ts`).

## plugins/file-explorer/hooks/EGM.md

- Footer hotkeys listed as `j k h l o / a r`; the `KEYS` array has `s` (label `find`), which `ui.render` maps to `/` (`register.tsx:474-477, 759`).
- Invariant "observing hooks return `next(e)` unchanged" contradicts `classic.SessionStart`, which returns `{ ...result, watchPaths: [...] }` (`register.tsx:561-570`); the contract's own Interface and Side Effects say so.
- `prompt.mention` also skips the reveal while the view is in `preview` mode (`register.tsx:613`).
- `mention` also quotes paths containing `"` and strips the `"` (`paths.ts:209`), not only paths with whitespace.
- Side Effects omits `$.fs.list` in `buildIndex` outside a repository (`register.tsx:293`) and `$.ui.panes()` in the refresh and age timers (`register.tsx:506, 512`).
- Single-test command `node --test <file>` does not work (see Cross-cutting).

## plugins/file-explorer/types/EGM.md

No drift detected.

## plugins/gitlab/EGM.md

- Omits the `tests/` folder.
- Verification lists only `test`; `package.json` also defines `validate` and `typecheck` (`package.json:6-8`), which the repository's done rule requires.

## plugins/gitlab/server/EGM.md

- `PROTOCOL = '2025-06-18'` is only the fallback: `initialize` echoes the client's `protocolVersion` unvalidated (`mcp.ts:117-119`).
- "The working folder comes from the client's first `file://` root": `folderOf` reads only `roots[0]` and returns `undefined` if it is not `file://` (`mcp.ts:34-35`).
- `defaultHost` also applies when `locate` fails to parse the remote as a GitLab project URL (`run.ts:44`, `remote.ts:101`), not only with no remote or `no-host`.
- `gitlab_pipeline run` with `variables` and an explicit `iid` is refused with `InputError`; the ref pipeline runs on `ref` (branch or tag) or the current branch, not strictly "a branch pipeline" (`pipelines.ts:95-104`).
- Missing exported input/action types: `MrAction`, `MrInput`, `CommentAction`, `CommentInput`, `PipelineAction`, `PipelineInput`, `LogInput`, `LabelAction`, `LabelInput`, `UserInput`.

## plugins/session-hud/EGM.md

- Omits the `tests/` folder and `tsconfig.json`.

## plugins/session-hud/hooks/EGM.md

- "A slash step must name a command from `$.command.list()` [steps.ts:isCommand]": `isCommand` only checks `startsWith('/')` for colouring; the check is the private `namesKnownCommand` (`steps.ts:211-214, 235`), which passes everything when `$.command.list()` failed (`register.tsx:115-117`).
- Timers: the 1 s timer is also stopped on every main `turn.complete` (`register.tsx:203`) and restarted by `prime` after a reload (`register.tsx:86`); the 30 s ticker also starts from `session.measure` (`register.tsx:164`).
- Handler list incomplete: `session.measure` also starts the ticker and writes `now` (`register.tsx:164-167`); `classic.PostModelSwitch` passes `from_model`/`to_model`, and a model change drops `cacheUsedAt` (`register.tsx:221`, `card.ts:60`).
- Missing exports: `card.ts:touchedCache|cacheUsed` (imported by `register.tsx:4`), `layout.ts:sentOf|lastTurnCells`, `view.ts:seg|tokens|finite|cacheCells`, and types in `card.ts`, `layout.ts`, `view.ts`, `palette.ts`, `usage.ts`.
- Context percent has two fallbacks the contract omits: `card.context.window` when `contextWindow` is missing, and the host's `context.percent` when tokens or window are unusable (`view.ts:34-37`).
- `clean` also strips `\p{Co}`, `\p{Cs}` and variation selectors, folds whitespace and caps combining-mark runs at 3 (`steps.ts:146-157`).
- Citations: "steps never drawn while working" is in `register.tsx:299`, not `view.ts:headCells`; `$.ui.log` is called in `observe` and the render catch (`register.tsx:39, 303`), not in `suggest`/`fill`.

## plugins/session-hud/types/EGM.md

No drift detected.

## plugins/sonarqube/EGM.md

- "Holds only manifests and docs" omits `tsconfig.json` and the `tests/` folder (12 files).
- **[code/docs]** `plugins/sonarqube/AGENTS.md:5` says the project key lookup starts at `$.session.root()`; the code uses `$.session.cwd()` (`hooks/register.tsx:56`).

## plugins/sonarqube/hooks/EGM.md

- Missing exports: `input.ts:json|isObject|arrayOf` and types `Ctx`, `Input`; `project.ts:parentOf`, `ProjectIo`; `issues.ts:issueOf|htmlText`; types in `access.ts` and `api.ts`.
- `scope` is described as covering `projectKey`; `scope()` handles only `branch`/`pullRequest`, and `projectKey()` is separate (`input.ts:72-86`).
- "Enum and list values are upper-cased": only when an `allowed` set is passed; `metricKeys` is only trimmed (`input.ts:38-41`, `quality.ts:234`).
- `sonarqube_issue` detects the project key only when `branch` or `pullRequest` is given (`issues.ts:71`), always filters on `OPEN_STATUSES` and answers `{ issue: null }` for resolved, closed or absent issues (`issues.ts:72-74`).
- A failed pull-request listing becomes `{ error }` only for a `SonarError`; other errors are rethrown (`branches.ts:201-204`).

## plugins/sonarqube/types/EGM.md

No drift detected.

## plugins/subagent-effort/EGM.md

- Omits the `tests/` folder (9 test files and `tests/host.ts`).

## plugins/subagent-effort/hooks/EGM.md

- Single-test command `node --test <file>` does not work (see Cross-cutting).
- "A rated call sends 1 or 2 requests": each `ask` may retry once, so up to 4; a call returning after a refusal reuses the cached choice and sends 0 (`jev.ts:358-375`, `register.tsx:144-147`).
- "Any failure gives `effort: null`": only a head-call failure; a failed full-brief call is swallowed and the head's level decides (`effort.ts:340, 358`).
- Refusal compares the capped effort, not Jev's raw pick (`register.tsx:150-153`).
- `redact`: single-segment absolute paths (`/tmp`) are kept; the username is replaced only when 3+ characters and not in `GENERIC_USERNAMES` (`redact.ts:186-216, 319`). `head` adds `…` only when it cut the text (`redact.ts:330`).
- "Only bounded regular expressions": patterns have open-ended quantifiers (`{16,}`, `{20,}`, `{8,}`); the code guarantees linear-time patterns, not bounded ones (`redact.ts:2-3, 25-37, 137`).
- Missing exported types: `Caps`, `Rated`, `Source`, `Status`, `ErrorClass`, `DecisionInput`.

## plugins/subagent-effort/types/EGM.md

No drift detected.

## plugins/tailscale/EGM.md

- "Holds only manifests and docs" omits `tsconfig.json` and the `tests/` folder.
- Overview omits the `SPIDER_PLUGIN_OPTION_TAILSCALE_API_KEY` fallback when the option is unset (`key.ts:8, 61-62`).

## plugins/tailscale/hooks/EGM.md

- `repo-key` and `repo-env` are presented as independent refusals; each is checked only for the source the key came from (option -> `declaresOption`, env -> `declaresEnv`) (`key.ts:68, 73`).
- The option check reads `pluginConfigs[<tailscale|tailscale@…>].options.apiKey`; the contract omits the `.options` level (`key.ts:45-46`).
- `checkKey`: `undefined` and `null` give `no-key`; only other non-strings give `bad-key` (`key.ts:33-34`).
- "Both settings are always read": a throwing `project` read returns `unreadable` before `local` is read (`key.ts:65-72`).
- Missing: exported type `Fetch` (`api.ts:12`); a throwing fetch becomes `Call failed: <message>` with `isError` (`api.ts:154`); the truncation suffix past `MAX_CHARS` (`api.ts:175-176`).
- `$.tool.register` is called in `register`, not in `keyIo`/`run` as cited (`register.tsx:36, 55`).
- Input coercion: a non-string `ifMatch` and a non-array `fields` become `undefined` (`register.tsx:78, 87`).

## plugins/tailscale/types/EGM.md

No drift detected.
