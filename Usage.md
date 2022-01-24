
# Telescope pickers

When you are prompted with a telescope picker to select a note or media file, the following mappings apply:

- <kbd>CTRL</kbd> + <kbd>i</kbd> : inserts a link to the selected note / image
  - the option `insert_after_inserting` defines if insert mode will be entered after the link is pasted into your
    current buffer
- <kbd>CTRL</kbd> + <kbd>y</kbd> : yanks a link to the selected note / image, ready for <kbd>p</kbd>asting
  - the option `close_after_yanking` defines whether the telescope window should be closed when the link has been
    yanked
- <kbd>RETURN / ENTER</kbd> : usually opens the selected note or performs the action defined by the called function
  - e.g. `insert_img_link()`'s action is to insert a link to the selected image.

# Using the calendar

When invoking `show_calendar()`, a calendar showing the previous, current, and next month is shown at the right side of
vim.

- days that have a daily note associated with them are marked with a + sign and a different color
- pressing enter on a day will open up a telescope finder with the associated daily note selected and previewed. The
  daily note will be created if it doesn't exist. If you choose to not open the note, you will return to the calender so
  you can preview other notes.

If you want to see a big calendar showing the current month that fills your entire window, you can issue the following
command in vim:

```vim
:CalendarT
```
