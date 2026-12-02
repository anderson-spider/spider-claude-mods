# plugins

## Overview

One Claude Code plugin per folder, each a pnpm workspace package with its own `.claude-plugin/plugin.json`, `README.md`, `AGENTS.md` and `CHANGELOG.md`. All nine are listed in `.claude-plugin/marketplace.json`. Six plugins ship a hooks module (`hooks/register.tsx`, loaded through `hooks/hooks.json`) or an MCP server; `antigravity` ships a CLI on the Bash tool's PATH. `gchat` and `github` hold only skills (Markdown) and have no EGM contract.

## Subdirectories & Boundaries

- antigravity: [./antigravity/EGM.md](./antigravity/EGM.md) - `antigravity-delegate` CLI that delegates tasks to the agy CLI over ACP, answering its permission requests by mode and running reviews and implementations in private git worktrees. No hooks, so Code Mode stays on.
- file-explorer: [./file-explorer/EGM.md](./file-explorer/EGM.md) - Hooks module that draws a `Files` pane with git status, recent activity, search and preview. It hooks `tool.call`, so Code Mode is off.
- gitlab: [./gitlab/EGM.md](./gitlab/EGM.md) - Stdio MCP server with six GitLab tools (`gitlab_mr`, `gitlab_mr_comment`, `gitlab_pipeline`, `gitlab_job_log`, `gitlab_label`, `gitlab_user`) against the REST API v4. No hooks, so Code Mode stays on.
- session-hud: [./session-hud/EGM.md](./session-hud/EGM.md) - Hooks module that draws a card above the prompt (model, workspace, context, limits, last turn, next steps). No tool-call hooks, so Code Mode stays on.
- sonarqube: [./sonarqube/EGM.md](./sonarqube/EGM.md) - Hooks module that registers eight read-only `sonarqube_*` tools for SonarQube 9.x (HTTPS GET only). It hooks `tool.call`, so Code Mode is off.
- subagent-effort: [./subagent-effort/EGM.md](./subagent-effort/EGM.md) - Hooks module that rates each native `Agent` call with Jev and refuses calls whose effort differs from the pick, up to twice, logging to `~/.claude/subagent-effort/routes.jsonl`. It hooks `tool.call`, so Code Mode is off.
- tailscale: [./tailscale/EGM.md](./tailscale/EGM.md) - Hooks module that registers `tailscale_get` (redacted reads) and `tailscale_write` (POST/PUT/PATCH/DELETE) against the Tailscale API v2. It hooks `tool.call`, so Code Mode is off.
