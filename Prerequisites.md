Telekasten is a lua plugin for Neovim. As such, you will need to run at least
[Neovim (v0.6.0)](https://github.com/neovim/neovim/releases/tag/v0.6.0) or the
latest neovim nighly commit.

Telekasten has a single mandatory dependency which is
[telescope.nvim](https://github.com/nvim-telescope/telescope.nvim). The other
packages listed here are optional but add lots of functionality to Telekasten.

## Neovim Plugins

### Telescope

[Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) acts as the
backbone for Telekasten. It is therefore required to have it installed first
before loading Telekasten.

This plugins is responsible for the search features, the pickers to select the
correct notes, etc.

<details>
  <summary>Install with [Vim-plug](https://github.com/junegunn/vim-plug)</summary>

  ```vim
  Plug 'nvim-lua/plenary.nvim' "Required for Telescope
  Plug 'nvim-telescope/telescope.nvim'
  ```

</details>

<details>
  <summary>Install with [Vundle](https://github.com/VundleVim/Vundle.vim)</summary>

  ```vim
  Plugin 'nvim-lua/plenary.nvim' "Required for Telescope
  Plugin 'nvim-telescope/telescope.nvim'
  ```

</details>

<details>
  <summary>Install with [Packer](https://github.com/wbthomason/packer.nvim)</summary>

  ```lua
  use {
    'nvim-telescope/telescope.nvim',
      requires = { {'nvim-lua/plenary.nvim'} }
  }
```

</details>

### Plenary

[Plenary](https://github.com/nvim-lua/plenary.nvim) is a plugin that acts as a
library to facilitate the development of other lua plugins. It is heavily used
in Telekasten and is also necessary for Telescope.

<details>
  <summary>Install with [Vim-plug](https://github.com/junegunn/vim-plug)</summary>

  ```vim
  Plug 'nvim-lua/plenary.nvim'
  ```

</details>

<details>
  <summary>Install with [Vundle](https://github.com/VundleVim/Vundle.vim)</summary>
  
  ```vim
  Plugin 'nvim-lua/plenary.nvim'
  ```

</details>

<details>
  <summary>Install with [Packer](https://github.com/wbthomason/packer.nvim)</summary>

  ```lua
  use ('nvim-lua/plenary.nvim')
  }
```

</details>

### Calendar-vim (optional)

Telekasten can optionally plug into **a bugfixed version of**
[calendar-vim](https://github.com/renerocksai/calendar-vim): Selecting a day in
the calendar will open up a telescope search with preview that lets you open the
daily note (or cancel out). The daily note  will be created if it doesn't exist.
Days with daily notes get marked in the calendar.

<details>
  <summary>Install with [Vim-plug](https://github.com/junegunn/vim-plug)</summary>

  ```vim
  Plug 'renerocksai/calendar-vim'
  ```

</details>

<details>
  <summary>Install with [Vundle](https://github.com/VundleVim/Vundle.vim)</summary>

  ```vim
  Plugin 'renerocksai/calendar-vim'
  ```

</details>

<details>
  <summary>Install with [Packer](https://github.com/wbthomason/packer.nvim)</summary>

  ```lua
  use ('renerocksai/calendar-vim')
  }
```

### Telescope-media-files.nvim (optional)

**ONLY supported on Linux**.

This [Telescope
extension](https://github.com/nvim-telescope/telescope-media-files.nvim) allows
you to preview images, pdfs and other binary files in Telescope.

Here is a demo from the original authors of
[telescope-media-files.nvim](https://github.com/nvim-telescope/telescope-media-files.nvim):
<img src="https://i.imgur.com/wEO04TK.gif" alt="Telescope-media-file Example" width="480"/>

<details>
  <summary>Install with [Vim-plug](https://github.com/junegunn/vim-plug)</summary>

  ```vim
  Plug 'nvim-telescope/telescope-media-files.nvim'
  ```

</details>

<details>
  <summary>Install with [Vundle](https://github.com/VundleVim/Vundle.vim)</summary>

  ```vim
  Plugin 'nvim-telescope/telescope-media-files.nvim'
  ```

</details>

<details>
  <summary>Install with [Packer](https://github.com/wbthomason/packer.nvim)</summary>

  ```lua
  use ('nvim-telescope/telescope-media-files.nvim')
  }
```

</details>

This extension has its own list of prerequisites. The following are recommended for optimal results:

- [Überzug](https://github.com/seebye/ueberzug) (required for image support)
- [ffmpegthumbnailer](https://github.com/dirkvdb/ffmpegthumbnailer) (optional, for video preview support)
- [pdftoppm](https://linux.die.net/man/1/pdftoppm) (optional, for pdf preview support)

### Other useful plugins (optional)

Other plugins I find useful in my day-to-day zettelkasten work:

- [telescope-symbols.nvim](https://github.com/nvim-telescope/telescope-symbols.nvim)
- [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim)
- [vim-markdown-toc](https://github.com/mzlogin/vim-markdown-toc)
- [telescope-media-files](https://github.com/nvim-telescope/telescope-media-files.nvim)

## Command-line utilities

### Xclip (optional)

Xclip is a command line utility that interfaces with the clipboard of your
operating system. It is often installed by default on Linux and MacOS systems.

Telekasten uses xclip for pasting images from the clipboard. Currently, this is
only implemented for systems that have the `xclip` utility installed.

On Ubuntu/Debian like systems:

```console
sudo apt-get install xclip
```

### Sed

Sed is _stream editor_. As such, it can be used to perform basic text
transformations and any input stream. Telekasten employs it in its `rename_note`
function in order to update all the links pointing to the renamed file across
the whole Zettelkasten.

Sed is in general installed by default on all Linux and MacOS systems.

### Ripgrep

Ripgrep is an utility used to search directories recursively for regular
expressions. This is what powers Telescope and what Telekasten uses to find your
files and tags across all your Zettelkasten directory.
