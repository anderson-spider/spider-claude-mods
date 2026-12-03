# Changelog

## 0.8.2 (2026-12-02)

### Bug Fixes

* redaction no longer takes quadratic time on a long run of blanks after a secret name's colon or `=` or at the start of an indented line, nor on a long run of slashes inside a path; what it redacts is unchanged ([#472](https://github.com/anderson-spider/spider-claude-mods/pull/472))

## 0.8.1 (2026-11-17)

### Bug Fixes

* `/subagent-effort-eval`'s architecture brief lists `plugins/session-hud/hooks`, since `plugins/antigravity` is gone ([#455](https://github.com/anderson-spider/spider-claude-mods/pull/455))
