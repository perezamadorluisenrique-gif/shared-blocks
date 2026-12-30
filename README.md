# Shared Blocks

Write a paragraph once, use it in as many notes as you like, and edit it in one place.

[![Install free](https://raw.githubusercontent.com/perezamadorluisenrique-gif/shared-blocks/main/docs/install-free.svg)](https://obsidian.md/plugins?id=shared-blocks)

![A phone number is shared as a block, shown in a welcome letter and an invoice, and when it is edited in the handbook both notes show the new number](https://raw.githubusercontent.com/perezamadorluisenrique-gif/shared-blocks/main/docs/cover.gif)

**Start here:** select a paragraph and run **Share selection as a block**. Give it a name, then paste in any other note: the reference is already copied. You never type the markers yourself.

## Why not a normal embed?

- **It can have blanks.** Write `Hello {{name}}` once and each note fills in its own name. An embed always shows the same text.
- **Any piece of a note**, with a name you choose: two paragraphs, a list, half a section. No block ids to look up; the editor suggests your blocks as you type.
- **It follows you.** Rename or move the source note and every reference is updated.
- **Your text stays yours.** The paragraph is plain text in its own note, with no network access. If you ever remove the plugin it stays there, and the notes that used it show the reference as text.

Free and open source, on desktop and mobile.

By the same author: [35 more free plugins](https://perezamadorluisenrique-gif.github.io/catalog/) and [a small shop](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-top-shared-blocks).

## How it works

**Define a block** in any note, between two markers on lines of their own:

```markdown
==share:contact==
**Support:** support@example.com
Office hours: 9:00 – 17:00 CET
==/share==
```

The name accepts letters (accented and non-Latin included), digits, `_` and `-`.
A block with an empty body is ignored, so a half-written block reports itself as
missing instead of quietly rendering nothing.

**Reference it** from any other note:

```markdown
==ref:Company handbook^contact==
```

`Company handbook` is the note holding the definition — the same link text you
would put in `[[ ]]`, so a bare name, a subfolder path, or anything Obsidian can
resolve from the note you are writing in. `contact` is the block name.

The reference renders the block's markdown in place, styled as a quoted block,
in Reading view and in Live Preview alike. In Live Preview a reference on a line
of its own shows as the rendered block, the way an embed does, and turns back
into its `==ref:…==` text when you click it or move the cursor onto its line.
Edit the definition and every reference on screen updates, without reopening the
note.

![A note in Live Preview showing two shared blocks rendered in place, one nested inside the other](https://raw.githubusercontent.com/perezamadorluisenrique-gif/shared-blocks/main/docs/live-preview.png)

You rarely need to type a reference in full. After `==ref:` the editor
suggests the notes that define blocks; pick one and it suggests that note's
blocks, then closes the reference for you.

References can be nested: a shared block may itself contain a reference to
another one. A cycle is detected and reported in place rather than hanging.

### Blocks with fill-in values

A block can be a small template. Write `{{name}}` where a value goes, or
`{{name|default text}}` to give it a default:

```markdown
==share:greeting==
Hello {{name}}, welcome to the {{team|support}} team.
==/share==
```

A reference passes the values after the block name, as `key=value` pairs. Put
a value in double quotes when it has spaces, and write `\"` for a quote inside
it:

```markdown
==ref:Company handbook^greeting name=Ana team="customer success"==
```

This renders "Hello Ana, welcome to the customer success team." Leave `team`
out and it reads "support". A placeholder with no value and no default stays in
the text as `{{name}}`, highlighted, with the tooltip "No value for name".
Keys the block does not use are ignored, and if a key is repeated the last one
wins. Placeholders inside code spans and code blocks are left alone, so a
block can show `{{name}}` as an example.

References without values, and blocks without placeholders, render exactly as
before. When you pick a block from the autocomplete or the insert command, the
reference starts with an empty `name=""` for each placeholder, ready to fill
in; an empty value counts as not given, so the default applies. Renaming or
moving the note keeps the values in every reference.

## Commands

| Command | What it does |
|---|---|
| Share selection as a block | Wraps the selected text in `==share:…==` markers after asking for a name, and copies a reference to it, ready to paste into another note |
| Insert reference to a block | Searches every block in the vault by name, note or text, and inserts a reference to the one you pick |
| Open the block referenced on this line | Opens the note that defines the block, with the cursor on its `==share:…==` marker |
| Refresh all blocks | Rescans the whole vault and re-renders every reference on screen |
| Show cache stats | Reports how many blocks are currently cached |

You should not normally need the refresh command; it is there for when a block
goes stale after an edit made outside Obsidian.

## Performance

Opening a vault costs nothing: there is no scan at startup. A block is read the
first time a reference asks for one, and edits are coalesced rather than handled
per keystroke. The manual refresh scans in chunks, yielding between them, so a
large vault does not freeze the window.

## Limitations

- In Live Preview only a reference on a line of its own is rendered. One in
  the middle of a sentence renders in Reading view and stays as highlighted
  text while you edit.
- The markers use Obsidian's highlight syntax, so a block definition shows as a
  highlighted line in its source note.
- Blocks are matched by note path and block name. Renaming or moving a note
  rewrites every `==ref:…==` that pointed at it, the way Obsidian updates
  ordinary links; renaming a *block* means updating the references yourself.

## More plugins by Siulved54

Free, like this one:

- **[Section Numbering](https://obsidian.md/plugins?id=section-numbering)**: Number headings as an outline (1, 1.1, 1.2) and keep every link to them working when they renumber.
- **[Typography as You Type](https://obsidian.md/plugins?id=typography-as-you-type)**: Curly quotes, dashes and ellipses as you type, kept out of code and maths, with Backspace to take one back.
- **[Book Studio](https://obsidian.md/plugins?id=book-studio)**: Turn notes into a print-ready paperback PDF and an EPUB 3, entirely on your device.

[All 36 free plugins, with demos](https://perezamadorluisenrique-gif.github.io/catalog/)

### The shop

[![Visit the shop](https://raw.githubusercontent.com/perezamadorluisenrique-gif/shared-blocks/main/docs/shop.svg)](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-shared-blocks)

Shared Blocks is free and complete: it has no paid version. The shop sells optional extras for some of my other plugins, one payment each, no subscription. [Book Studio Pro](https://plugins.bolsterfy.com/plugins/book-studio-pro?ref=readme-shared-blocks) lays out a book ready to print, [Update Radar Pro](https://plugins.bolsterfy.com/plugins/update-radar-pro?ref=readme-shared-blocks) takes your plugins back to a day that worked, and there are ready-made vaults for [a book](https://plugins.bolsterfy.com/plugins/kdp-book-vault?ref=readme-shared-blocks) or [a thesis](https://plugins.bolsterfy.com/plugins/thesis-report-vault?ref=readme-shared-blocks).

The settings tab ends with a short version of this list. It is fixed text: it loads nothing and sends nothing.

Follow new plugins and updates on X: [@luenpereza](https://x.com/luenpereza)

## Languages

**Interface languages:** English, 简体中文, 日本語, 한국어, Español, Deutsch, Français, Português (Brasil) and Русский, following Obsidian's language setting. A translation that reads wrong? [Open an issue](https://github.com/perezamadorluisenrique-gif/shared-blocks/issues/new/choose) with the text and what it should say.

## Installing

In Obsidian, open Settings -> Community plugins -> Browse, search for Shared
Blocks, then install and enable it.

To install it by hand instead, copy `main.js`, `manifest.json` and
`styles.css` into `<vault>/.obsidian/plugins/shared-blocks/` and enable the plugin in
**Settings → Community plugins**.

## Development

```bash
npm install
npm run dev     # esbuild in watch mode
npm run build   # type-check, then a production bundle
npm test        # unit tests for the parsing and cache logic
```

Tests run on plain Node with no extra dependency — Node strips the types itself
from 22.18 onward, which is what `engines` asks for. They cover `src/blocks.ts`,
the pure half of the plugin: block parsing, reference parsing, cache keys, and
which blocks changed between two reads of a note. `main.ts` is the only file
that touches the vault, the metadata cache or the DOM.

## License

MIT. See [LICENSE](LICENSE).
