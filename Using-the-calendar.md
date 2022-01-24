Telekasten works really well alongside [calendar-vim](https://github.com/renerocksai/calendar-vim).

When invoking `show_calendar()`, a calendar showing the previous, current, and
next month is shown at the right side of vim.

- days that have a daily note associated with them are marked with a + sign and
  a different color
- pressing enter on a day will open up a telescope finder with the associated
  daily note selected and previewed. The daily note will be created if it
  doesn't exist. If you choose to not open the note, you will return to the
  calender so you can preview other notes.

If you want to see a big calendar showing the current month that fills your
entire window, you can issue the following command in vim:

```vim
:CalendarT
```

You can also create directly a new daily note form the calendar by simply
pressing <kbd>Enter</kbd> on a given day.
