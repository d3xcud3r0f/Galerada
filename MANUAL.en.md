# Galerada Manual

[Español](MANUAL.md) · **English**

> Galerada's interface is in Spanish for now. This manual names each menu, button and message in
> English, followed by the Spanish label you see on screen, in *italics*.

Galerada edits and displays Markdown and LaTeX documents. It shows the formatted result as you type and
fixes encoding problems. It also gives you plain text, ready to copy or export. When saving, it keeps
the file's encoding, line endings and byte order mark (BOM): whatever you have not touched stays exactly
as it was, byte for byte.

## Opening and creating documents

| From | How |
|---|---|
| Finder | Right-click > Open With > Galerada |
| The app | ⌘O. If it opens with no documents, it shows the Open dialog straight away |
| New document | ⌘N for Markdown; ⌥⌘N for LaTeX, with a minimal template |
| Terminal | `open -a Galerada book.tex` |

Supported extensions: `md`, `markdown`, `mdown`, `mkd`, `mkdn`, `tex`, `latex` and `ltx`.

The app does not make itself the default. To make it so, select a file in Finder, press ⌘I, choose it
under Open With and click Change All. You need to do this once per extension.

### Changes made by other programs

- **No pending changes of yours:** the window loads the new version by itself.
- **With changes of yours:** nothing is lost. A bar appears with **Load the version on disk** (*Cargar la
  versión del disco*) and **Keep mine** (*Mantener la mía*).

If a LaTeX document includes other files (`\input`, `.bib`, your own `.sty`), changes to them also
update the preview.

## The window

![Editor and Preview of a LaTeX article](images/vista.png)

- **Outline sidebar (⌃⌘S):** the document's sections. A click takes you to the section in the editor and
  in the preview. It opens by itself in documents with headings.
- **Go to and Insert** (*Ir a*, *Insertar*): the two named menus after the pane buttons. They are
  explained in [Going to a part of the document](#going-to-a-part-of-the-document) and
  [Inserting formatting](#inserting-formatting).
- **Editor (⌘4) and Preview (⌥⌘4):** the two buttons at the left of the toolbar. At least one always
  stays visible. Drag the divider to share out the width; the app remembers it.
- **Mode selector:** Preview, PDF or Plain text (*Vista*, *PDF*, *Texto limpio*) in the right-hand pane.
- **Buttons on the right:** copy all the plain text, export or print, and search the preview.
- **Bottom bar:** encoding and line endings (with their menu), warnings, line and column, TeX engine and
  errors, and word count.

## Editing

- **Colors** for commands, environments, formulas, `\ref` and `\cite` keys, comments, headings, links and
  code blocks.
- **Line numbers.** Clicking a number selects the line. ⌘L goes to a given line.
- **Invisible characters and bidirectional controls** get a red background, so they do not go unnoticed.
- **Unlimited undo** (⌘Z). The document saves itself, as in other macOS apps. **File > Revert To > Browse
  All Versions** (*Archivo > Volver a > Explorar todas las versiones*) recovers any earlier state.
- **Spelling:** on in Markdown and off in LaTeX. Change it in **Edit > Spelling** (*Edición > Ortografía*).
- **No automatic substitutions:** smart quotes, dashes and autocorrect are off so they do not break code.
  Turn them on in **Edit > Substitutions** (*Edición > Sustituciones*).

### LaTeX completion

![Completion of a reference](images/completado.png)

The list appears by itself as you type:

| When you type | It suggests |
|---|---|
| `\` and two letters | LaTeX commands and those the document defines |
| `\ref{`, `\eqref{`, `\autoref{`… | The labels set with `\label` |
| `\cite{`, `\citep{`, `\parencite{`… | The bibliography keys, also after a comma |
| `\begin{` | Environments; accepting one adds the `\end` and leaves the cursor inside |

↑ and ↓ choose, Return or Tab accept and Esc closes. If what you typed already matches a whole name,
Return inserts a normal line break. ⌥⎋ opens the list by hand.

### Inserting formatting

The Insert button in the toolbar and the Format menu (*Formato*) offer, in groups, the markup of the
document's format. Hovering over an item shows what it writes.

| Format | Groups | On screen |
|---|---|---|
| Markdown | Text, Font and color, Headings, Lists and quotes, Code, Blocks (YAML header, table, collapsible, footnote, separator), Callouts and Formulas | Texto, Fuente y color, Títulos, Listas y citas, Código, Bloques, Avisos, Fórmulas |
| LaTeX | Document, Text, Font, Color, Structure, References, Lists, Formulas, Figures and tables, Code and Blocks | Documento, Texto, Fuente, Color, Estructura, Referencias, Listas, Fórmulas, Figuras y tablas, Código, Bloques |

- **Document (LaTeX):** *Full document* (*Documento completo*) wraps the text with `\documentclass`, the
  usual preamble, `\begin{document}` and `\end{document}`; it only appears if the file has no
  `\documentclass` yet. *Class* (*Clase*) changes only the class name and keeps its options. *Package*
  (*Paquete*) and *Title, author and date* (*Título, autor y fecha*) go into the preamble, wherever you
  are.
- **Font and color:** in LaTeX, family (`\textsf`, `\texttt`, `\textsc`…), size (`{\small …}`) and color
  (`\textcolor`, `\colorbox`, `\definecolor`). In Markdown they are HTML tags with `style`, which the
  preview honors: color, background, font, size, underline.
- **Document font (LaTeX):** Latin Modern or all sans serif, with pdfLaTeX. The macOS fonts (Palatino,
  Times New Roman, Georgia, Helvetica Neue, Avenir Next, Menlo for code, or another by name) add
  `fontspec` and `\setmainfont`, and the app then compiles with XeLaTeX. Choosing another font replaces
  the `\setmainfont` line instead of adding another one.
- **Code:** inline, unformatted (`verbatim`) or colored by language (`lstlisting`). The first time, the
  `listings` setup is added: a monospaced font and accents, which pdfLaTeX does not accept inside a
  listing without it. *Colored code style* (*Estilo del código con colores*) adds keywords in blue, line
  numbers and a frame. In Markdown, code blocks with the language already set, and Mermaid diagrams.
- **Missing packages are added by themselves.** `\textcolor` brings `\usepackage{xcolor}`, a figure
  `graphicx`, `\href` `hyperref`, `align` `amsmath` and a proof `amsthm`, after the last `\usepackage` in
  the preamble. A package already loaded is not repeated, even if it is in a list or the class loads it
  (beamer loads xcolor and hyperref, for example). In a fragment without a preamble nothing is added.

- **With text selected, it wraps it:** `**selection**` or `\textbf{selection}`. Blocks surround the
  chosen lines, and in a quote, a callout or a LaTeX list each line gets its `> ` or its `\item`.
- **Without a selection,** it writes sample text and leaves it selected, so you replace it as you type.
- **Repeated on text that is already marked up, it removes the markup.** A heading changes level, a list
  changes type and a numbered list is renumbered.
- **In a link or an image with the text selected,** the address is left selected. After `\ref{`,
  `\eqref{` or `\cite{` the list of labels or keys opens.
- Blocks take their own lines; in Markdown, with a blank line before and after.
- ⌘Z undoes it in one step, together with any packages it added.

Shortcuts, in both formats: ⇧⌘B bold, ⌘I italic and ⌘K link.

## Going to a part of the document

The Go to button in the toolbar, and **Edit > Go to** (*Edición > Ir a*), list the headings or sections,
with a check mark on the one the cursor is in. Below them, in submenus with their line number:

| Submenu | What it lists |
|---|---|
| Figures or Images (*Figuras*, *Imágenes*) | Figures with their caption; Markdown images with their alt text |
| Tables (*Tablas*) | Tables with their caption or header row |
| Formulas (*Fórmulas*) | Equations and formula blocks, with their label and first line |
| Code (*Código*) | Code blocks, with their language and first line |
| Labels (*Etiquetas*) | Every LaTeX `\label` |
| Footnotes (*Notas al pie*) | The text of Markdown footnotes |
| To-dos (*Pendientes*) | Unchecked tasks, `TODO`, `FIXME` or `PENDIENTE` comments, and `\todo` |

Choosing an item takes the editor to its line. If the editor is hidden, the preview scrolls there.

## Preview and editor in sync

When you scroll one of the two panes, the other follows, with the same line at the top. ⌘-click in the
preview takes the editor to that line. Syncing works in Preview mode with both panes visible.

## Modes

### Preview · *Vista* (⌘1)

The formatted document, updated as you type: formulas, tables, notes, citations and highlighted code.
When you copy a selection, formulas paste as readable Unicode text (`E = mc²`), not as loose fragments.

### PDF (⌘2)

![PDF mode with the cursor's line highlighted](images/pdf.png)

LaTeX only. It compiles the document with the installed TeX and shows the exact result:

- **It recompiles by itself** one second after you stop typing, with no need to save. ⌘B forces a
  compile.
- **From source to PDF (⌥⌘J):** highlights in the PDF what corresponds to the cursor's line. It is also
  in the editor's context menu, as **Show in PDF** (*Mostrar en el PDF*).
- **From PDF to source:** ⌘-click in the PDF takes the editor to that line, even in an included file.
- **Errors:** their line numbers turn red in the editor. In the error list, a click takes you to the
  line.

See [PDF mode in detail](#pdf-mode-in-detail).

### Plain text · *Texto limpio* (⌘3)

![Plain text mode with the editor hidden](images/texto-limpio.png)

The content without markup, meant to be pasted into an email, a word processor or a form:

| Element | Result |
|---|---|
| Formulas | Unicode: `$x^2 \in \mathbb{R}$` becomes x² ∈ ℝ |
| Tables | Columns separated by tabs; they paste well into a spreadsheet |
| Lists and tasks | `•`, `1.`, `☑` and `☐`, with indentation |
| Links | Text followed by the address in parentheses |
| Notes and citations | Numbered, with the notes and the bibliography at the end |
| Special spaces and ligatures | Normal spaces and separate letters (`ﬁ` becomes `fi`) |

### Dark mode

![Markdown in dark mode](images/oscuro.png)

Editor, Preview and Plain text follow the system appearance. The PDF is shown as it is.

## Encoding

The app decides how to read the file from its bytes. If the document declares an encoding that does not
fit them, the bytes win and a warning appears.

The preview fixes these problems without touching your text:

- **Double encoding:** `á` turned into &Atilde;&iexcl;, even if the damage was repeated several times.
- **Mixtures:** stray Windows-1252 bytes inside a UTF-8 file.
- **Decomposed accents:** a letter and its accent stored separately are joined into a single character.
- **Invisible characters** and bidirectional controls, which can make text read differently from what is
  written.

To carry those fixes into the text itself, click the warnings in the bottom bar and then **Apply to
text** (*Aplicar al texto*), or use **Edit > Apply repairs to text** (*Edición > Aplicar reparaciones al
texto*). It can be undone.

### On save

The file is saved in the same encoding, with the same line endings and the same BOM.

If you type a character that does not exist in that encoding (for example `漢` in a Latin-1 file), a
warning appears and the file is not saved. To resolve it:

1. Click **Convert to UTF-8** (*Convertir a UTF-8*) in the warning, or use **Edit > Convert to UTF-8**.
2. In a `.tex` file, the conversion also changes `\usepackage[latin1]{inputenc}` to `utf8`, so TeX keeps
   reading it correctly.
3. A single ⌘Z undoes it all.

### Changing it by hand

Click the encoding's name in the bottom bar:

| Option | What it does |
|---|---|
| Convert to ▸ (*Convertir a*) | Saves in another encoding from now on. The text does not change |
| Reopen with ▸ (*Volver a abrir con*) | Reads the same bytes with another encoding, for when detection fails. Only with no pending changes |
| LF, CRLF or CR endings | Changes the file's line endings |
| Byte order mark (BOM) | Adds or removes it |
| Repair double encoding in the preview (*Reparar doble codificación en la vista*) | Turn it off in documents that are about that very problem |

### Warnings

| Warning | Meaning |
|---|---|
| “Encoding estimated…” (*Codificación estimada…*) | There were no clear clues. Check the text and use Reopen with if needed |
| “The file declares … but is in …” (*El fichero declara … pero está en …*) | The declaration was wrong. Convert to UTF-8 fixes it |
| “… repaired from double encoding” (*… reparados por doble codificación*) | Fixed in the preview. Apply to text fixes it in the file as well |
| “… unrecoverable” (*… irrecuperables*, &#xFFFD;) | The character was already lost in the file, or the chosen encoding is not the right one |
| “… does not exist in …: it cannot be saved like this” (*… no existe en …: así no se puede guardar*) | See [On save](#on-save) |
| “Saving will also change parts you have not edited…” (*Al guardar cambiarán también partes que no has editado…*) | The file mixed line endings or had bytes that were not text. Saving makes them uniform |
| “Not found: …” (*No se encuentra: …*) | An included file, an image or a bibliography is missing |
| “… only visible in PDF mode” (*… solo visibles en el modo PDF*) | TikZ drawings or similar: use ⌘2 |
| “Commands with no equivalent in the quick preview…” (*Comandos sin equivalente en la vista rápida…*) | Their text is shown, but without the formatting TeX would give it |
| “Incomplete preview…” (*Vista incompleta…*) | The macros expand endlessly and the app has stopped. Use ⌘2 |

## Supported Markdown

- All of CommonMark, plus tables, strikethrough, tasks, footnotes and automatic linking of full
  addresses (`https://…`).
- Callouts: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` and `[!CAUTION]`.
- Formulas with `$…$`, `$$…$$`, `\(…\)`, `\[…\]`, `math` blocks and environments such as `align`. Amounts
  are not mistaken for formulas: “between $5 and $10” stays as it is.
- A YAML header, shown as a card at the start.
- Embedded HTML, without scripts.
- Local images in the formats macOS reads, and also in PDF.

Mermaid diagrams are shown as code.

## Supported LaTeX

The preview interprets the document without running TeX, so it is instant and works even if TeX is not
installed.

| Area | What it understands |
|---|---|
| Macros | `\newcommand`, `\def`, `\NewDocumentCommand`, custom environments, `.sty` files next to the document |
| Structure | Parts, chapters, sections, appendices, table of contents, numbering and cross-references |
| Mathematics | Everything KaTeX supports, with numbered equations, `\eqref` and `\ce` |
| Tables | `tabular`, `tabularx`, `longtable`, `tblr`, `booktabs`, `\multicolumn`, `\multirow` |
| Bibliography | BibTeX and biblatex, numeric or author-year, and `thebibliography` |
| Figures | `\includegraphics` (PDF, PNG, JPEG, SVG, TIFF, HEIC, WebP), subfigures and captions |
| Blocks | Lists, theorems, proofs, algorithms, code, quotations and Beamer frames |
| Other | `siunitx`, acronyms and glossaries, `\enquote`, colors, margin notes |
| Languages | Spanish, English, French, German, Portuguese, Italian and Catalan for “Figure”, “Abstract”… |

A standalone chapter can be opened too. If it starts with `% !TEX root = ../book.tex`, it uses the main
document's macros.

## PDF mode in detail

It needs a TeX distribution. The lightest free option is BasicTeX:

```bash
brew install --cask basictex
```

The engine is chosen automatically: the one `% !TEX program = …` names; otherwise LuaLaTeX when there is
Lua code, XeLaTeX when `fontspec` or similar is used, and pdfLaTeX for the rest. BibTeX or Biber and the
extra passes are automatic too. The bottom bar shows the engine used and any errors.

With unsaved changes, TeX compiles what is in the editor, not what is on disk. A new document must be
saved first: TeX needs its folder to find figures and the bibliography.

If the file's encoding is wrongly declared, a corrected copy is compiled.

Auxiliary files go to `~/Library/Caches/com.descudero.Galerada`, never to the document's folder. That
cache can be deleted safely.

## Copy, export and print

| Action | Shortcut | Result |
|---|---|---|
| Copy selection | ⌘C | In the preview, text and formatting, with formulas in Unicode; in the editor, the source |
| Copy all plain text | ⇧⌘C | The full content of ⌘3, without changing mode |
| Export plain text | ⇧⌘E | A `.txt` file in UTF-8 |
| Export UTF-8 copy | File menu | The normalized source: in `.tex`, `\'a` becomes `á` and `inputenc` becomes `utf8` |
| Duplicate | ⇧⌘S | A copy of the document to edit separately |
| Print or export PDF | ⌘P | The right-hand pane; if it is hidden, the editor's source |

The UTF-8 copy leaves comments, verbatim code and formulas untouched.

## Search

| Where | How |
|---|---|
| Editor | With the cursor in the editor, ⌘F opens the find bar. ⌥⌘F adds replace |
| Preview | Outside the editor, ⌘F goes to the **Search the preview** field (*Buscar en la vista*) in the toolbar. Return or ⌘G jumps to the next match and, after the last one, back to the first. It ignores case |

⌘E uses the selection for find and ⌘J scrolls to the selection.

## All shortcuts

| Shortcut | Action | Shortcut | Action |
|---|---|---|---|
| ⌘N | New Markdown document | ⌘1 | Preview |
| ⌥⌘N | New LaTeX document | ⌘2 | PDF |
| ⌘O | Open | ⌘3 | Plain text |
| ⌘S | Save | ⌘4 | Show or hide the editor |
| ⇧⌘S | Duplicate | ⌥⌘4 | Show or hide the preview |
| ⇧⌘E | Export plain text | ⌃⌘S | Show or hide the outline |
| ⇧⌘C | Copy all plain text | ⌘B | Compile |
| ⌘P | Print or export PDF | ⌥⌘J | Show in PDF |
| ⌘F | Find | ⌘R | Refresh |
| ⌥⌘F | Find and replace | ⌘+ | Zoom in |
| ⌘G / ⇧⌘G | Next / previous | ⌘− | Zoom out |
| ⌘L | Go to line | ⌘0 | Actual size |
| ⌥⎋ | Complete | ⌘? | The manual |
| ⇧⌘B | Bold | ⌘I | Italic |
| ⌘K | Link | | |

## Privacy and security

- It works offline and sends no data anywhere.
- Remote images are blocked, because downloading them reveals that you have opened the document. When a
  document has any, a **Load remote images** checkbox (*Cargar imágenes remotas*) appears in the bottom
  bar; it applies only to that window.
- Scripts in documents never run, not even when the preview refreshes as you type.
- Web links open in the browser. Links to other `.md` or `.tex` files open in the app, and other files
  are only revealed in Finder.
- In PDF mode, TeX has no network access, cannot launch other programs through `\write18` and cannot
  write outside its cache. It can read your files, so check documents of doubtful origin first.
- The guides in the Help menu (*Ayuda*) are read-only. **File > Duplicate** creates an editable copy.

## Common problems

| Symptom | Solution |
|---|---|
| Garbled characters | In the bottom bar, Reopen with and another encoding |
| “… does not exist in …: it cannot be saved like this” | Click Convert to UTF-8 in the warning |
| “X.sty is missing from your TeX installation” (*Falta X.sty en tu instalación de TeX*) | Run the `tlmgr` command the app shows and click **Retry** (*Reintentar*). It needs `sudo` only if the TeX Live folder belongs to root |
| “Save the document to compile it” (*Guarda el documento para compilarlo*) | A new document needs a folder: save it with ⌘S |
| “This file is a fragment without `\begin{document}`” (*Este fichero es un fragmento sin `\begin{document}`*) | For the PDF, open the main document |
| “Compilation stopped after 2 minutes” (*La compilación se ha detenido tras 2 minutos*) | TeX did not finish. Check the macros for a loop |
| The first PDF takes a while | TeX is generating its fonts; it happens only once |
| A formula shows as red code | KaTeX does not support it. Hover over it to see why, or use ⌘2 |
| An EPS image is missing | macOS no longer reads EPS. Convert it to PDF or use ⌘2 |
| While you type `\ref{` the preview shows “??” | Normal: the unclosed brace swallows the rest. It is fixed when you close it |
