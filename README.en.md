# Galerada

[Español](README.md) · **English**

Native macOS editor and viewer for Markdown (`.md`) and LaTeX (`.tex`). You write on the left and see the
typeset result on the right, like a printer's galley proof (*galerada* in Spanish). Works offline.

> The interface follows your Mac's language, English or Spanish (English for any other); **Galerada >
> Settings…** can choose another.

![Galerada overview: editor, preview, Insert and Go to menus, PDF and plain-text modes](images/vision-general-en.png)

- **Editor with side-by-side preview:** the preview updates as you type and both panes scroll together.
  Syntax colors, line numbers, find and replace, and a section outline.
- **Insert and Go to menus** (*Insertar*, *Ir a*), for both formats. Insert creates the LaTeX document or
  changes its class; it applies font, size, color, headings, lists, tables, formulas, figures, code by
  language or callouts, and adds any missing `\usepackage`. Go to jumps to sections, figures, tables,
  formulas, code, labels or to-dos.
- **Full LaTeX:** completion of commands, environments, `\ref` and `\cite`. The exact PDF from TeX,
  recompiled automatically, with two-way SyncTeX. Errors take you to their line.
- **Encodings:** UTF-8, UTF-16, Windows-1252, Mac OS Roman and more. Repairs garbled text
  (&Atilde;&iexcl; → á) and keeps the original encoding on save.
- **Formulas you can copy:** they paste as Unicode (`E = mc²`), and there is a plain-text mode.
- **Safe with other people's files:** no scripts, no downloads, and TeX runs sandboxed.

## Download

There are two editions of the same app. The only difference is whether they carry **TeX**, the program that
makes the LaTeX PDF:

| Edition | Download | Installed | Choose it if… |
|---|---|---|---|
| **[Galerada 2.4 with TeX](https://github.com/d3xcud3r0f/Galerada/releases/download/v2.4/Galerada-2.4-TeX.dmg)** | 553 MB | 1.1 GB | You want the LaTeX PDF **without installing anything else** |
| **[Galerada 2.4](https://github.com/d3xcud3r0f/Galerada/releases/download/v2.4/Galerada-2.4.dmg)** | 7 MB | About 12 MB | You only use Markdown, or already have TeX |

What changed in each version is in [What’s new](CHANGELOG.en.md); every download is in
[Releases](https://github.com/d3xcud3r0f/Galerada/releases). To switch editions, replace the app.

| Mac | System |
|---|---|
| Apple silicon (M1 and later) | macOS 15 Sequoia or later |
| Intel | macOS 15 Sequoia to macOS 26 Tahoe, the last release Apple makes for Intel |

### What else you need to install

| To use | With TeX | Without TeX |
|---|---|---|
| Markdown, with formulas and colored code | Nothing else | Nothing else |
| The LaTeX preview and clean text | Nothing else | Nothing else |
| The **LaTeX PDF** | Nothing else | A **TeX** distribution, free and installed separately |

The edition with TeX brings pdfLaTeX, XeLaTeX, LuaLaTeX, BibTeX, Biber and almost 4,000 packages: those of
general use, the classes of the main publishers (IEEE, Elsevier, Springer, ACM, APA…) and many of
universities, in English, Spanish, French, German, Italian, Portuguese and other European languages. If you
already have TeX, Galerada uses yours first, and its own only when yours lacks something.

With the edition without TeX, choose one of these distributions for the PDF:

| Distribution | Size | What it brings | How to install it |
|---|---|---|---|
| **MacTeX** | Several GB | Almost every package, and Biber | [tug.org/mactex](https://tug.org/mactex/) or `brew install --cask mactex-no-gui` |
| **BasicTeX** | About 400 MB | The basics: many documents will need more packages | [tug.org/mactex/morepackages.html](https://tug.org/mactex/morepackages.html) or `brew install --cask basictex` |

If a document needs a missing package, Galerada names it and says how to get it. The manual explains
[how to install TeX, packages and Biber](MANUAL.en.md#installing-tex) step by step.

## Install

1. Open the `.dmg` you downloaded and drag **Galerada** onto the **Applications** folder.
2. Open Galerada from Applications. The first time, macOS blocks it (see below).

### First launch: “Galerada” Not Opened

Galerada is not signed with an Apple developer certificate, so macOS does not open it directly the
first time. You only need to allow it once:

1. Open Galerada. When macOS says it was not opened, click **Done** (not “Move to Trash”).
2. Go to **System Settings > Privacy & Security**. Near the bottom it says “Galerada” was blocked…:
   click **Open Anyway** and enter your password.
3. Open Galerada again and confirm with **Open Anyway**.

The same from Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Galerada.app
```

### Verify the download

Each release publishes the SHA-256 checksum of each `.dmg`. It must match the one this prints:

```bash
shasum -a 256 ~/Downloads/Galerada-*.dmg
```

## Manual

The **[manual](MANUAL.en.md)** covers editing, the modes, saving and encodings, keyboard shortcuts and
common problems. The app's Help menu opens it in the interface's language.

## Privacy

Galerada sends no data anywhere and does not check for updates. Remote images in documents are
blocked until you allow them, and scripts in documents never run.

## Issues and suggestions

Open an issue in the [Issues](https://github.com/d3xcud3r0f/Galerada/issues) tab, in English or Spanish.

## License

Free to use; the source code is not public. See [LICENSE.md](LICENSE.md). Includes third-party
software under its own licenses: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
