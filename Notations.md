- [Link notation](Notations#link-notation)
  - [Heading links](Notations#heading-links)
  - [Paragraph links](Notations#paragraph-links)
- [Tag notation](Notations#tag-notation)

---

## Link notation

In its current version, Telekasten only supports `[[Wiki style]]` for links
between notes. The `[Mardkown link](mylink)` format is reserved for images and
outgoing links (urls, etc.)

Although only Wiki links are supported, Telekasten can recognize multiple
elements in these links.

```markdown
# Note links
- [[A cool title]]  ................. links to the note named 'A cool title'
- [[A cool title#Heading 27]]  ...... links to the heading 'Heading 27' within the note
                                      named 'A cool title'
- [[A cool title#^xxxxxxxx]]  ....... links to the paragraph with id ^xxxxxxxx within the note
                                      named 'A cool title'
- [[#Heading 27]]  .................. links to the heading 'Heading 27' within all notes
- [[#^xxxxxxxx]]  ................... links to the paragraph with id ^xxxxxxxx within all notes

## Optionally, notes can live in specific sub-directories
- [[some/subdirectory/A cool title]]  ................. links to note named 'A cool title'
                                                        in some/subdirectory
- [[some/subdirectory/A cool title#Heading 27]]  ...... links to the heading 'Heading 27' within
                                                        the note named 'A cool title'
                                                        in some/subdirectory
- [[some/subdirectory/A cool title#^xxxxxxxx]]  ....... links to the paragraph with
                                                        id ^xxxxxxxx within the note named
                                                        'A cool title' in some/subdirectory

# Media links
Use these for images, PDF files, videos. If telescope-media-files is installed, these can
be previewed.
- ![optional title](path/to/file) ... links to the file `path/to/file`
```

You can `follow_link()` all of the above, with the exception of media links,
which you can `preview_img()`.

### Heading links

Notes linked to with headings or paragraph IDs **will not be created
automatically**. Therefore, non-existing notes will be ignored and a global
search will be performed instead.

For now, such links should be created manually. You can edit existing links and
append headings, for example: From `[[The note]]` to `[[The note#Some heading or
subheading]]`.

Likewise, the `rename_note()` function will only change the filename of the
note and update this new fileanme in the links. If the headings were changed as
well, you will need to update them manually in all the links.

### Paragraph links

Regarding linking to paragraphs: The `^blockid` notation is supported by more
and more tools now. It works like this:

- at the end of a line / paragraph you want to link to, you put some block id
  marker in the form of `^block-id`.
- typically, block ids are tool-generated - but no one can stop you defining
  your own.
  - tool-generated block ids look like this: `^xAcSh-xxr`.
- instead of linking to a heading, you use the block id as heading: `[[Some
  note#^block-id]]`.
- instead of putting the block id at the end of a line, you can also make a line
  break and put it in the next line, like illustrated below.

  ```markdown
  Here we have a line or even a paragraph.
  We don't want to have a block id dangling
  at the end of a line. So instead, we just
  put it in the next one.
  ^xxxblkxx

  Here goes the next paragraph.
  ```

## Tag notation

Telekasten supports multiple tag notations.

1. `#tag`
2. `:tag:`
3. `yaml-bare`: bare tags in a tag collection in the yaml metadata:

  ```yaml
  ---
  title: My awesome note
  date: 2021-12-06
  tags: [ example, note-taking, foo, bar ]
  ---
  ```

**Tag syntax**: Spaces are not allowed in tags. So, to differentiate two or more
words in a tag, use one of the following formats:

- camelCase: `#noteTaking`
- PascalCase: `#NoteTaking`
- snake_case: `#note_taking`
- kebab-case: `#note-taking`

The only symbols allowed are:

- `_` : underscore
- `-` : dash
- `/` : forward slash

Numbers are allowed in tags, as long as a tag is not purely numeric. For
example, #1984 is not a valid tag, but `#y1984` is.

**Note**: For proper highlighting, the `auto_set_filetype` option is set to
`true` by default. This automatically switches the filetype of opened notes from
`markdown` to `telekasten`, and also registers the syntax with telescope
previewers for `.md` files.
