# OS Subtleties

This plugin was primarily developed on and tested for Linux. While this plugin
works on Windows and MacOS, it is not assured that all functions are supported
to their full potential. This is especially true for Windows, as Telekasten has
not even been tested on it. Even on macOS, some of the features like image
preview will not work out-of-the-box.

This page will list a few tips on how to improve your workflow with Telekasten
under these two Operating Systems. Links to common issues and discussions
regarding OS support will also be added here.

## Windows

In general, Telekasten works properly on Windows. Most issues come from the
different style used for specifying paths in Windows and in Unix systems. By
adopting the Unix convention, most of these issues should just vanish.

To avoid the most common Windows issues:

- Best option: don't use Windows if possible
- Second best option: try WSL2 on Windows and pretend you're on Linux
- if you **must** use Windows, use `/Users/myname/zettelkasten` instead of `~/zettelkasten`
- **NEVER** use `C:\Users\myname` style paths

### Known issues

- It is unclear for now if Telekasten accepts or not a Zettelkasten home that
  would non be in the `C:\` drive.

## MacOS

MacOS shares lots of commonalities with Linux. Because of that, only almost
everything will work out of the box.

### Known issues

- **Image preview not supported**. This is a shortcoming of the
  [Telescope-media-files.nvim](https://github.com/nvim-telescope/telescope-media-files.nvim)
  plugin. The developers are aware of this, but no updates or follow-up was
  proposed so far (see [issue
  #17](https://github.com/nvim-telescope/telescope-media-files.nvim/issues/17)).
