- [General help](Get-help#general-help)
- [Command palette](Get-help#command-palette)
- [Issues](Get-help#issues)

---

## General help

The best and most reliable way to get help regarding Telekasten is to use the
neovim help.

```vim
:h telekasten.nvim
```

If you require help regarding a specific aspect of Telekasten, do not use the
auto-completion so look for the proper feature

```vim
:h telekasten.<TAB>   " or whatever your completion key is there
```

Alternatively, you can also use Telescope directly: `:Telescope help_tags` and
search for `telekasten`.

## Command palette

Telekasten comes with a handy [[command palette|Commands#the-command-palette]]
that you can call if you do not remember the name of the function you need.
Simply use `:Telekasten panel` or `:lua require('telekasten').panel()` to bring
a pop-up that will let you search across all Telekasten functions.

See [[Mappings]] to make this palette even more powerful.

## Issues

If you encounter some issue with Telekasten, the best way to report it is to
fill in an [issue report on
Github](https://github.com/renerocksai/telekasten.nvim/issues/).

If you want to discuss some idea more in depth, you can also look at [the
discussions on
Github](https://github.com/renerocksai/telekasten.nvim/discussions).
