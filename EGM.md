# spider-claude-mods Blueprint

## System Overview

Claude Code plugin marketplace (`.claude-plugin/marketplace.json`). Each plugin under `plugins/` is a pnpm workspace package that Claude Code loads on its own; plugins share no runtime code and never call each other. They reach the host in four ways:

- **Hooks module** (`hooks/hooks.json` -> `hooks/register.tsx`): file-explorer, session-hud, sonarqube, subagent-effort, tailscale. The module gets host access only through `$` and registers handlers with `on(...)`.
- **MCP server** (`.mcp.json` -> `server/main.ts` over stdio): gitlab, which also ships a `gitlab` skill.
- **CLI on the Bash tool's PATH** (`bin/`): antigravity, called by its `delegate` skill.
- **Skills only** (`skills/`, Markdown, no code): gchat, github. gchat's `gchat-mr-review` skill has Claude use the gitlab plugin's tools.

```mermaid
flowchart LR
  CC[Claude Code host]
  subgraph hooks[Hooks modules]
    FE[file-explorer]
    HUD[session-hud]
    SQ[sonarqube]
    SE[subagent-effort]
    TS[tailscale]
  end
  GL[gitlab MCP server]
  AG[antigravity-delegate CLI]
  SK[gchat, github skills]
  CC -- "on(...) events, $ calls" --> hooks
  CC -- "stdio JSON-RPC" --> GL
  CC -- "Bash tool" --> AG
  CC -- "skill text" --> SK
  SQ -- "HTTPS GET" --> SonarQube[(SonarQube 9.x)]
  SE -- "HTTPS POST" --> Jev[(api.typesafe.ai)]
  TS -- "HTTPS" --> Tailscale[(api.tailscale.com/api/v2)]
  GL -- "HTTPS" --> GitLab[(GitLab REST v4)]
  AG -- "ACP over stdio" --> agy[agy CLI]
  FE -- "git, uname, editor" --> Proc[local processes]
  HUD -- "git" --> Proc
  GL -- "git, ssh -G" --> Proc
  AG -- "git, rm -rf" --> Proc
```

## Subdirectories & System Boundaries

- plugins: [./plugins/EGM.md](./plugins/EGM.md) - One folder per plugin; links each plugin's contract.

## Global Invariants

- Plugins are independent: each has its own manifest and version, those with code have their own tests (gchat and github only `validate`), and none imports another plugin's code [plugins/*/.claude-plugin/plugin.json, plugins/*/package.json].
- `schema.ts` is byte-identical across plugins that have it (`plugins/sonarqube/hooks`, `plugins/tailscale/hooks`, `plugins/gitlab/server`); edit one, copy to all, and each tool's `inputSchema` satisfies `SchemaFor` of its input type [AGENTS.md:Code rules].
- A module hook on tool calls turns Code Mode off: file-explorer, sonarqube, subagent-effort and tailscale subscribe to `tool.call`; session-hud, gitlab, antigravity, gchat and github do not [AGENTS.md:Code rules].
- Credentials (gitlab `tokens`, sonarqube url/token, subagent-effort `apiKey`, tailscale `apiKey`) count only as a whole source, never mixed; a source declared in project or local settings is refused, except that sonarqube accepts a repository value the user settings also give [plugins/sonarqube/hooks/access.ts:repoChose]; messages name the option or variable, never the value [AGENTS.md:Code rules, per-plugin contracts].
- MCP servers read plugin options from `SPIDER_<PLUGIN>_OPTION_*` and delete them from their environment so child processes do not inherit them [plugins/gitlab/server/main.ts].

## Global Side Effects

- Network: GitLab REST v4 (gitlab, including `POST` and `PUT` writes on merge requests and their comments, project labels, pipelines and jobs [plugins/gitlab/server/api.ts:send]), plus up to three redirect hops a response names, such as a job log in object storage, with the token only on the same origin [plugins/gitlab/server/node.ts:nodeFetch]; SonarQube API (sonarqube, read-only), Tailscale API v2 (tailscale, including writes that change tailnet state), `api.typesafe.ai` (subagent-effort, redacted briefs). Model requests through the host: session-hud's `$.model.fork` after a main turn that ends in an answer of at least 80 trimmed characters, only when `nextSteps` is on [plugins/session-hud/hooks/register.tsx:register, plugins/session-hud/hooks/steps.ts:earnsSteps, plugins/session-hud/hooks/register.tsx:suggest].
- Panes, prompt, clipboard, toasts and watch paths through the host: file-explorer opens, focuses and closes its `Files` pane (`$.ui.open`, `$.ui.focus`, `$.ui.close`) [plugins/file-explorer/hooks/register.tsx:register, plugins/file-explorer/hooks/register.tsx:apply], inserts `@path` into the prompt (`$.prompt.fill`) and copies a relative path (`$.ui.copy`) [plugins/file-explorer/hooks/register.tsx:mentionInPrompt, plugins/file-explorer/hooks/register.tsx:apply], and at `classic.SessionStart` adds the git dir's `index` and `HEAD` to the host's `watchPaths` when it finds a git dir for the cwd [plugins/file-explorer/hooks/register.tsx:register]; session-hud draws its card above the prompt when the host renders `AbovePrompt` (`ui.render`) [plugins/session-hud/hooks/register.tsx:register], suggests the first next step (`$.prompt.suggest`) and puts a chosen one in the prompt box or, on a surface with no composer, on the clipboard, with a toast when the prompt box is busy, after copying, or when copying fails [plugins/session-hud/hooks/register.tsx:suggest, plugins/session-hud/hooks/register.tsx:fill]; subagent-effort toasts once per reason in each load of its module when Jev is off [plugins/subagent-effort/hooks/register.tsx:warnOff, plugins/subagent-effort/hooks/register.tsx:register].
- Local processes: `git` (file-explorer, session-hud, gitlab, antigravity), `uname -s` and the configured editor or opener (file-explorer), `ssh -G` (gitlab), `agy` and `rm -rf` on its own worktree folders when `git worktree remove` fails or no repository is known (antigravity).
- Disk writes outside the checkout: `~/.claude/subagent-effort/routes.jsonl` and its rotated `routes.1.jsonl` (subagent-effort); `$XDG_STATE_HOME/spider-antigravity` or `~/.local/state/spider-antigravity` with task folders (brief, record, answer, review findings, patch), worktrees, a private agy home (`gemini/`, with the plugin's agy `settings.json` and `config.json`), session lock files under `locks/` and a `usage.json` quota cache (antigravity) [plugins/antigravity/cli/tasks.ts:createTaskDir, plugins/antigravity/cli/tasks.ts:saveTask, plugins/antigravity/cli/run.ts:runTask, plugins/antigravity/cli/agy.ts:prepareHome, plugins/antigravity/cli/tasks.ts:lockSession, plugins/antigravity/cli/quota.ts:cachedUsage]. antigravity also deletes there: task folders past the newest 50 or older than 7 days, except the parent task's; a session's lock file on release, a lock that names no live process, the `.takeover` guard file of that takeover and a stale guard left behind; the copied `patch.diff` of a follow-up whose changes cancel the parent's; and task worktree folders, through `git worktree remove` or the `rm -rf` fallback [plugins/antigravity/cli/tasks.ts:pruneTasks, plugins/antigravity/cli/run.ts:runTask, plugins/antigravity/cli/tasks.ts:lockSession, plugins/antigravity/cli/review.ts:removeWorktree, plugins/antigravity/cli/review.ts:sweepWorktrees]. No plugin edits files in the user's working tree; antigravity's `git worktree add --detach --lock` does register its worktrees in the repository's git metadata, its `git worktree unlock`, `remove --force --force` and `prune` change that metadata again when it removes a worktree of a known repository (`prune` drops that repository's other stale worktree entries too), and its `git apply --index` of an earlier task's patch and `git add -A` in an implement worktree write blobs into the shared object store [plugins/antigravity/cli/review.ts:makeReviewWorktree, plugins/antigravity/cli/review.ts:removeWorktree, plugins/antigravity/cli/implement.ts:makeTaskWorktree, plugins/antigravity/cli/implement.ts:patchOf].
- Conversation record through the host: session-hud writes its tool counts and the ids of the counted calls with `lasts: 'transcript'`, which asks the host to keep that value with the conversation [plugins/session-hud/hooks/register.tsx:countTools].
- `plugins/*/.claude-plugin/types/` is written by an interactive Claude Code session that loads the plugin and is git-ignored.

## System Verification

- Run: `pnpm check` (`validate` + `test` + `typecheck`); one plugin: `pnpm --filter <name> <script>` (gchat and github have only `validate`).
