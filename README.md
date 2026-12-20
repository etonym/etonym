# Etonym

*mynote, reversed* — your folder, your git, your notes.

Etonym is a note app for a plain folder of Markdown files and git. There is no
server and no account: your notes stay as `.md` files in the folder you pick.

This repository holds release downloads only. Get Etonym from the
[Microsoft Store](https://apps.microsoft.com/detail/9NMDSMT0D085) or the
latest installer from [Releases](https://github.com/etonym/etonym/releases/latest). The website,
[etonym.com](https://etonym.com), has the download page, the guide and the
release notes.

## What it does

- **Live preview editing** — headings, lists, tables, links and images render
  as you type; the line you are editing shows its Markdown source. A
  formatting toolbar is always in view. Switch between **Editing** and
  **Reading**, and between **Normal**, **Wide** and **Full** text width, from
  the path line. Body text uses the bundled Pretendard font, so Korean and
  Latin text look the same on every computer.
- **An outline beside the note** — the note's headings stay in a panel next
  to the editor, with the section you are in marked; click one to bring that
  heading a quarter down the screen. Show or hide it with `Ctrl+Shift+\`.
- **Properties as a table** — the frontmatter at the top of a note shows as
  a table you can edit, fold, and add to with `Ctrl+;`. Only the lines you
  change are rewritten.
- **Tables you can edit in place** — type in cells, and copy or paste cells
  to and from a spreadsheet with their bold, italic and strikethrough.
  Pasting text and tables copied together keeps both, in order, and lists
  inside a pasted table's cells stay as marked lines. `Tab`
  chooses the next cell's text, `Enter` breaks the line in a cell, and
  `Alt+↑` or `Alt+↓` adds a row.
- **Your files stay as they are** — opening and saving never rewrites line
  endings, BOM or spacing, so git shows no changes you did not make. Etonym
  keeps its own data outside your folder. A folder you already keep with
  another Markdown app opens as is, and that app's settings folder is never
  read or written.
- **Changes from other programs in view** — when another program, such as an
  AI coding assistant, rewrites the note you have open, the lines it changed
  are marked in the margin (`Alt+F5` steps through them), and the text it
  replaced is kept on this computer for 30 days, ready to restore. Notes
  changed outside Etonym that you have not opened yet get a dot in the file
  tree.
- **Standard Markdown** — new links and images are relative links that GitHub
  and GitLab display the same way. Links that point to nothing are marked in
  the note, and **Find broken links** lists them all. Plain web addresses
  show as links, and `Ctrl`+click opens them.
- **Mermaid diagrams** drawn inside the app, offline, with outlined shapes
  and their own colors for decisions, databases and notes. With **Show HTML files**
  on in Settings, HTML files open read-only with scripts off, and
  **Open in browser** shows them in full.
- **Git in one tab** — review changes, commit and push, fetch and pull,
  switch and merge branches, and resolve conflicts without a terminal. Each
  note has its own history, and the repository history lists the commits,
  with their branches and tags, above the picked commit's files and changes.
  Diffs mark the changed words, fold unchanged
  lines and show old and new line numbers. Click a changed line's number to
  open the note at that line, step to the next changed file from the path
  line, and use **Copy location** to hand a note's path and lines to an AI
  tool. Set the name and email your
  commits use for one folder, or keep your global git settings. It uses the
  git installed on your computer.
- **A terminal and Explorer at hand** — open the OS terminal in your folder
  (for example to run an AI coding assistant), open the folder in File
  Explorer from the side panel, and open folders or notes from Explorer with
  **Open with Etonym**.
- **Copy and paste anywhere** — copying keeps formatting when you paste into
  a word processor or mail. Formatted text pasted from a web page or a
  document becomes Markdown; `Ctrl+Shift+V` pastes plain text. Paste a web
  address over selected text to make it a link. Right-click
  in a note or a text field for Cut, Copy and Paste. Print a note with
  `Ctrl+P`.
- **Search** across all notes and step through the results with Previous and
  Next (`F4`); the search words are marked in the open note. **Find in note**
  (`Ctrl+F`) shows which match you are on and how many there are. Quick open
  by file name.
- **English or Korean** — Etonym starts in your system's language. Pick
  **English** or **한국어** under **Language** in Settings > Appearance; it
  applies the next time you start Etonym.
- **Works offline** — the network is used only to check for updates and to
  reach the git remotes you set up.

## Install

Windows 10 or 11 (x64). The same app comes two ways; install one of them.

### Microsoft Store

Get Etonym from the [Microsoft Store](https://apps.microsoft.com/detail/9NMDSMT0D085)
(Windows 10 version 2004 or later). Microsoft signs it, so Windows shows no warning, and the Store keeps it up to
date. **Open with Etonym** is in the first right-click menu of Explorer on
Windows 11.

### Installer from GitHub

1. Download `Etonym_<version>_x64-setup.exe` from the
   [latest release](https://github.com/etonym/etonym/releases/latest).
2. Run it. No administrator rights are needed.
3. If Windows SmartScreen warns about an unrecognized app, choose
   **More info** and then **Run anyway**. The installer is not code-signed yet.
   Each release lists the installer's SHA-256 so you can check the download.

This version checks for updates when it starts and about once a day, at
etonym.com and then GitHub. It shows what the new version changes and installs
it only after you agree. You can turn this off in Settings. On Windows 11,
**Open with Etonym** is under **Show more options** in Explorer's right-click
menu.

### After installing

Git features need [Git for Windows](https://git-scm.com/download/win) 2.27 or
later; notes work without it. Right-click a folder or a `.md` file in Explorer
and choose **Open with Etonym**. Your default app for `.md` files is not
changed.

If you install both versions, each keeps its own list of folders and settings,
only one runs at a time, and **Open with Etonym** shows up twice in Explorer.
Your notes are the same either way.

macOS support is planned.

## Privacy

Etonym collects nothing and sends your notes nowhere. See the
[privacy policy](PRIVACY.md).

## License

Etonym is free to use under its license agreement, which the installer shows
and Settings > About opens. The source code is not public.

## Feedback

Report problems or ideas in [Issues](https://github.com/etonym/etonym/issues).
In the app, **Report a problem** in Settings > About opens the form with your
Etonym and Windows versions filled in. Nothing is attached or sent until you
submit it.
