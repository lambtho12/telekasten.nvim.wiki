- [[Basic key mappings|Mappings#basic-key-mappings]]
- [[Telescope pickers|Mappings#telescope-pickers-key-mappings]]
- [[Advanced|Mappings#advanced-key-mappings]]

---

## Basic key mappings

To facilitate the interaction with Telekasten, it is highly encouraged to set up
some key bindings for the most used functions.

Here is a proposal for such mappings (using the mnemotechnic key `z` for
`Zettel`):

```vim
" On hesitation, bring up the command panel
nnoremap <leader>z :lua require('telekasten').panel()<CR>

" Function mappings
nnoremap <leader>zf :lua require('telekasten').find_notes()<CR>
nnoremap <leader>zd :lua require('telekasten').find_daily_notes()<CR>
nnoremap <leader>zg :lua require('telekasten').search_notes()<CR>
nnoremap <leader>zz :lua require('telekasten').follow_link()<CR>
nnoremap <leader>zT :lua require('telekasten').goto_today()<CR>
nnoremap <leader>zW :lua require('telekasten').goto_thisweek()<CR>
nnoremap <leader>zw :lua require('telekasten').find_weekly_notes()<CR>
nnoremap <leader>zn :lua require('telekasten').new_note()<CR>
nnoremap <leader>zN :lua require('telekasten').new_templated_note()<CR>
nnoremap <leader>zy :lua require('telekasten').yank_notelink()<CR>
nnoremap <leader>zc :lua require('telekasten').show_calendar()<CR>
nnoremap <leader>zC :CalendarT<CR>
nnoremap <leader>zi :lua require('telekasten').paste_img_and_link()<CR>
nnoremap <leader>zt :lua require('telekasten').toggle_todo()<CR>
nnoremap <leader>zb :lua require('telekasten').show_backlinks()<CR>
nnoremap <leader>zF :lua require('telekasten').find_friends()<CR>
nnoremap <leader>zI :lua require('telekasten').insert_img_link({ i=true })<CR>
nnoremap <leader>zp :lua require('telekasten').preview_img()<CR>
nnoremap <leader>zm :lua require('telekasten').browse_media()<CR>
nnoremap <leader>za :lua require('telekasten').show_tags()<CR>
nnoremap <leader># :lua require('telekasten').show_tags()<CR>
nnoremap <leader>zr :lua require('telekasten').rename_note()<CR>

" we could define [[ in **insert mode** to call insert link
" inoremap [[ <cmd>:lua require('telekasten').insert_link()<CR>
" alternatively: leader [
inoremap <leader>[ <cmd>:lua require('telekasten').insert_link({ i=true })<CR>
inoremap <leader>zt <cmd>:lua require('telekasten').toggle_todo({ i=true })<CR>
inoremap <leader># <cmd>:lua require('telekasten').show_tags({i = true})<CR>
```

<details>
  <summary>Or alternatively, if you have your configuration in `lua`:</summary>

  ```lua
  -- Mapping helper
  local function map(mode, lhs, rhs, opts)
    local options = { noremap = true }
    if opts then
    options = vim.tbl_extend("force", options, opts)
    end
    vim.api.nvim_set_keymap(mode, lhs, rhs, options)
  end

  -- On hesitation, bring up the command panel
  map("n,"<leader>z", ":lua require('telekasten').panel()<CR>")

  -- Function mappings
  map("n", "<leader>zf", ":lua require('telekasten').find_notes()<CR>")
  map("n", "<leader>zd", ":lua require('telekasten').find_daily_notes()<CR>")
  map("n", "<leader>zg", ":lua require('telekasten').search_notes()<CR>")
  map("n", "<leader>zz", ":lua require('telekasten').follow_link()<CR>")
  map("n", "<leader>zT", ":lua require('telekasten').goto_today()<CR>")
  map("n", "<leader>zW", ":lua require('telekasten').goto_thisweek()<CR>")
  map("n", "<leader>zw", ":lua require('telekasten').find_weekly_notes()<CR>")
  map("n", "<leader>zn", ":lua require('telekasten').new_note()<CR>")
  map("n", "<leader>zN", ":lua require('telekasten').new_templated_note()<CR>")
  map("n", "<leader>zy", ":lua require('telekasten').yank_notelink()<CR>")
  map("n", "<leader>zc", ":lua require('telekasten').show_calendar()<CR>")
  map("n", "<leader>zC", ":CalendarT<CR>")
  map("n", "<leader>zi", ":lua require('telekasten').paste_img_and_link()<CR>")
  map("n", "<leader>zt", ":lua require('telekasten').toggle_todo()<CR>")
  map("n", "<leader>zb", ":lua require('telekasten').show_backlinks()<CR>")
  map("n", "<leader>zF", ":lua require('telekasten').find_friends()<CR>")
  map("n", "<leader>zI", ":lua require('telekasten').insert_img_link({ i=true })<CR>")
  map("n", "<leader>zp", ":lua require('telekasten').preview_img()<CR>")
  map("n", "<leader>zm", ":lua require('telekasten').browse_media()<CR>")
  map("n", "<leader>za", ":lua require('telekasten').show_tags()<CR>")
  map("n", "<leader>#", ":lua require('telekasten').show_tags()<CR>")
  map("n", "<leader>zr", ":lua require('telekasten').rename_note()<CR>")

  -- we could define [[ in **insert mode** to call insert link
  -- inoremap [[ <cmd>:lua require('telekasten').insert_link()<CR>
  -- alternatively: leader [
  map("i", "<leader>[", "<cmd>:lua require('telekasten').insert_link({ i=true })<CR>")
  map("i", "<leader>zt", "<cmd>:lua require('telekasten').toggle_todo({ i=true })<CR>")
  map("i", "<leader>#", "<cmd>:lua require('telekasten').show_tags({i = true})<CR>")
  ```

</details>

## Telescope pickers key mappings

The different Telescope pickers come with some custom mappings

- <kbd>RETURN / ENTER</kbd> : usually opens the selected note or performs the action defined by the called function
  - e.g. `insert_img_link()`'s action is to insert a link to the selected image.
- <kbd>CTRL</kbd> + <kbd>i</kbd> : inserts a link to the selected note / image
  - the option `insert_after_inserting` defines if insert mode will be entered after the link is pasted into your
    current buffer
- <kbd>CTRL</kbd> + <kbd>y</kbd> : yanks a link to the selected note / image, ready for <kbd>p</kbd>pasting
  - the option `close_after_yanking` defines whether the telescope window should be closed when the link has been
    yanked

## Advanced key mappings

Most of Telekasten functions accept some arguments to customize the search even
more. Taking advantage of that allows us to define mappings for very granular
searches, such as searching for a specific tag by the press of a single mapping
for instance:

```vim
" Find notes with #urgent
nnoremap <leader>zU :lua require('telekasten').follow_link({follow_tag="#urgent"})<CR>
```

<details>
  <summary>Or alternatively, if you have your configuration in `lua`:</summary>

  ```lua
  -- Find notes with #urgent
  map("n", "<leader>zU", ":lua require('telekasten').follow_link({follow_tag="#urgent"})<CR>")
  ```

</details>

See the [Commands](https://github.com/renerocksai/telekasten.nvim/wiki/commands)
page for more information regarding the available options for each command.
