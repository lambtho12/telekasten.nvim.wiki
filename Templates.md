- [On-the-fly note creation](Templates#on-the-fly-note-creation)
- [Template notes](Templates#template-notes)
- [Template variables](Templates#template-variables)

---

## On-the-fly note creation

The functions `goto_today`, `goto_thisweek`, `find_daily_notes`,
`find_weekly_notes`, and `follow_link` can create non-existing notes.

This allows you to 'go to today' without having to create today's note
beforehand. Likewise, when you just type `[[some link]]` and then call
`follow_link()`, the 'some link' note can be generated on-the-fly.

The following table shows what action creates what kind of non-existing note:

| Command | Config option | Note created |
| --- | --- | --- |
| `goto_today()` | `dailies_create_nonexisting` | today's daily note |
| <kbd>Enter</kbd> on a day in the calendar | `dailies_create_nonexisting` | selected day's daily note |
| `find_daily_notes()` | `dailies_create_nonexisting` | today's daily note |
| `goto_thisweek()` | `weeklies_create_nonexisting` | this week's weekly note |
| `find_weekly_notes()` | `weeklies_create_nonexisting` | this week's weekly note |
| `follow_link()` | `follow_creates_nonexisting` | new note |
| `new_note()` | always true | new note |
| `new_templated_note()` | always true | new note |

If the associated option is `true`, non-existing notes will be created.

## Template notes

In order to customize even more the note creation process, new notes (or
daily/weekly) can be created following a specific template. The options
`template_new_note`, `template_new_daily`, and `template_new_weekly` are used to
specify the paths to template text files that are used for creating new notes
(see [[Configuration]]).

It is also possible to create more than one template for a given type of note.
In that case, you can call `create_new_templated_note()` to open a picker and
select the template to use.

## Template variables

Some specific substitutions are implemented in order to fill-in some data at the
correct place when a note is created from a template.

Currently, the following substitutions will be made during the creation of a new
note.

| Specifier in template | Expands to... | Example |
| --- | --- | --- |
| `{{title}}` | the title of the note | My new note |
| `{{date}}` | date in iso format | 2021-11-21 |
| `{{prevday}}` | previous day's date in iso format | 2021-11-20 |
| `{{nextday}}` | next day's date in iso format | 2021-11-22 |
| `{{hdate}}` | date in long format | Sunday, November 21st, 2021 |
| `{{rfc3339}}`     | date in RFC3339 format| 2021-11-21T14:30Z+01:00   |
| `{{week}}` | week of the year | 46 |
| `{{prevweek}}` | previous week of the year | 45 |
| `{{nextweek}}` | next week of the year | 47 |
| `{{isoweek}}` | week of the year in iso format | 2021-W46 |
| `{{isoprevweek}}` | previous week of the year in iso format | 2021-W45 |
| `{{isonextweek}}` | next week of the year in iso format| 2021-W47 |
| `{{year}}` | year | 2021 |
| `{{monday}}` | monday's date | 2021-11-16 |
| `{{tuesday}}` | tuesday's date | 2021-11-17 |
| `{{wednesday}}` | wednesday's date | 2021-11-18 |
| `{{thursday}}` | thursday's date | 2021-11-19 |
| `{{friday}}` | friday's date | 2021-11-20 |
| `{{saturday}}` | saturday's date | 2021-11-21 |
| `{{sunday}}` | sunday's date | 2021-11-22 |

Note: Sunday will be adjusted by the user's `calendar_monday` preference.

As an example, this is my template for new notes:

```markdown
---
title: {{title}}
date:  {{date}}
---
```

And I use this one for daily notes:

```markdown
---
title: {{hdate}}
---
```

And finally, the weekly notes:

```markdown
---
title: {{year}}-W{{week}}
date:  {{hdate}}
---

# Review Week {{week}} / {{year}}

---

## Highlights
- **this**!
- that!

## Monday     .........  [[{{monday}}]]
## Tuesday    .........  [[{{tuesday}}]]
## Wednesday  .........  [[{{wednesday}}]]
## Thursday   .........  [[{{thursday}}]]
## Friday     .........  [[{{friday}}]]
## Saturday   .........  [[{{saturday}}]]
## Sunday     .........  [[{{sunday}}]]
```
