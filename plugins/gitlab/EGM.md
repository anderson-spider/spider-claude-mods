# gitlab

## Overview

The `gitlab` Claude Code plugin. It ships no hooks module: `.mcp.json` starts a Node MCP server (`server/main.ts`) and passes the plugin's `tokens` and `defaultHost` options to it as `SPIDER_GITLAB_OPTION_TOKENS` and `SPIDER_GITLAB_OPTION_DEFAULT_HOST`. The server exposes merge request, MR comment, pipeline, job log, label and user tools; the bundled skill tells the main agent when and how to use them. This folder itself holds manifests (`package.json`, `tsconfig.json`, `.mcp.json`, `.claude-plugin/plugin.json`), docs, and `tests/` (the `host.ts` and `fake-api.ts` fakes, the `expect.ts` shim over `node:test`, `schema-types.ts` and `*.test.ts`, run with `node --test 'tests/*.test.ts'`).

## Subdirectories & Boundaries

- server: [./server/EGM.md](./server/EGM.md) - stdio JSON-RPC MCP server with six tools (`gitlab_mr`, `gitlab_mr_comment`, `gitlab_pipeline`, `gitlab_job_log`, `gitlab_label`, `gitlab_user`). It resolves host, token and project from the git remote and the plugin options, refuses credentials that the repository's own settings declare, masks the token in whatever a tool run answers, and calls the GitLab REST API v4, following up to three redirects to any origin, with the token only on the request's own origin [server/node.ts:nodeFetch]. It runs `git` (remote URL, current branch) and `ssh -G` (SSH alias lookup, no connection) [server/remote.ts:locate, server/remote.ts:currentBranch, server/remote.ts:sshHostname, server/node.ts:nodeDeps].
- skills/gitlab: [./skills/gitlab/SKILL.md](./skills/gitlab/SKILL.md) - the `gitlab` skill: main-agent guidance for GitLab URLs, MRs, pipelines, jobs and MR comments through this plugin's `mcp__plugin_gitlab_gitlab__*` tools.

## Verification

- Run: `pnpm --filter gitlab test`
- Validate: `pnpm --filter gitlab validate` (`claude plugin validate --strict .`)
- Type check: `pnpm --filter gitlab typecheck` (`tsc`)
