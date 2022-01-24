## Telekasten commands

You can use the plugin either by executing the `:Telekasten <sub-command>`
command or by calling one of its [[Lua functions|Lua-functions]] that implement
the _sub-commands_. Which method you use is up to you. Note that you cannot pass
arguments to the Telekasten command, but you can add arguments to some of the
lua functions.

The following sub-commands are defined; check their corresponding
[[Lua functions|Lua-functions]] for a more detailed description.

| Sub-command | Use |
|-------------|-----|
|`panel` | Brings up the command palette|
|`find_notes` | Find notes by title (filename)|
|`show_tags` | Search through all tags|
|`find_daily_notes` | Find daily notes by title (date)|
|`search_notes` | Search (grep) in all notes|
|`insert_link` | Insert a link to a note|
|`follow_link` | Follow the link under the cursor|
|`goto_today` | Open today's daily note|
|`new_note` | Create a new note, prompts for title|
|`goto_thisweek` | Open this week's weekly note|
|`find_weekly_notes` | Find weekly notes by title (calendar week)|
|`yank_notelink` | Yank a link to the currently open note|
|`new_templated_note` | create a new note by template, prompts for title and template|
|`show_calendar` | Show the calendar|
|`paste_img_and_link` | Paste an image from the clipboard into a file and inserts a link to it|
|`toggle_todo` | Toggle `- [ ]` todo status of a line|
|`show_backlinks` | Show all notes linking to the current one|
|`find_friends` | Show all notes linking to the link under the cursor|
|`insert_img_link` | Browse images / media files and insert a link to the selected one|
|`preview_img` | preview image under the cursor|
|`browse_media` | Browse images / media files|
|`rename_note` | Rename current note and update the links pointing to it |

- `panel` : brings up the [command palette](#21-telekasten-command-palette)
- `find_notes` : Find notes by title (filename)
- `show_tags` : Search through all tags
- `find_daily_notes` : Find daily notes by title (date)
- `search_notes` : Search (grep) in all notes
- `insert_link` : Insert a link to a note
- `follow_link` : Follow the link under the cursor
- `goto_today` : Open today's daily note
- `new_note` : Create a new note, prompts for title
- `goto_thisweek` : Open this week's weekly note
- `find_weekly_notes` : Find weekly notes by title (calendar week)
- `yank_notelink` : Yank a link to the currently open note
- `new_templated_note` : create a new note by template, prompts for title and template
- `show_calendar` : Show the calendar
- `paste_img_and_link` : Paste an image from the clipboard into a file and inserts a link to it
- `toggle_todo` : Toggle `- [ ]` todo status of a line
- `show_backlinks` : Show all notes linking to the current one
- `find_friends` : Show all notes linking to the link under the cursor
- `insert_img_link` : Browse images / media files and insert a link to the selected one
- `preview_img` : preview image under the cursor
- `browse_media` : Browse images / media files
- `rename_note` : Rename current note and update the links pointing to it

The Telekasten command supports sub-command completion, in my case by pressing <kbd>TAB</kbd>.

### The command palette

With `:Telekasten panel` or `:lua require('telekasten').panel()` you can bring up the command palette, which is a
telescope search through all Telekasten commands.

This is super useful for your keyboard mappings: suppose all your telekasten mappings start with `<leader>z`. Like
in the following example:

```vim
nnoremap <leader>zf :lua require('telekasten').find_notes()<CR>
nnoremap <leader>zd :lua require('telekasten').find_daily_notes()<CR>
nnoremap <leader>zg :lua require('telekasten').search_notes()<CR>
nnoremap <leader>zz :lua require('telekasten').follow_link()<CR>
```

Then, simply bind `panel()` to `<leader>z`:

```vim
nnoremap <leader>zf :lua require('telekasten').find_notes()<CR>
nnoremap <leader>zd :lua require('telekasten').find_daily_notes()<CR>
nnoremap <leader>zg :lua require('telekasten').search_notes()<CR>
nnoremap <leader>zz :lua require('telekasten').follow_link()<CR>

" on hesitation, bring up the panel
nnoremap <leader>z :lua require('telekasten').panel()<CR>
```

The moment you hesitate after pressing `<leader>z` instead of pressing the
disambiguating second letter, Telekasten will make it easy for you and pop up a
panel. The command palette comes with two themes: `ivy` and `dropdown` (see
below). The preferred theme can be configured in [Telekasten
options](https://github.com/renerocksai/telekasten.nvim/wiki/introduction#configuration)
with:
`command_palette_theme = 'ivy'  -- or 'dropdown'`.

 `command_palette_theme = 'ivy'`         |  `command_palette_theme = 'dropdown'`
 ----------------------------------------|---------------------------------------
 ![](img/panel-ivy.png)                  |  ![](img/panel-popup.png)
