# Changelog

## 0.16.4 (2026-12-02)

### Bug Fixes

* a rewind no longer counts earlier edits and errors a second time: the counts and the ids of the counted calls are kept with the conversation, so a rewind puts back what stood there, and the card shows a copy of them ([#475](https://github.com/anderson-spider/spider-claude-mods/pull/475))

## 0.16.3 (2026-12-02)

### Bug Fixes

* a step with dozens of parallel calls is counted in full: a reading looks at the newest 500 tool calls, not at the last 50 messages, which the answers alone could fill ([#474](https://github.com/anderson-spider/spider-claude-mods/pull/474))

## 0.16.2 (2026-12-02)

### Bug Fixes

* edits and errors are not counted a second time after a plugin reload or a `session.end`: the ids of the counted calls are kept in the card's state, written together with the counts ([#473](https://github.com/anderson-spider/spider-claude-mods/pull/473))

## 0.16.1 (2026-12-02)

### Bug Fixes

* the `ui.render` comment names what the handler reads besides atoms: the event and the `cacheTtl` option ([#472](https://github.com/anderson-spider/spider-claude-mods/pull/472))

## 0.16.0 (2026-11-17)

### ⚠ BREAKING CHANGES

* `/session-hud-panel` and the session panel are removed, and the card no longer shows the running subagents or the tokens they used ([#441](https://github.com/anderson-spider/spider-claude-mods/pull/441))

### Features

* count edits and errors from the transcript, with no `tool.call` or `agent.spawn` hook, so Code Mode stays available ([#441](https://github.com/anderson-spider/spider-claude-mods/pull/441))

## [0.15.0](https://github.com/anderson-spider/spider-claude-mods/compare/session-hud-v0.14.0...session-hud-v0.15.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* migrate the agent-skills skills into plugins named by function ([#432](https://github.com/anderson-spider/spider-claude-mods/issues/432))

### Features

* migrate the agent-skills skills into plugins named by function ([#432](https://github.com/anderson-spider/spider-claude-mods/issues/432)) ([8b3faa1](https://github.com/anderson-spider/spider-claude-mods/commit/8b3faa1c548c1303fedee99b069e74b785d84c1f))
