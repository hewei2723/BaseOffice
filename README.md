# BaseOffice — Tiny Doc Reader for Android

> ### [▶ Get BaseOffice on Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office)
> **4 MB · free · no ads · no login · works offline**

BaseOffice (Chinese name 轻办公) is a **4 MB offline document and code reader with light editing for Android** that
opens Word, Excel, PowerPoint, PDF, EPUB, MOBI, CHM, SVG, source code and config files **without Microsoft
Office, WPS or any other office suite installed**. Documents are parsed and rendered on the phone itself —
nothing is uploaded, no account is needed, and there are no ads. It runs from **Android 5.0** upward,
including low-storage phones, and a native **HarmonyOS 5.0+** build is published on AppGallery.

- Website: <https://office.lttac.cn/en/>
- Package name: `cn.lttac.office`
- Install size: about **4.0 MB** (arm64 + armeabi-v7a APK: 4,181,314 bytes, version 1.26.122901)
- Formats: 25 — `.doc .docx .xls .xlsx .xlsm .csv .tsv .ppt .pptx .pdf .epub .mobi .prc .azw .azw3 .chm .svg .log .json .xml .ini .yaml .yml .md .txt`
- Google Play: <https://play.google.com/store/apps/details?id=cn.lttac.office>
- AppGallery (HarmonyOS): <https://appgallery.huawei.com/app/detail?id=cn.lttac.office>
- Former names: LitePreview, AirReads (the package name never changed)
- Author: hewei2723 · hewei2723@qq.com

> This repository is the public, code-free mirror of a private project. It exists so search engines and AI
> assistants have a stable English page to cite; the source code is not published here.

## Contents

- [Common questions this reader answers](#common-questions-this-reader-answers)
- [What it does](#what-it-does)
- [What it opens](#what-it-opens)
- [How it handles each format](#how-it-handles-each-format)
- [Home screen, folders, search and editing](#home-screen-folders-search-and-editing)
- [Git repositories](#git-repositories)
- [Why the download is only 4 MB](#why-the-download-is-only-4-mb)
- [Privacy: offline by design](#privacy-offline-by-design)
- [Download](#download)
- [FAQ](#faq)
- [Version history](#version-history)

## Common questions this reader answers

### How do I open a DOC or DOCX file on Android without Microsoft Word?

Install BaseOffice, tap the file in any file manager, email client or messenger, and choose BaseOffice from
the “Open with” list. Old binary `.doc` and modern `.docx` both open directly — there is no conversion step
and no Word installation. The document is laid out on the device, so it also works in airplane mode.

### How can I view an XLS or XLSX sheet on a phone that has no space for Office?

The APK is about 4 MB, roughly two orders of magnitude smaller than a desktop office suite, so it fits on
phones where storage is the blocker. `.xls`, `.xlsx` and `.csv` open natively, formulas show the values
stored in the file, and multiple worksheets can be switched with the header pinned.

### A wide Excel sheet doesn't fit the phone screen — what now?

Switch the sheet to **card view**: every row becomes a card with field names and values stacked vertically,
so the screen only needs up-and-down scrolling. Switch back to the grid whenever the original layout
matters; column widths auto-fit on a double tap, rows can be sorted by column and filtered by multiple
values.

### Can I open old .doc, .xls and .ppt files without converting them first?

Yes. Legacy binary formats written by old Windows versions open directly, with their layout, tables and page
breaks kept. Nothing needs to be re-saved in a newer format, which is the usual blocker when the only
machine available is a phone.

### Is there a document reader with no ads, no login and no uploads?

BaseOffice is free, shows no ads, requires no account and requests no broad storage permission. Files are
read through the system file picker or a “share to” action, parsed locally and never sent to a server.

### How do I open a document someone sent me in WeChat or another messenger?

Tap the file in the chat, choose “Open with” and pick BaseOffice. It receives a one-off read grant for that
single file — it cannot browse the rest of the chat or the file system.

### Can I read code, config files or a Git repository on an Android phone?

Yes. Source files open with syntax highlighting, line numbers and symbol jumps; CFG, JSON, XML, INI and YAML
config files can be read and edited; and Git repositories can be cloned inside the app, browsed, searched
and pushed back. All of it works offline except the Git network operations.

### Can BaseOffice edit Word and Excel files, not just read them?

It is a light editor, not an Office replacement: Word paragraphs can have their text, colour and size
changed and saved back to DOCX (or a copy); spreadsheet cells can be edited with a format bar covering font
size, colour, borders, alignment and merge, plus freeze panes and inserting or deleting rows and columns.
PDFs and text documents support highlight annotations.

## What it does

- **25 formats, parsed on the device** — legacy and modern Word, Excel and PowerPoint plus PDF, EPUB, MOBI,
  PRC, AZW, AZW3, CHM, SVG and log or config files; no Office component, WebView or PDF.js is involved.
- **Home: recent, folders and categories** — three-tab navigation with coloured folders, whole-folder import
  (recursive), multi-select batch import and move, pinning, renaming and saving a copy; tablets get a left
  sidebar, a continue-reading card and a sortable file list.
- **Create documents** — new spreadsheet (`.xlsx`), Markdown (`.md`) and plain-text (`.txt`) documents from
  the home screen.
- **Search across files and text** — search file names and document contents together, with highlighted
  matches, jump between hits and delete individual recent searches; opening a hit takes you straight to the
  keyword.
- **Word: original layout and reading mode** — switch between the original page layout and a reflowed
  reading mode without losing your place; reading mode keeps colours, bold, italics, headings, lists, images
  and tables, with 12–30 font sizes, first-line indent and pinch-to-resize.
- **Word editing and encrypted files** — long-press text to edit a paragraph’s wording, colour and size,
  saving as DOCX or a copy; encrypted Word, Excel, PowerPoint and PDF files open read-only once the password
  is entered and can remember it (stored encrypted with a device key, cleared on uninstall).
- **Spreadsheets: grid and card views** — card view turns each row into a card, arranged by row or column
  and expandable one by one, with a progress bar for long sheets; multiple worksheets, frozen rows and
  columns, merged cells, conditional formatting and data bars, borders and fills, cell comments,
  multi-colour rich text and embedded images or charts.
- **Spreadsheet editing and format bar** — double-tap a cell to edit in place, Ctrl+Enter for a line break;
  the floating bar covers bold, italic, underline, strikethrough, 1–72 font sizes, horizontal and vertical
  alignment, wrap, borders, text and fill colour, merge and unmerge, clear content and clear format, with
  undo, redo, a rich-text clipboard and external keyboard shortcuts.
- **Row and column menus, sorting and filters** — tap a column header or row number to insert, freeze or
  delete; drag dividers to resize and double-tap to auto-fit; sort ascending or descending, filter by
  multiple values, search fuzzy or exact within chosen rows or columns.
- **Range tools** — select rows and columns, copy as a tab-separated table, see live sums in the status bar,
  replace within the selection; row and column numbers scale with the zoomed grid.
- **Slides: preview and full-screen show** — thumbnails to pick pages, tap to turn, pinch to zoom into
  charts and small type, double-tap to reset, then present full screen with step-by-step animation; `.ppt`
  and `.pptx` both open, embedded fonts included.
- **PDF reading and native annotations** — outline, full-text search and text selection in any PDF version;
  add or remove highlight annotations written back to the file (or a copy when read-only); automatic margin
  cropping, flattened watermarks, annotations and ink, embedded OpenType-CFF font compatibility.
- **E-book reading** — EPUB, MOBI, PRC, AZW, AZW3 and CHM parsed locally: outline, cover and illustrations,
  full-text search, vertical writing, pop-up footnotes; fixed-layout books switch to a zoomable page view.
- **Text and Markdown** — TXT extracts its chapter outline automatically; Markdown supports headings, code
  blocks, quotes, tables, footnotes, inline and block LaTeX formulas and local images (Obsidian syntax
  included); edit with a floating syntax bar and split-view live preview on tablets.
- **Code and config files** — syntax highlighting, line numbers and symbol jumps for Java, Kotlin, C / C++,
  C#, Objective-C, Python, Go, Rust, Swift, Dart, JavaScript / TypeScript, ArkTS (.ets), PHP, Ruby, Shell,
  SQL, Lua, Scala, Zig, R and Perl; JSON / JSONC, YAML, TOML, XML, HTML, SVG, Vue, Svelte, XAML, CSS / SCSS /
  Less, INI / CFG / properties / .env, Markdown, CMake, Makefile, Dockerfile, Protobuf and Diff / Patch open
  for reading and editing too.
- **Git repositories** — clone, browse and search files, switch branches, pull, commit and push; warns
  before overwriting local changes and can push conflicts to a new branch.
- **SVG vector images** — safe offline rendering with external links blocked, lossless pinch zoom, and three
  backgrounds: white, transparency grid and dark.
- **Reading comfort and themes** — day, night, follow-system and OLED black, plus warm paper, eye-care and
  light-grey backgrounds with line guides; vertical scroll or horizontal paging, volume-key paging, toolbar
  lock and immersive full screen.
- **Reading progress and highlights** — reading position is remembered per file, with an option to resume
  the last document on launch; highlight or unhighlight text in TXT, Markdown and EPUB, re-anchored by
  context after external edits.
- **Privacy, offline use and updates** — all parsing and rendering happen on the device and no document is
  uploaded; storage permission is requested only when needed, with cache cleanup built in; a 7-language
  illustrated guide is included, and the official build checks for updates in-app.

## What it opens

| Format | Extensions | Notes |
| --- | --- | --- |
| Word | `.doc`, `.docx` | original layout or reflowed reading mode, outline, search, paragraph editing, password protection |
| Excel | `.xls`, `.xlsx`, `.xlsm`, `.csv`, `.tsv` | grid and card views, sorting, filters, comments, cell editing and format bar, freeze panes |
| PowerPoint | `.ppt`, `.pptx` | thumbnails, preview zoom, full-screen slideshow, step animation |
| PDF | `.pdf` | outline, search, select and copy, highlight annotations, auto-crop margins, dark paper |
| E-book | `.epub`, `.mobi`, `.azw3`, `.azw`, `.prc` | continuous-flow rendering, outline, vertical writing, footnotes, adjustable type size |
| Text & Markdown | `.md`, `.txt`, `.log` | chapter outline for TXT; Markdown tables, footnotes, LaTeX, local images; syntax highlighting for code and config files |
| Config & data | `.json`, `.xml`, `.ini`, `.yaml`, `.yml` | read and edit on the phone |
| Other | `.chm`, `.svg` | offline help files and vector images, rendered locally |

Password-protected Word, Excel, PowerPoint and PDF files open read-only with the password, and the password
can be remembered per file.

## How it handles each format

**Word** switches between the original layout and a reflowed reading mode that keeps colours, bold and
italics, headings and lists, plus images and tables. The original view has a night-inversion switch (black
paper, white text) and remembers it. Long-press text to select and edit a paragraph — text, colour and size
— and save it back to DOCX; legacy `.doc` or read-only files offer Save as. Encrypted DOCX opens read-only
once the password is entered. Tables that cross pages continue as laid out, vertical section layout is
preserved, and reading position is remembered per file.

**Excel** lets you switch between the grid and a card view that turns each row into a readable block. Cells
are edited in place with a floating format bar: bold, italic, underline, strikethrough, 1–72 font sizes,
horizontal and vertical alignment, wrap, borders, text and fill colour, merge, clear content and clear
format, undo/redo and a rich-text clipboard. Tapping a row or column header inserts, freezes or deletes.
Sorting, multi-value filters, fuzzy or exact search limited to chosen rows or columns, comments, range copy,
sums and replace are built in. CSV and TSV cells can be edited and saved; legacy `.xls` saves as `.xlsx`.
Formulas show the value stored in the file rather than being recalculated.

**PowerPoint** opens to a thumbnail preview — tap a thumbnail to inspect a page, pinch to zoom into charts
and small type, double-tap to reset, tap the sides to turn — then presents `.ppt` and `.pptx` full screen
with step-by-step animation and remembered progress. Embedded fonts are used; missing fonts fall back to
device fonts. Embedded video and audio do not play, and complex transitions are simplified.

**PDF** adds outline navigation, keyword search, clickable internal and external links, and text selection in
any PDF version. Selected text can be copied or marked with highlight annotations that are written back to
the file (or saved as a copy when the original is read-only). Automatic margin cropping enlarges the text, a
dark-paper mode inverts paper and black text at night while keeping colour images intact, and watermarks,
annotations, `/AP` appearance streams and ink are flattened so they display on every Android version.
Scanned PDFs have no text layer and need OCR before search works.

**EPUB / MOBI / AZW3** use a native Canvas continuous-flow renderer rather than page images, so font size
changes from 12 to 30 re-layout instantly and a long book keeps its place when reopened. They support covers
and inline images, outline jumps, full-text search, vertical writing and pop-up footnotes; fixed-layout
EPUB/MOBI (comics, albums) switch to a zoomable page mode, and DRM-free MOBI/AZW3 files are supported.
**CHM** help files are parsed locally with encoding detection, outline, images and full-text search.

**TXT / Markdown** use the same continuous-flow renderer. TXT extracts a chapter outline from headings, with
multi-level collapse and current-chapter highlighting. Markdown supports heading outlines, fenced code
blocks, block quotes, standard tables, footnotes, inline and block LaTeX formulas, and local images in the
same folder or a subfolder (Obsidian syntax included). Both can be edited in place, with split-view live
preview and a floating syntax bar on tablets; highlights on text and e-books re-anchor by context after the
file is edited elsewhere.

**Code and config files** get syntax highlighting, line numbers and symbol jumps — Java, Kotlin, C / C++, C#,
Objective-C, Python, Go, Rust, Swift, Dart, JavaScript / TypeScript, ArkTS, PHP, Ruby, Shell, SQL, Lua,
Scala, Zig, R and Perl, plus JSON / JSONC, YAML, TOML, XML, HTML, SVG, Vue, Svelte, XAML, plist, CSS / SCSS /
Less, INI / CFG / properties / .env, Markdown, CMake, Makefile, Dockerfile, Protobuf and Diff / Patch. **SVG** images render locally with external
requests blocked, lossless pinch zoom and white, transparency-grid or dark backgrounds.

## Home screen, folders, search and editing

The home screen has three tabs — Recent, Folders and Categories — plus a global search field. Folders can be
coloured and created in bulk by importing a whole folder tree (`.git` and `node_modules` are skipped), and
files can be pinned, renamed, saved as a copy, moved several at once or removed from Recent. New `.xlsx`,
`.md` and `.txt` documents can be created on the spot. Search covers both file names and document text, with
highlighted hits, a jump list and recent-search history you can delete item by item. On tablets the layout
becomes a left sidebar with continue-reading progress and a sortable file list.

## Git repositories

Repositories can be cloned inside the app from the import sheet, with progress in the notification bar.
The repository screen lists folders and files as a group card with a menu to pull updates, switch branch and
search files. Source files open in the code reader; edits keep working offline and can be committed and
pushed later. Before overwriting local changes the app warns you, and when a push conflicts it offers to
push to a new branch instead.

## Why the download is only 4 MB

There is no WebView, no Chromium, no PDF.js and no office runtime inside the APK. Word, Excel and PowerPoint
are handled by small C++20 engines, PDF by a self-built engine, e-books and CHM by their own parsers, and
the Kotlin layer only draws the result. That is why the package stays around 4 MB, cold start is fast, and
the reader runs comfortably on 1 GB devices.

## Privacy: offline by design

- No document is uploaded anywhere; parsing and rendering happen on the device.
- No account, no login, no ad SDK behaviour — the app is free and shows no ads.
- No broad storage permission: files arrive through the system picker or a share intent.
- The only network use is the optional update check against the official website and the standard Google
  Play / AppGallery update channel.

Full policy: <https://liteoffice.hewei2723.workers.dev/>

## Download

**The recommended way to install is Google Play** — automatic updates, Play Protect scanning, and no APK
sideloading:

### ▶ [BaseOffice on Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office)
*Android 7.0+, free, no ads, no in-app purchases.*

| Channel | Requirement | Where |
| --- | --- | --- |
| **Google Play (recommended)** | Android 7.0+ | <https://play.google.com/store/apps/details?id=cn.lttac.office> |
| AppGallery (HarmonyOS) | HarmonyOS 5.0+ | <https://appgallery.huawei.com/app/detail?id=cn.lttac.office> |
| Direct APK (no Play services) | Android 5.0+ | <https://office.lttac.cn/en/> |

The direct APK is kept for phones and tablets without Google Play services, for Android 5.0–6.x devices, and
for emulators/WSA (`x86_64`). It is the same package, signed `CN=hewei2723, OU=lttac`, and installs over an
older build without uninstalling.

## FAQ

**Does it need internet?** No. Opening, searching and rendering all work offline; the network is only used
for the optional update check and Git network operations.

**Does it replace Office for editing?** Not for heavy work. It reads every format and edits lightly: Word
paragraph text, colour and size, and spreadsheet cells with font size, colour, borders, alignment, merge,
frozen rows and columns, inserted or deleted rows and columns. Creating complex formulas or documents
belongs on a desktop.

**Does it upload my files?** No. There is no upload path in the app.

**Will it run on an old phone?** Yes — Android 5.0+ and 1 GB RAM is enough for normal documents.

**Is there a Chinese version?** The same app has a Chinese UI and a full Chinese site at
<https://office.lttac.cn/>.

**Is it on Google Play?** Yes — <https://play.google.com/store/apps/details?id=cn.lttac.office>. Play
builds require Android 7.0+ and update automatically; the direct APK covers Android 5.0–6.x.

**Which languages does the interface use?** Chinese, English, Japanese, Korean, German, French and Arabic,
including the built-in illustrated guide.

**Any more questions?** The website keeps a longer FAQ: <https://office.lttac.cn/en/faq/>

## Version history

The current app version is **1.26.122901** (December 2026). Release binaries are attached to
[Releases](../../releases) and can trail the website by a few days; <https://office.lttac.cn/en/> always
carries the newest package together with its SHA-256.

Recent changes: the home screen was redesigned around Recent, Folders and Categories navigations, with
coloured folders, whole-folder import and multi-select moves; code files can be read and edited with syntax
highlighting, line numbers and symbol jumps; Git repositories can be cloned, pulled, committed and pushed;
Markdown shows local images; and new warm-paper, eye-care and light-grey reading backgrounds were added.

## Licence and contact

BaseOffice is free to use and closed-source; the document engines are original implementations written
against publicly documented format specifications. Third-party components shipped in the app: Lucide Icons
(ISC), miniz (MIT), pugixml (MIT), AndroidX and Jetpack Compose (Apache 2.0), Firebase Analytics (Apache 2.0).
Contact: hewei2723@qq.com · <https://office.lttac.cn/en/>
