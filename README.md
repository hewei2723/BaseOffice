# BaseOffice

**English** · [简体中文](docs/README.zh-CN.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Deutsch](docs/README.de.md) · [Français](docs/README.fr.md) · [العربية](docs/README.ar.md)

[Website](https://office.lttac.cn/en/) · [Releases](https://github.com/hewei2723/BaseOffice/releases) · [Issues](https://github.com/hewei2723/BaseOffice/issues)

BaseOffice (轻办公) is a document reader and editor for Android and HarmonyOS. It opens Office documents, PDFs, e-books, Markdown and source code. The app renders files on your device, so you can read, search and highlight text offline. Editing tools cover Word paragraphs, spreadsheets, plain text and Markdown.

BaseOffice reads legacy Office files (DOC, XLS and PPT) directly and displays the original page, worksheet or slide layout. You can open these files without converting them or installing Microsoft Office or WPS Office.

This repository hosts release packages, release notes and the issue tracker. BaseOffice is free, closed-source and ad-free. Reading local files requires no account.

## Screenshots

| Home | File management | Excel |
| :---: | :---: | :---: |
| [![Recent documents on the BaseOffice home screen](media/appgallery/en/01-home.png)](media/appgallery/en/01-home.png) | [![Organizing files and folders in BaseOffice](media/appgallery/en/02-files.png)](media/appgallery/en/02-files.png) | [![An Excel worksheet with a hiking itinerary](media/appgallery/en/03-office.png)](media/appgallery/en/03-office.png) |

| E-books | Highlights and notes | Source code |
| :---: | :---: | :---: |
| [![Reading an illustrated EPUB book](media/appgallery/en/04-reading.png)](media/appgallery/en/04-reading.png) | [![Annotation options for selected text](media/appgallery/en/05-notes.png)](media/appgallery/en/05-notes.png) | [![Source code with syntax highlighting](media/appgallery/en/06-text.png)](media/appgallery/en/06-text.png) |

## Installation

| Platform | Minimum version | Download |
| --- | --- | --- |
| Android | Android 5.0 | [APK from the official website](https://office.lttac.cn/en/) |
| Android | Android 7.0 | [Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office) |
| HarmonyOS | HarmonyOS 5.0 | [Huawei AppGallery](https://appgallery.huawei.com/app/detail?id=cn.lttac.office) |

The Android package name is `cn.lttac.office`. The direct APK download is about 4 MB.

## Legacy Office compatibility

BaseOffice reads the formatting and layout data stored in each file, including text styles, image positions and table structure.

| Format | Original layout | Editing and saving |
| --- | --- | --- |
| Word (`.doc`) | Page view preserves paragraph styles, illustrations, tables and page breaks. | Save edited paragraphs in a new `.docx` file. |
| Excel (`.xls`) | Grid view preserves rows, columns, cell formatting and individual worksheets. | Save changes in a new `.xlsx` file. |
| PowerPoint (`.ppt`) | Each slide retains the relative positions of text and images. | Preview and slideshow only. |

In Word documents, the top toolbar switches between the original page layout and a reading mode that reflows text to fit the screen. In spreadsheets, card view pairs each column heading with its value for one record at a time. Switch back to the grid to compare rows.

## File formats and features

| Type | Extensions | Features |
| --- | --- | --- |
| Word | `.doc`, `.docx` | Page layout, reflow, outline navigation, text search and paragraph editing |
| Excel and delimited text | `.xls`, `.xlsx`, `.xlsm`, `.csv`, `.tsv` | Multiple sheets, sorting, filtering, cell editing and row and column operations. XLSM opens read-only. |
| PowerPoint | `.ppt`, `.pptx` | Slide thumbnails, zoom, full-screen presentation and step-by-step animations |
| PDF | `.pdf` | Outline navigation, full-text search, text selection, copying and highlights |
| E-books | `.epub`, `.mobi`, `.prc`, `.azw`, `.azw3` | Table of contents, illustrations, footnotes, full-text search and saved reading position |
| Help files | `.chm` | Table of contents, text, images and full-text search |
| Plain text and Markdown | `.txt`, `.md`, `.log` | Text editing, TXT chapter detection, Markdown tables, formulas and local images |
| Source code and configuration files | `.py`, `.js`, `.kt`, `.json`, `.xml`, `.ini`, `.yaml` | Syntax highlighting, line numbers and editing |
| Vector graphics | `.svg` | Offline rendering, zoom and background selection |

### Compatibility notes

- For Excel formulas, BaseOffice displays the results saved in the file without recalculating them.
- PowerPoint playback simplifies some complex transitions and skips embedded audio and video.
- PDF search and copying require a text layer. Image-only scans need optical character recognition (OCR) first.
- Password-protected Word, Excel, PowerPoint and PDF files open read-only after you enter the password.

## File management and local processing

Open files with the system file picker or select BaseOffice from the “Open with” menu in a file manager, email client or messaging app. The home screen groups documents by recent activity, folder and file type. Search covers file names and document contents.

Parsing, layout and search run locally. BaseOffice does not upload documents for processing. Update checks and remote Git operations such as cloning, pulling and pushing require a network connection. [Privacy policy](https://liteoffice.hewei2723.workers.dev/)

## Feedback

Use [GitHub Issues](https://github.com/hewei2723/BaseOffice/issues) to report bugs or request features. For compatibility reports, include the device model, OS and app versions, file format, steps to reproduce, expected result and actual result. For layout issues, identify the page, worksheet or cell. Remove sensitive information from screenshots and sample files before posting.

## Licence and contact

BaseOffice is developed by hewei2723. Earlier releases used the names LitePreview and AirReads. The Android package name has stayed the same.

Third-party components include Lucide Icons (ISC), miniz (MIT), pugixml (MIT), AndroidX, Jetpack Compose and Firebase Analytics (Apache 2.0).

[Contact the developer](mailto:hewei2723@qq.com) · [Frequently asked questions](https://office.lttac.cn/en/faq/)
