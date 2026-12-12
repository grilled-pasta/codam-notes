Your config is small and cleanly laid out: lazy.nvim for plugins, built-in LSP with nvim-cmp, flake8 and mypy on save, Telescope, Harpoon and nvim-tree. The main problems are a few settings that silently do nothing or clash.

## Fix these first

|Where|Problem|Fix|
|---|---|---|
|`python.lua`|`autoimportcompletions` is misspelled, so it's ignored|Use `autoImportCompletions`|
|`lua.lua`, `c.lua`|`filetype` should be `filetypes`. Your `luals` server can attach to non-Lua files|For Lua, replace the block with `vim.lsp.enable('lua_ls')`|
|`Makefile.lua`|Never loads, because the filetype is `make`. I also found no language server mode in `mbake`|Delete it|
|Both header plugins|Both map `F1` and share an autocommand group name, so one can cancel the other's auto-update|Keep one, or rename one plugin's group in a fork|
|`harpoon.lua`|`require('telescope...')` at the top can fail on a fresh install|Move those two lines inside the functions that use them|
|`colors.lua`|lualine ignores `theme` where you put it|`opts = { options = { theme = "auto" } }`|

## Worth improving

- **Completion:** basedpyright isn't given nvim-cmp's capabilities. Add this to `lsp.lua`, inside a `config` function:
    
    ```lua
    vim.lsp.config('*', { capabilities = require('cmp_nvim_lsp').default_capabilities() })
    ```
    
- **Accidental completions:** in `cmp.lua`, set `select = false` so Enter only accepts an item you picked.
- **Line length:** your `.flake8` sets no limit, so it uses 79. Set `textwidth` and `colorcolumn` to 79.
- **Type checking:** you turned off `reportArgumentType`, which catches real mistakes. I'd turn it back on while learning.
- **Find files:** remove `<ESC>` from the `<leader>ff` mapping so you can type your search straight away.
- **Undo:** add `vim.opt.undofile = true` to keep undo history after closing files.
- **Tab key:** mapping `<Tab>` also overrides `Ctrl-i` (jump forward).
- **Tidying:** move `lua/plugins/treesitter-cli/` out of the plugins folder.

## Most useful shortcuts

`Space` is your leader key.

|Keys|Action|
|---|---|
|`Space ff` / `Space fg`|Find files / search text|
|`Space fb`|Switch buffer|
|`Space cd`|Toggle file tree (`a` new, `r` rename, `d` delete)|
|`Space a` / `Space fl`|Add to Harpoon / list Harpoon files|
|`Ctrl-n` / `Ctrl-p`|Next / previous Harpoon file|
|`Space v` / `Space x`|Vertical split / close window|
|`Space h j k l`|Move between windows|
|`Tab` / `Shift-Tab`|Next / previous tab|
|`Space t` / `Space ft`|Terminal below / floating|
|`Ctrl-j` / `Ctrl-x` (in terminal)|Leave terminal mode / toggle terminal|
|`Space pr` / `Space pi`|Run file / run and stay in Python|
|`Space dd`|List diagnostics|

These are built into your NeoVim version:

|Keys|Action|
|---|---|
|`K`|Documentation under cursor|
|`Ctrl-]` / `Ctrl-o`|Go to definition / jump back|
|`grr` / `grn`|Find references / rename|
|`gra`|Code actions|
|`[d` / `]d`|Previous / next diagnostic|
|`gcc`|Comment a line|

I haven't run your full config, so change one thing at a time and restart. I can also turn the shortcuts into a one-page cheat sheet if you like.