- [Usage](Lua-functions#usage)
- [List of lua functions](Lua-functions#list-of-lua-functions)

---

Telekasten defines multiple lua-functions, that are at the basis of the regular
[Telekasten commands](Commands).

Lua functions bring two major benefits to Telekasten. The first one is to
simplify [key mappings](Mappings). The second one is the ability to precisely
customize the output by passing tailored arguments to the functions (see
[Advanced Key Mappings](Mappings#advanced-key-mappings)).

## Usage

To use one of the functions listed below, just run them with the `:lua ...` command, as in the example:

```vim
:lua require("telekasten").find_daily_notes()
```

To further customize the function output, arguments can be passed to the
functions as a list like so:

```vim
:lua require('telekasten').follow_link({follow_tag="#urgent"})
```

## List of lua functions

| Function | Use | Optional arguments |
|----------|-----|-----------|
|`new_note()` | Prompts for title and creates new note (optionally following a template), then shows it in Telescope | / |
|`new_templated_note()` | prompts for title and then uses telescope for choosing a template. When a template is selected, a new note is created with it and opened. Should the note exist, it is opened immediately| / |
|`find_notes()` | find notes by file name (title), via Telescope |
`insert_after_inserting` <br /> `close_after_yanking` |
|`find_daily_notes()` | find daily notes by date (file names, sorted, most recent first), via Telescope.  If today's daily note is not present, it can be created optionally, honoring the configured template  | `insert_after_inserting` <br /> `close_after_yanking` <br /> `dailies_create_nonexisting`|
|`goto_today()`| pops up a Telescope window with today's daily note pre-selected. Today's note can optionally be created if not present, using the configured template | / |
|`find_weekly_notes()`| find weekly notes by week (file names, sorted, most recent first), via Telescope.  If this week's weekly note is not present, it can be created optionally, honoring the configured template |`insert_after_inserting` <br /> `close_after_yanking` <br /> `weeklies_create_nonexisting`|
|`goto_thisweek()`| pops up a Telescope window with this week's weekly note pre-selected. This week's note can optionally be created if not present, using the configured template |`insert_after_inserting` <br /> `close_after_yanking` <br /> `weeklies_create_nonexisting`|
|`search_notes()`| live grep for word under cursor in all notes (search in notes), via Telescope |`insert_after_inserting` <br /> `close_after_yanking` <br /> `default_text`|
|`insert_link()` | select a note by name, via Telescope, and place a `[[link]]` at the current cursor position <br />**note**:<ul><li>this function accepts a parameter `{i}`. If`true`, it will enter input mode by pressing the 'A' key. This is useful when being used in a simple`inoremap` key mapping like shown in [Bind it](#3-bind-it).</li><li>example: `insert_link({ i=true })`</li></ul> |`insert_after_inserting` <br /> `close_after_yanking` <br /> `subdirs_in_links`|
|`follow_link()`| take text between brackets (linked note) or of a tag and open a Telescope file finder with it: selects note to open (incl. preview) - with optional note creation for non-existing notes, honoring the configured template <br /> **note**:<ul><li>notes linked to with headings or paragraph IDs **will not be created automatically**. See below for link notation.</li></ul>|`insert_after_inserting` <br /> `close_after_yanking` <br /> `template_handling` <br /> `new_note_location` <br /> `follow_tag` <br /> `follow_creates_nonexisting` <br /> `show_link_counts` <br /> `only_sort_text`|
|`yank_notelink()`| yank a link to the current note, ready to paste | / |
|`show_calendar()`| opens up the calendar in a properly-sized vertical split at the very right |`vertical_resize`|
|`paste_img_and_link()` | pastes an image from the clipboard into a file under `image_subdir`and inserts a link to it at the current cursor position | / |
|`toggle_todo()` | turn a line into a `- [ ]` line, or toggle between `- [ ]`,`- [x]`, and`-`. <br />**note**:<ul><li>this function accepts a parameter`{i}`. If`true`, it will enter input mode by pressing the 'A' key. This is useful when being used in a simple`inoremap` key mapping like shown in [Bind it](#3-bind-it).</li><li>example: `toggle_todo({ i=true })`</li></ul>| / |
|`show_backlinks()` | opens a telescope search for notes that `[[link]]`back to the current note.|`insert_after_inserting` <br /> `close_after_yanking`|
|`find_friends()` | opens a telescope search for notes that also `[[link]]`to the link under the cursor.|`insert_after_inserting` <br /> `close_after_yanking` <br /> `subdirs_in_links`|
|`insert_img_link()` | opens a telescope search for all media (PDFs, images, videos (MP4, webm)) and places a markdown image link to the picked one at the cursor position.<br />**note**:<ul><li>if the `telescope-media-files.nvim` plugin is installed, **a preview of images / media files will be given** during the search.</li><li>this function accepts a parameter `{i}`. If`true`, it will enter input mode by pressing the 'A' key. This is useful for being able to continue to type after link insertion. See also: [Bind it](#3-bind-it).</li><li>example:`insert_link({ i=true })`</li></ul> |/|
|`preview_img()` | uses the `telescope-media-files.nvim` extension to preview the image / media file under the cursor of a markdown image link: `![](path/to/img.png)`. The cursor must be between`(the two parenthesis)`.<ul><li>**note**: this requires the`telescope-media-files.nvim` plugin to be installed. `browse_media()` : uses the `telescope-media-files.nvim` extension to preview the image / media file linked to under the cursor.</li><li>**note**: this requires the `telescope-media-files.nvim`plugin to be installed.|`insert_after_inserting` <br /> `close_after_yanking`|
|`setup(opts)`| used for configuring paths, file extension, etc. | Same as config options |
|`panel()`| brings up the command palette | |
|`show_tags()`| brings up the tag list. From there you can select a tag to search for tagged notes - or yank or insert the tag | |
|`rename_note()` | rename the current note and update the links pointing to it | |
