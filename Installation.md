Install Telekasten with your plugin manager of choice.

Using [Vim-plug](https://github.com/junegunn/vim-plug)

```vim
Plug 'nvim-telescope/telescope.nvim'
Plug 'nvim-lua/plenary.nvim'
Plug 'renerocksai/telekasten.nvim'
```

Using [Vundle](https://github.com/VundleVim/Vundle.vim).

```vim
Plugin 'nvim-telescope/telescope.nvim'
Plugin 'nvim-lua/plenary.nvim'
Plugin 'renerocksai/telekasten.nvim'
```

Using  [Packer](https://github.com/wbthomason/packer.nvim)

```lua
use {
    'renerocksai/telekasten.nvim',
    requires = {
      'nvim-telescope/telescope.nvim',
      'nvim-lua/plenary.nvim'
    },
}
```

[Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) and
[Plenary.nvim](https://github.com/nvim-lua/plenary.nvim) are included
in these snippets as they are both mandatory for Telekasten to work. See
[Prerequisites](Prerequisites) for a list of other useful plugins to enhance
your Telekasten experience.

Once Telekasten is installed, it is heavily advised to properly
**[configure it](Configuration)!**
