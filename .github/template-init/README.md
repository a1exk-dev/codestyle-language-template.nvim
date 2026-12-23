# codestyle-tsquery.nvim

The Tree-sitter query Language Plugin of [codestyle.nvim](https://github.com/a1exk-dev/codestyle.nvim), the Core.

## Requirements

- Neovim 0.11 or later.
- [codestyle.nvim](https://github.com/a1exk-dev/codestyle.nvim), the Core, and [snacks.nvim](https://github.com/folke/snacks.nvim), which draws the Menu.
- The Tree-sitter parser `tsquery`. For example, install it with [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter): `:TSInstall tsquery`.

## Install

With [lazy.nvim](https://github.com/folke/lazy.nvim), or in `lua/plugins/` of LazyVim:

```lua
{
  'a1exk-dev/codestyle.nvim',
  dependencies = {
    'folke/snacks.nvim',
    'a1exk-dev/codestyle-tsquery.nvim',
  },
}
```

With `vim.pack` (Neovim 0.12+):

```lua
vim.pack.add({
  'https://github.com/a1exk-dev/codestyle.nvim',
  'https://github.com/folke/snacks.nvim',
  'https://github.com/a1exk-dev/codestyle-tsquery.nvim',
})
```

## Pin a version

The specs above install the latest release, because `main` holds only released commits. To choose when a breaking minor version reaches you, pin a range on each repo:

- lazy.nvim: `version = '^0.<minor>'` stays on one minor version: for example, `'^0.1'` keeps you on 0.1.x. From 1.0, `version = '1.*'` stays on 1.x.
- `vim.pack`: `{ src = 'https://github.com/a1exk-dev/codestyle-tsquery.nvim', version = vim.version.range('^0.<minor>') }`, or `vim.version.range('1.*')` from 1.0.

## Usage

See the [Core README](https://github.com/a1exk-dev/codestyle.nvim#readme) for the first run and the other Language Plugins, and `:help codestyle-tsquery` for the Options of this plugin.

## License

[MIT](LICENSE)
