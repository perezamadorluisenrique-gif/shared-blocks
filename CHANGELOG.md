# Changelog

The release workflow uses the section named after the version being released
as the release description, so every version needs one. `npm version <x.y.z>`
renames the `Unreleased` heading below to that version.

## 0.6.2

- Settings: a last row in the list of other plugins opens my shop. This plugin stays free and has no paid version.

## 0.6.1

- Settings: a short "More plugins" row lists other free plugins by the same author.

## 0.6.0

- Interface available in 8 more languages (Simplified Chinese, Japanese, Korean, Spanish, German, French, Brazilian Portuguese and Russian), following Obsidian's language setting.

## 0.5.0

- **Blocks with fill-in values.** A shared block can contain `{{name}}` or `{{name|default}}`, and a reference fills them: `==ref:Note^greeting name=Ana role="team lead"==`. Missing values use the default, or show highlighted with a tooltip. Autocomplete adds `name=""` stubs, and renaming a note keeps the values.
- References without values and blocks without placeholders render exactly as before.

## 0.4.1

- Clears the directory review's type warnings: the TypeScript build now uses ES2019 and no Node typings, exactly as the review does. No change in behaviour.

## 0.4.0

- **Blocks render in Live Preview.** A reference on a line of its own now
  shows the rendered block while you edit, like an embed, and turns back into
  its `==ref:…==` text when you click it or move the cursor onto its line.
  Before, blocks only rendered in Reading view, which on mobile meant almost
  never.
- New command **Open the block referenced on this line**: jumps to the note
  that defines the block, with the cursor on its marker.

## 0.3.0

- **Autocomplete for references.** Typing `==ref:` suggests the notes that
  define blocks; after the `^` it suggests that note's blocks and closes the
  reference when you pick one.
- **Share selection as a block**: wraps the selected text in block markers
  after asking for a name (letters, digits, `_` and `-`), and copies a
  reference to it so it can be pasted straight into another note.
- **Insert reference to a block**: a searchable list of every block in the
  vault, with the start of each block's text, that inserts a reference.

## 0.2.3

- Renaming or moving a note that defines shared blocks now updates every
  `==ref:Old name^block==` that pointed at it, as Obsidian does for ordinary
  links. Before, every reference to it reported "Note not found" until it
  was edited by hand. References inside code blocks and inline code are
  left alone, and a notice says how many were updated.

## 0.2.2

- Both commands have an icon, so they show what they do instead of a
  question mark when added to the mobile toolbar.

## 0.2.1

- Blocks defined in a note with Windows line endings are found. A note saved
  by another editor, or checked out by git on Windows, keeps `\r\n` line
  endings, and every reference to a block in it reported the block as
  missing.
- Spaces or a tab left after `==share:name==` or `==/share==` no longer hide
  the block. They are invisible in the editor, so the block looked correct
  and still reported itself as missing.

## 0.2.0

- The two command IDs no longer repeat the plugin ID, which Obsidian adds
  itself. **If you had assigned a hotkey to either command you will need to
  assign it again.**
- Replaced the `builtin-modules` build dependency with Node's own
  `module.builtinModules`. The plugin itself is unaffected.
- Added linting and a CI workflow to the build, and release assets now carry a
  GitHub build provenance attestation.

## 0.1.0

First release.

Write a block once, between `==share:name==` and `==/share==`, and reference it
anywhere in the vault with `ref:Note name^name` in a code block. Edit the
source and every reference on screen re-renders as you type.

Block names accept accented and non-Latin characters. Nothing leaves the
vault, and no note is read until a reference asks for it.
