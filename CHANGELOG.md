# Changelog

## Unreleased

### Changed

- Test only with the hand-written cases of `test/cases/`, without the vendored corpus, and pin the Core to v0.3.0 (Aliaksandr Katkou)

### Added

- Add the files that each Language Plugin keeps, with a sample Tree-sitter query plugin, its test runner and the Core's CI (Aliaksandr Katkou)
- Add `scripts/init.lua`, which turns a repo made from the template into a Language Plugin with your id and Name, and the `Template self-check` workflow, which runs it on a throwaway copy and checks the result (Aliaksandr Katkou)
