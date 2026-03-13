# gh-dark-high-contrast.nvim.nvim

A Neovim colorscheme that matches the **GitHub Dark High Contrast** theme from [Ghostty](https://ghostty.org).
Which uses [iterm2 color scheme](https://iterm2colorschemes.com/)

## Example

![example](./e.g.png)

## Requirements

- Neovim 0.8+
- `termguicolors` enabled (set automatically by the theme)

## Installation

### [lazy.nvim](https://github.com/folke/lazy.nvim)

```lua
{
  "SpicySyntax/gh-dark-high-contrast.nvim.nvim",
  lazy = false,
  priority = 1000,
  config = function()
    vim.cmd("colorscheme gh-dark-high-contrast.nvim")
  end,
}
```

### [packer.nvim](https://github.com/wbthomason/packer.nvim)

```lua
use {
  "https://iterm2colorschemes.com//gh-dark-high-contrast.nvim.nvim",
  config = function()
    vim.cmd("colorscheme gh-dark-high-contrast.nvim")
  end,
}
```

### Manual

Clone the repo into your Neovim packages directory:

```sh
git clone https://github.com/https://iterm2colorschemes.com//gh-dark-high-contrast.nvim.nvim \
  ~/.local/share/nvim/site/pack/themes/start/gh-dark-high-contrast.nvim.nvim
```

Then add to your config:

```lua
vim.cmd("colorscheme gh-dark-high-contrast.nvim")
```

## Supported Highlight Groups

- Editor UI (Normal, Cursor, StatusLine, Pmenu, etc.)
- Syntax (all standard Vim highlight groups)
- Tree-sitter (`@` captures)
- LSP semantic tokens (`@lsp.type.*`)
- Diagnostics
- Git signs (GitSigns, diff)

## License

MIT
