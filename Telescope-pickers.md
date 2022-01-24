When you are prompted with a telescope picker to select a note or media file,
the following mappings apply:

- <kbd>CTRL</kbd> + <kbd>i</kbd> : inserts a link to the selected note / image
  - the option `insert_after_inserting` defines if insert mode will be entered
    after the link is pasted into your current buffer
- <kbd>CTRL</kbd> + <kbd>y</kbd> : yanks a link to the selected note / image,
  ready for <kbd>p</kbd>asting
  - the option `close_after_yanking` defines whether the telescope window should
    be closed when the link has been yanked
- <kbd>RETURN / ENTER</kbd> : usually opens the selected note or performs the
  action defined by the called function
  - e.g. `insert_img_link()`'s action is to insert a link to the selected image.
