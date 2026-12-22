# Language Plugin

A Language Plugin of [codestyle.nvim](https://github.com/a1exk-dev/codestyle.nvim), the Core. The skills, the process policies (commits, branches and versions, changelog, issues), and the decisions that cover more than one repo live in [codestyle-home](https://github.com/a1exk-dev/codestyle-home). Follow its `AGENTS.md` for process. This repo keeps no copy of the skills or policies ([home ADR-0009](https://github.com/a1exk-dev/codestyle-home/blob/main/docs/adr/0009-only-the-home-keeps-the-skills-and-policies.md)): start agent sessions at the home root.

## Knowledge

- Before you examine or change this repo, read `CONTRIBUTING.md`, the Core's `GLOSSARY.md` for the project terms, and the Core's contract in `lua/codestyle/types.lua`. Obey the Core ADRs and home ADR-0003 that `CONTRIBUTING.md` links, because each ADR records a decision that the code does not show.
- Never edit `test/corpus/` by hand: the Core dev script writes it.

## Release

This rule is for a Language Plugin. In the template repo, `codestyle-language-template.nvim`, skip it: the template is no Language Plugin.

After this plugin's first release on `main`, get it listed in awesome-neovim:

1. Open a home issue "List `<owner>/<repo>` in awesome-neovim" with `gh issue create -R a1exk-dev/codestyle-home --label ready-for-agent --label enhancement`.
2. In its body, tell the agent to:
   - follow the listing steps of [List the Core in awesome-neovim](https://github.com/a1exk-dev/codestyle-home/issues/68): the list's rules, one line, and the operator's approval of the text before the pull request. Skip its Core-only steps, the Core release with the demo GIF and the Core repo's age.
   - put the line in this language's subsection under "Programming Languages Support" when one exists, else in "Formatting".
   - open the pull request one week or more after the release.

## Checks

- The rulesets of `main` and `develop` require five checks: the tests on Neovim 0.11.7 and stable, StyLua, and lua-language-server in `.github/workflows/ci.yml`, and `typos` in `.github/workflows/spelling.yml`. `main` also requires `source-branch` of `.github/workflows/source-branch.yml`, so it takes only `release/*` and `hotfix/*` branches. Before you add or remove a required check, ask the operator.
