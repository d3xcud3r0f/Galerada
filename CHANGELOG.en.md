# What’s new in Galerada

[Español](CHANGELOG.md) · **English**

What changed in each version, newest first. Download the latest from the [README](README.en.md#download), and any of them from [Releases](https://github.com/d3xcud3r0f/Galerada/releases).

## 2.4 · 25 December 2026

- New edition with TeX included: it makes the LaTeX PDF without installing anything else. It brings pdfLaTeX, XeLaTeX, LuaLaTeX, BibTeX, Biber and almost 4,000 packages, with the classes of IEEE, Elsevier, Springer, ACM and APA. The usual edition is still available.
- If you already have TeX, that edition uses yours first, and its own when yours lacks a package or Biber.
- The app no longer contains paths of the Mac it was built on.

## 2.3 · 25 December 2026

- Completion in Markdown: code block languages, callouts, links to headings, files and images from the document’s folder, footnotes, and LaTeX commands in formulas.
- If Biber is missing, the app says so, with the command to install it. Before, the PDF had no bibliography and no explanation.
- When a TeX package is missing, the commands the app shows first update `tlmgr`, which otherwise refused to install it.
- The manual explains step by step how to install TeX, missing packages and Biber.
- In the File menu, **New Markdown File** and **New LaTeX File** say what each one creates.

## 2.2 · 24 December 2026

- Security: each LaTeX document compiles with its own TeX caches, emptied when it is opened. Nothing one leaves behind affects another.
- TeX no longer reads your whole home folder: only the document’s folder or its Git repository, `~/Library/texmf` and your fonts. If a document uses files from another folder, move them to one of those.
- TeX cannot open or control other apps.
- Links in the PDF follow the same rules as those in the preview: web and mail open outside, `.md` and `.tex` files in the app, and any other file is only revealed in Finder.
- The preview only shows images and included files (`\input`, `.bib`, `.sty`) from the document’s folder or its Git repository.
- Copying from the preview copies what you see: a document cannot slip in other text or remote images.
- The size limit on files a document includes also holds through symbolic links.

## 2.1 · 24 December 2026

- The interface in English and Spanish: it follows your Mac’s language (English for any other), and **Galerada > Settings…** can choose another. Insert’s sample text and the LaTeX template follow the chosen language.
- Correct singular and plural: “1 word”, “1 warning”.
- Font names are never translated: Roman, Sans Serif, Monospaced.
- LaTeX code blocks accept French accented letters and « » quotation marks.
- The app carries the manual in both languages, and the Help menu opens the one in the interface’s language.

## 2.0 · 23 December 2026

- First public release, for Apple silicon and Intel, with a Spanish interface.
