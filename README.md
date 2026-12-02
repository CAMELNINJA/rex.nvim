# rex.nvim

Neovim integration with the [Rex](https://www.superlogical.com/rex) terminal through the `rex` CLI.
It does nothing outside Rex (`REX_SESSION` / `REX_BLOCK` unset).

- run commands / send text in a "runner" pane next to the editor
- load the runner's output into the quickfix list
- `<C-h/j/k/l>` moves between Neovim windows and Rex panes
- open files in a new Rex pane with their own nvim

## Requirements

- Neovim 0.10+
- the `rex` CLI in `$PATH`

## Installation

[lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "CAMELNINJA/rex.nvim",
  cond = vim.env.REX_SESSION ~= nil,
  opts = {},
}
```

Without a plugin manager, put the repo on `runtimepath` and call `require("rex").setup()`.

## Configuration

Defaults:

```lua
require("rex").setup({
  runner = { split = "below", ratio = 30 },
  -- default test command per filetype for <leader>rt
  test_cmds = {
    go = "go test ./...",
    rust = "cargo test",
    python = "pytest",
    javascript = "npm test",
    typescript = "npm test",
  },
})
```

## Keymaps and commands

| Key / command                                         | Action                                                            |
| ----------------------------------------------------- | ----------------------------------------------------------------- |
| `<C-h/j/k/l>`                                         | Move between Neovim windows, then on to the neighbouring Rex pane |
| `<leader>rr` / `:RexRun [cmd]`                        | Run a command in the runner pane (a shell pane below the editor)  |
| `<leader>rl` / `:RexRerun`                            | Rerun the last command                                            |
| `<leader>rt`                                          | Run tests for the filetype (`go test ./...`, `cargo test`, ...)   |
| `<leader>rs` / `:RexSend`                             | Send the current line or visual selection to the runner           |
| `<leader>rq` / `:RexQuickfix`                         | Load the runner's output into the quickfix list                   |
| `<leader>rf` / `:RexFocus`                            | Focus the runner pane                                             |
| `<leader>rk` / `:RexClose`                            | Close the runner pane                                             |
| `<leader>rv`, `<leader>rh` / `:RexSplit [dir] [file]` | Open the file in a new Rex pane with its own nvim                 |

See `:help rex` for details.
