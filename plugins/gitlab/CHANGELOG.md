# Changelog

## 0.9.2 (2026-12-02)

### Bug Fixes

* a line of valid JSON that is not a message object (`null`, a number, an array) is answered with `-32600` instead of rejecting inside the server ([#473](https://github.com/anderson-spider/spider-claude-mods/pull/473))

## 0.9.1 (2026-12-02)

### Bug Fixes

* the `schema.ts` header comment names the copies it must match, instead of a template file that does not exist ([#460](https://github.com/anderson-spider/spider-claude-mods/pull/460))

## 0.9.0 (2026-11-17)

### ⚠ BREAKING CHANGES

* the tools are named `mcp__plugin_gitlab_gitlab__<tool>` instead of `mcp__gitlab__<tool>`, so permission rules need the new name, and the plugin needs `node` 22.18 or later on `PATH` ([#442](https://github.com/anderson-spider/spider-claude-mods/pull/442))

### Features

* serve the tools from an MCP server of the plugin, with no hooks, so Code Mode stays available ([#442](https://github.com/anderson-spider/spider-claude-mods/pull/442))

## [0.8.0](https://github.com/anderson-spider/spider-claude-mods/compare/gitlab-v0.7.1...gitlab-v0.8.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* migrate the agent-skills skills into plugins named by function ([#432](https://github.com/anderson-spider/spider-claude-mods/issues/432))

### Features

* migrate the agent-skills skills into plugins named by function ([#432](https://github.com/anderson-spider/spider-claude-mods/issues/432)) ([8b3faa1](https://github.com/anderson-spider/spider-claude-mods/commit/8b3faa1c548c1303fedee99b069e74b785d84c1f))
