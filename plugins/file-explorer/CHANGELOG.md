# Changelog

## 0.4.7 (2026-12-02)

### Bug Fixes

* the search index holds at most 50,000 paths with the folders counted (it could pass that by a few), and a refresh during a search searches for what the box holds when the folders have been read, not for what it held before ([#474](https://github.com/anderson-spider/spider-claude-mods/pull/474))

## 0.4.6 (2026-12-02)

### Bug Fixes

* `/file-explorer refresh` and `/file-explorer hidden` act in every mode, and `hidden` says whether dotfiles are now shown; in a preview they did nothing and still answered as done ([#473](https://github.com/anderson-spider/spider-claude-mods/pull/473))
* the search hits are searched again after a refresh, after dotfiles are shown or hidden, and when the search is opened with a query left from before; they stayed as found until the next key in the search box ([#473](https://github.com/anderson-spider/spider-claude-mods/pull/473))

## 0.4.5 (2026-12-02)

### Bug Fixes

* the `FileExplorerView.isPinned` comment names the header's `up` action, the second place that pins the root ([#469](https://github.com/anderson-spider/spider-claude-mods/pull/469))

## 0.4.4 (2026-12-02)

### Bug Fixes

* the `parseStatus` comment names `--untracked-files=normal`, the flag `register.tsx` runs ([#460](https://github.com/anderson-spider/spider-claude-mods/pull/460))

## [0.4.3](https://github.com/anderson-spider/spider-claude-mods/compare/file-explorer-v0.4.2...file-explorer-v0.4.3) (2026-11-10)


### Bug Fixes

* **file-explorer:** let go of a pinned folder with /file-explorer unpin ([#414](https://github.com/anderson-spider/spider-claude-mods/issues/414)) ([845d2f9](https://github.com/anderson-spider/spider-claude-mods/commit/845d2f9b8e86e59bae19007557fddfdab9eb8f48))
