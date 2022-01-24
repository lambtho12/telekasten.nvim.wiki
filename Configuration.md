## Contents

- [A word of caution for non-Linux
  systems](Configuration#a-word-of-caution-for-non-linux-systems)
- [Telekasten base configuration](Configuration#Telekasten-base-configuration)
- [Options description](Configuration#options-description)
  - [General options](Configuration#general-options)
  - [Options related to the calendar
  support](Configuration#options-related-to-the-calendar-support)
- [Custom highlights](Configuration#custom-highlights)

---

## A word of caution for non-Linux systems

**Windows and macOS** users, please note: While this plugin works on Windows and
macOS, it was not specifically designed to support Windows well. See [OS
Subtleties](Misc#os-subtleties) for details about the potential issues with
Windows and MacOS.

## Telekasten base configuration

```lua
lua << END
local home = vim.fn.expand("~/zettelkasten")
-- NOTE for Windows users:
-- - don't use Windows
-- - try WSL2 on Windows and pretend you're on Linux
-- - if you **must** use Windows, use "/Users/myname/zettelkasten" instead of "~/zettelkasten"
-- - NEVER use "C:\Users\myname" style paths
require('telekasten').setup({
    home         = home,

    -- if true, telekasten will be enabled when opening a note within the configured home
    take_over_my_home = true,

    -- auto-set telekasten filetype: if false, the telekasten filetype will not be used
    --                               and thus the telekasten syntax will not be loaded either
    auto_set_filetype = true,

    -- dir names for special notes (absolute path or subdir name)
    dailies      = home .. '/' .. 'daily',
    weeklies     = home .. '/' .. 'weekly',
    templates    = home .. '/' .. 'templates',

    -- image (sub)dir for pasting
    -- dir name (absolute path or subdir name)
    -- or nil if pasted images shouldn't go into a special subdir
    image_subdir = "img",

    -- markdown file extension
    extension    = ".md",

    -- following a link to a non-existing note will create it
    follow_creates_nonexisting = true,
    dailies_create_nonexisting = true,
    weeklies_create_nonexisting = true,

    -- template for new notes (new_note, follow_link)
    -- set to `nil` or do not specify if you do not want a template
    template_new_note = home .. '/' .. 'templates/new_note.md',

    -- template for newly created daily notes (goto_today)
    -- set to `nil` or do not specify if you do not want a template
    template_new_daily = home .. '/' .. 'templates/daily.md',

    -- template for newly created weekly notes (goto_thisweek)
    -- set to `nil` or do not specify if you do not want a template
    template_new_weekly= home .. '/' .. 'templates/weekly.md',

    -- image link style
    -- wiki:     ![[image name]]
    -- markdown: ![](image_subdir/xxxxx.png)
    image_link_style = "markdown",

    -- integrate with calendar-vim
    plug_into_calendar = true,
    calendar_opts = {
        -- calendar week display mode: 1 .. 'WK01', 2 .. 'WK 1', 3 .. 'KW01', 4 .. 'KW 1', 5 .. '1'
        weeknm = 4,
        -- use monday as first day of week: 1 .. true, 0 .. false
        calendar_monday = 1,
        -- calendar mark: where to put mark for marked days: 'left', 'right', 'left-fit'
        calendar_mark = 'left-fit',
    },

    -- telescope actions behavior
    close_after_yanking = false,
    insert_after_inserting = true,

    -- tag notation: '#tag', ':tag:', 'yaml-bare'
    tag_notation = "#tag",

    -- command palette theme: dropdown (window) or ivy (bottom panel)
    command_palette_theme = "ivy",

    -- tag list theme:
    -- get_cursor: small tag list at cursor; ivy and dropdown like above
    show_tags_theme = "ivy",

    -- when linking to a note in subdir/, create a [[subdir/title]] link
    -- instead of a [[title only]] link
    subdirs_in_links = true,

    -- template_handling
    -- What to do when creating a new note via `new_note()` or `follow_link()`
    -- to a non-existing note
    -- - prefer_new_note: use `new_note` template
    -- - smart: if day or week is detected in title, use daily / weekly templates (default)
    -- - always_ask: always ask before creating a note
    template_handling = "smart",

    -- path handling:
    --   this applies to:
    --     - new_note()
    --     - new_templated_note()
    --     - follow_link() to non-existing note
    --
    --   it does NOT apply to:
    --     - goto_today()
    --     - goto_thisweek()
    --
    --   Valid options:
    --     - smart: put daily-looking notes in daily, weekly-looking ones in weekly,
    --              all other ones in home, except for notes/with/subdirs/in/title.
    --              (default)
    --
    --     - prefer_home: put all notes in home except for goto_today(), goto_thisweek()
    --                    except for notes with subdirs/in/title.
    --
    --     - same_as_current: put all new notes in the dir of the current note if
    --                        present or else in home
    --                        except for notes/with/subdirs/in/title.
    new_note_location = "smart",

    -- should all links be updated when a file is renamed
    rename_update_links = true,
})
END
```

## Options description

### General options

| Setting | Description | Default |
| --- | --- | --- |
| `home` | Path to your zettelkasten folder (folder with markdown files) <ul><li>Note for Windows users:<ul><li>don't use Windows</li><li>try WSL2 on Windows and pretend you're on Linux</li></ul></li><li>If you **must** use Windows:<ul><li>use `/Users/myname/zettelkasten` instead of `~/zettelkasten`</li><li>**NEVER** use `C:\Users\myname` style paths</li></ul></li></ul> | ~/zettelkasten |
| **`take_over_my_home`** | If set to `true`, telekasten will take over your home. <br /> Any notes from the configured `home` directory will receive a `set filetype=telekasten`, no matter if opened by telekasten or another way. | true |
| `dailies` | Path where your daily notes go | ~/zettelkasten/daily |
| `weeklies` | Path where your weekly notes go | ~/zettelkasten/weekly |
| `templates` | Path where your note templates go | ~/zettelkasten/templates |
| `image_subdir` | Sub-directory where pasted images should go <br /> set to nil if pasted images shouldn't go into a special subdir | img |
| `image_link_style` | Style of img links inserted when pasting images from clipboard <ul><li>`markdown` => `![](image_subdir/xxxxx.png)` </li><li>`wiki` => `![[image name]]` </li></ul> | markdown |
| `extension` | Filename extension of your note files | .md |
| `follow_creates_nonexisting` | Following a link to a non-existing note will create it | true |
| `dailies_create_nonexisting` | Following a link to a non-existing daily note will create it | true |
| `weekly_create_nonexisting` | Following a link to a non-existing weekly note will create it | true |
| `template_new_note` | Markdown template for new notes <br />_Set to `nil` if you want none_ | ~/zettelkasten/templates/new_note.md |
| `template_new_daily` | Markdown template for new daily notes <br />_Set to `nil` if you want none_| ~/zettelkasten/templates/daily.md |
| `template_new_weekly` | Markdown template for new weekly notes <br />_Set to `nil` if you want none_| ~/zettelkasten/templates/weekly.md |
| `plug_into_calendar` | Activate calendar support if true (needs calendar-vim plugin) | true |
| `calendar_opts` | Options for calendar, see [below](Configuration#options-related-to-the-calendar-support]) | see [below](Configuration#Options-related-to-the-calendar-support) |
| `close_after_yanking` | Close telescope preview after yanking via <kbd>ctrl</kbd><kbd>y</kbd>| false |
| `insert_after_inserting` | Enter insert mode after inserting a link from a telescope picker via <kbd>ctrl</kbd><kbd>i</kbd>| true |
| `tag_notation` | Tag style you want to use <ul><li>`#tag`</li><li>`:tag:`</li><li>`yaml-bare`</li></ul>| `#tag` |
| `command_palette_theme` | Theme (layout) of the command palette <ul><li>`ivy`: bottom panel overlay</li><li>`dropdown`: floating popup window</li></ul>| ivy |
| `show_tags_theme` | Theme (layout) for the tag list <ul><li>`ivy`: bottom panel overlay </li><li>`dropdown`: floating popup window </li><li>`get_cursor`: floating popup window at cursor location</li></ul>| ivy |
| `subdirs_in_links` | Include subdirs (if applicable) in generated (yanked, inserted) links| true |
| `auto_set_filetype` | If false (not recommended), the telekasten filetype will not be used and the telekasten syntax not be loaded; markdown files will get the markdown filetype. | default: `true` |
| `template_handling` | Strategy for telekasten to pick a template when a new note is created via `new_note()` or by `follow_link()` to a non-existing note <ul><li>`smart` (default): if day or week is detected in title, use daily / weekly templates, else the new note template</li><li>`prefer_new_note`: use the `new_note` template</li><li>`always_ask`: always ask which template to use (template picker)</li></ul> | smart |
| `new_note_location` | Path handling for `new_note()`, `new_templated_note()`, `follow_link()` to non-existing note <ul><li>`smart` (default): put daily-looking (date as title) into the daily folder, weekly-looking notes into the weekly folder, all other ones into the home folder, except for notes with `sub/folders` in the title. </li><li>`prefer_home`: put all notes in home folder except for `goto_today()` and `goto_thisweek()`, and notes with `sub/folders` in the title </li><li>`same_as_current`: put all new notes in the directory of the currently open note (where the cursor is) if present or else into the home folder, except for notes with `sub/folders/` in the title</li></ul>| smart |
  |`rename_update_links` | Automatically update links after renaming a note with `rename_note` | true |

### Options related to the calendar support

The calendar support has its own options, contained in `calendar_opts`:

| calendar setting | description | example |
| --- | --- | --- |
| `weeknm` | Calendar week display mode <ul><li> 1: 'WK01' </li><li> 2: 'WK 1' </li><li> 3: 'KW01' </li><li> 4: 'KW 1' </li><li> 5: '1'</li></ul> | 1
| `calendar_monday` | Use Monday as start of week if 1 | 1 |
| `calendar_mark` | Where to put marks to mark days with daily notes <ul><li>'left' : ugly </li><li>'left-fit' : mark to the left of the day</li><li>'right' : mark to the right of the day</li></ul>| 'left-fit' |

## Custom highlights

Telekasten.nvim allows you to color your `[[links]]` and `#tags` by providing
the following syntax groups:

- `tkLink` : the link title inside the brackets
- `tkBrackets` : the brackets surrounding the link title
- `tkHighlight` : ==highlighted== text (non-standard markdown)
- `tkTag` :  well, tags

`tkHighlight` has nothing to do with links but I added it anyway, since I like
highlighting text when taking notes 😄.

I also like the navigation buttons of the calendar to appear less prevalent, so
I also redefine the `CalNavi` class.

You can assign colors to the new syntax groups in your `init.vim`:

```vim
" just blue and gray links
hi tkLink ctermfg=Blue cterm=bold,underline guifg=blue gui=bold,underline
hi tkBrackets ctermfg=gray guifg=gray

" for gruvbox
hi tklink ctermfg=72 guifg=#689d6a cterm=bold,underline gui=bold,underline
hi tkBrackets ctermfg=gray guifg=gray

" real yellow
hi tkHighlight ctermbg=yellow ctermfg=darkred cterm=bold guibg=yellow guifg=darkred gui=bold
" gruvbox
"hi tkHighlight ctermbg=214 ctermfg=124 cterm=bold guibg=#fabd2f guifg=#9d0006 gui=bold

hi link CalNavi CalRuler
hi tkTagSep ctermfg=gray guifg=gray
hi tkTag ctermfg=175 guifg=#d3869B
```

<details>
  <summary>Or alternatively, if you have your configuration in `lua`:</summary>

  ```lua
  local cmd = vim.cmd

  -- just blue and gray links
  cmd("tkLink ctermfg=Blue cterm=bold,underline guifg=blue gui=bold,underline")
  cmd("tkBrackets ctermfg=gray guifg=gray")


  -- for gruvbox
  cmd("tklink ctermfg=72 guifg=#689d6a cterm=bold,underline gui=bold,underline")
  cmd("tkBrackets ctermfg=gray guifg=gray")

  -- real yellow
  cmd("tkHighlight ctermbg=yellow ctermfg=darkred cterm=bold guibg=yellow guifg=darkred gui=bold")
  -- gruvbox
  -- cmd("hi tkHighlight ctermbg=214 ctermfg=124 cterm=bold guibg=#fabd2f guifg=#9d0006 gui=bold")

  cmd("link CalNavi CalRuler")
  cmd("tkTagSep ctermfg=gray guifg=gray")
  cmd("tkTag ctermfg=175 guifg=#d3869B")
  ```

</details>
