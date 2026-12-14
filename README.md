# Ginkgo

A local-first journal, with optional Dropbox sync.

## Templates

A template is starter text for a new entry: an intention line, a fixed set of questions or a daily prompt. Your entry's header (date, location, weather, mood and title) still fills in on its own above the template.

**Using templates**
- **＋** creates an entry from your default template, or a blank entry if you haven't set one.
- **▾** next to ＋ lets you choose a template (or **blank**) for this one entry.
- **Tap a template name** under the title of an empty entry to fill it in. The row of names disappears once you start writing.
- **Type `/`** at the start of an empty line to pick a template anywhere in an entry. Keep typing to filter (`/mor` → Morning), then tap it or press Enter. Esc dismisses it. A slash mid-sentence ("and/or") never triggers it.
- **☰ → insert template** does the same from the menu, at your cursor. If the cursor is in the header, it goes at the end of the entry instead.
- After inserting, the cursor lands right after the template's first label (like `**Intention:** `), ready to type.

**Managing templates**
Go to **☰ → templates** to add, edit, rename or delete templates, and to check **use for ＋ (default)** on the one ＋ should use. Uncheck it to make ＋ blank again. Templates are plain markdown, and they sync through Dropbox like your entries.

**Placeholders**

| Write this | You get |
|---|---|
| `{{weekday}}` | Thursday |
| `{{date}}` | November 12, 2026 |
| `{{prompt}}` | A random question from your prompt list |

Placeholders use the entry's own date, so inserting a template into an older entry gives that day's weekday.

**Fixed vs. rotating questions**
- Questions you want every day: type them straight into the template.
- Questions you want to rotate: put them in your prompt list (one per line, under **☰ → templates**) and use `{{prompt}}` in the template. Each `{{prompt}}` picks a different question, and recent ones won't repeat until the list runs out.

```
**Intention:** 

1. What am I grateful for today?
2. What's one thing I want to finish?
3. {{prompt}}
```

**Good to know**
- The entry list's preview skips template lines you haven't filled in, so it shows what you actually wrote.
- Deleting or editing a template never changes entries already made from it.
- Templates are included in **export all (.zip)**, the daily Dropbox backups and the decrypted export, as `ginkgo-templates.json`. Restoring a backup brings them back, unless the templates on your device are newer.
- Templates sync as one file (`.ginkgo-templates.json`) in your Ginkgo Dropbox folder, encrypted if sync encryption is on. If two devices edit templates before syncing, the most recent edit wins.

## Photos

- **📷** attaches a photo from your device. The first one becomes the entry's photo, shown above the title. After that, each one goes in at your cursor.
- **Drag a photo in** to make it the entry's photo. Drop an image file from your file manager, or an image straight from a web page, anywhere on Ginkgo. If the entry already has a photo, the new one replaces it (undo brings the old one back).
- **Hold Alt (Option on Mac) while you drop** to add the photo inside the entry instead. In write mode it goes on its own line, below the line you drop it on. In the formatted view it goes at your cursor. (If the entry has no photo yet, the first one still becomes the entry's photo.)
- Some websites won't let their images be copied this way. Ginkgo tells you when that happens: save the image first, then drag the file in.
- Photos are resized to 1600 px and stored inside the entry, so they sync and export with it.

## Spellcheck and the word menu

One menu covers spelling, definitions and synonyms.

**Opening it**
- **Double-click any word.**
- **Click a word with a wavy red underline** (a misspelling).
- **Ctrl+;** (**Cmd+;** on Mac) opens it for the next misspelled word from your cursor.
- Arrow keys and Enter pick an item. Esc, or any other key, closes it.

**What it shows**
- **Misspelled word:** up to five suggestions, **add to dictionary** and **ignore**. If the same misspelling appears more than once, each suggestion has an **all** button that fixes every one at once, keeping each one's capital letters.
- **Correctly spelled word:** how many times it appears in the entry, **define** and **synonyms**.

**Good to know**
- Spellcheck works offline and nothing leaves your device. Define and synonyms look words up online.
- **add to dictionary** remembers a word (a name, a place, a brand) on this device. **ignore** skips it until you reload.
- The word you're typing isn't flagged until you move past it. Links, code and other markdown syntax aren't checked.
- Counts are whole words with capitalisation ignored: "week's" counts toward "week", and "don't" counts as itself.
- Turn spellcheck off under **settings → spellcheck**. Double-click still opens define and synonyms.

The word list (`spell-words.txt`) is the Hunspell US English dictionary plus common modern words. It downloads once (about 300 KB).
