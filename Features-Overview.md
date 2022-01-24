<div align="center">

# ![](img/telekasten-logo-gray-270x87.png)

<!-- [![Lua](https://img.shields.io/badge/Lua-blue.svg?style=for-the-badge&logo=lua)](http://www.lua.org) -->
<!-- [![Neovim](https://img.shields.io/badge/Neovim%200.6+-green.svg?style=for-the-badge&logo=neovim)](https://neovim.io) -->
[![Lua](https://img.shields.io/badge/Lua-blue.svg?style=plastic&logo=lua)](http://www.lua.org)
[![Neovim](https://img.shields.io/badge/Neovim%200.6+-green.svg?style=plastic&logo=neovim)](https://neovim.io)

</div>

## Most important features

- Find notes by name, #tag
- Search within all notes
- Journal support (daily/weekly notes, find notes by date)
- **Templates for note creation**
- Place and follow links to your notes or create new ones
- Create notes on-the-fly if it does not exist already
- Advanced linking (find backlinks, find all links to a specific note)
- Support for links to headings or specific paragraphs
- **Note renaming**: rename a note and update automatically the links to it
- **Calendar support**
- **Advanced image management**: paste images from clipboard, insert links to images

![image](https://user-images.githubusercontent.com/30892199/145457184-758ae6cd-f1d2-48b4-b09b-4fa7e45c493f.png)

### Search-based navigation

Every navigation action, like following a link, is centered around a Telescope
search: a Telescope search popup is opened, and in the case of following a link,
the search-text is pre-filled with the target.  So, instead of opening the
linked note, you get a preview in Telescope and can decide if you actually want
to go there. Since the search is often likely to show up more than one result,
you can preview related notes immediately.

#### The preview is a powerful feature

Leaving the opening of the note to Telescope, you can decide with one keypress
whether you want to open the note in a split or in the current window - or if
you've seen enough.

### Calendar support

Telekasten can optionally plug into
[calendar-vim](https://github.com/renerocksai/calendar-vim). Selecting a day in
the calendar will open up a telescope search with preview that lets you open the
daily note (or cancel out and keep browsing your calendar). The daily note will
be created if it doesn't exist. Days with daily notes get marked in the
calendar.

### Image manipulation

If you have `xclip` installed, Telekasten can even **paste images from the
clipboard** into a dedicated (sub)directory and insert a wiki or markdown link
at the current cursor position!

## Screenshots

Screenshots | Example
------------|-------------
![](img/2021-12-03_13-21.png)| Telescope picker for a daily journal entry, with custom highlights
![](https://user-images.githubusercontent.com/30892199/145457923-d3e3a20b-9a33-42d1-aa21-3de6b2295737.png)|Image preview within Telescope, using the [Telescope-media-files.nvim plugin](Prerequisites#telescope-media-filesnvim-optional)
![](img/tags-linkcounts.png)|Grep picker can show the number of links and backlinks to and from each notes to simplify linking everything together.
