# Changelog

Notable changes to Marky, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/). Add entries under **Unreleased** as you go; `scripts/release.ps1` turns that section into the release, and the GitHub Release uses it as its notes.

## [Unreleased]

## [0.5.0] - 2026-12-02

### Fixed

- The preview's reading column is centred in a wide pane, such as when the editor is hidden. It was capped at 760 px but stayed against the left edge, so a preview-only window looked half empty.

## [0.4.9] - 2026-11-26

### Added

- A **Help** menu, as in other Windows apps. **Help > About Marky** shows the version, licence and log location, with a **Check for updates** button that asks GitHub for the latest release and says whether a newer version exists, with a Download button when one does. **Help > Marky on GitHub** opens the releases page.

### Fixed

- Editor only and Preview only now fill the whole window instead of leaving half of it empty at the previous split.

## [0.4.8] - 2026-11-26

### Changed

- The window now uses the Windows 11 (WinUI 3) look: the Fluent surface, stroke and text colours in both themes, 4 px corners on controls and 8 px on menus and tooltips, soft shadows under overlays, and the Windows 11 type scale.
- The app follows your Windows accent colour, and picks it up within a second when you change it in Settings. Every accent-coloured element remains readable in both themes.
- The title bar is drawn by the app, so it follows the app's theme instead of only Windows'. The tabs now live in the title bar, with standard Windows minimize, maximize and close buttons; resize borders, rounded corners, snap layouts and double-click-to-maximize all still work.

### Fixed

- The find field's placeholder was too low-contrast in the dark theme (3.67:1).
- Code colours and math formulas now follow a Windows high-contrast theme, as the rest of the UI already did.
- The menu bar was invisible against the window in the light theme.

## [0.4.7] - 2026-11-26

### Added

- The editor, preview and outline show a thin scrollbar when their content overflows.
- Pane edges are visible and draggable: the outline can be widened or narrowed, and the editor/preview split moves.
- A + button after the tabs opens a new tab, and the tab strip scrolls when it runs out of room.
- File > About Marky shows the version, licence and log location.
- Line-ending and encoding labels in the status bar explain themselves on hover.

### Changed

- Toolbar toggles are easier to read at a glance, buttons and tabs respond on hover, and toolbar or menu commands return the keyboard to the editor (or the preview in reading view).
- The outline marks the heading the caret is under, keeps it in view, and shortens long headings with a tooltip; deeper levels are styled apart.
- Preview headings h3–h6 are distinct, the body text is softer and the text column stays at a readable width on wide windows.

### Fixed

- The status bar no longer shows startup and parse timings, which belong in the log.
- A full stop after a link no longer starts the next line in the preview, and the preview and outline scrollbars appear on their first layout.
- Closing Find always returns the keyboard to the editor, even though the focused find field is removed.
- Closing the last tab or quitting from a menu no longer tries to restore focus inside the closing window.

## [0.4.6] - 2026-11-25

### Added

- YAML frontmatter now appears in the preview as a metadata block instead of disappearing.
- Raw HTML is shown as text in the preview. It is never rendered or executed.
- Footnotes that contain lists, quotes or code are gathered at the end like other footnotes.

### Changed

- Typing redraws only the editor: the source editor is its own view, and the preview and outline are separate cached views. Each tab keeps its own preview and outline scroll position.
- Settings changes and window-position writes happen in the background, so a slow disk no longer pauses the window; closing waits for the last settings write. If the settings file cannot be read, Marky says so in the status bar and leaves the file alone.
- Opening one file by different spellings (`C:\a\b.md` and `c:\a\.\b.md`) reuses the same tab and watcher.

### Fixed

- Ctrl+W on the last tab now closes the window after the unsaved-changes prompt, as the shortcut table says.
- Find and Replace bring the editor back when it is hidden, and turning the preview off while the editor is hidden shows the editor instead of doing nothing.
- Links whose scheme is uppercase, such as `HTTPS://…` or `MAILTO:…`, open outside Marky.
- Preview scrolling stays with the source when a footnote definition appears before later text.
- A crash-recovery snapshot can no longer land after a newer one and replace it with older text.
- A temp file left behind by an interrupted save is removed the next time that folder is saved.
- The window's last position and size are saved when Marky closes, even right after a resize.

## [0.4.5] - 2026-11-18

### Added

- Marky has an app icon. `marky.exe` now carries it, so Explorer, the taskbar and shortcuts show it instead of the generic Windows icon, and the portable ZIP and `.md` file association pick it up too.

### Changed

- The icon is drawn on a blue tile rather than near-black, so it stays visible on the dark taskbar, and the 16–24 px sizes drop the arrow, which merged with the M at that size.

## [0.4.4] - 2026-11-10

### Added

- Pressing Enter in a list starts the next item: `2. Oranges` is followed by `3. `, a bullet by the same bullet, and a task by an unchecked box. Numbered items after the new one are renumbered. Enter on an empty item ends the list. Code blocks are left alone.

## [0.4.3] - 2026-11-10

### Changed

- Saving, auto-save and the recent files list are written in the background, so typing no longer pauses while a file is synced to disk. Closing the window waits for a save that is still being written.
- With the find bar open, typing re-searches only the edited lines, so large documents stay responsive.
- Scrolling onto many formulas at once lays them out over a few frames instead of freezing the window; a formula shows its TeX for a moment until it is drawn.
- The preview and outline do less work on every keystroke in documents with many links, headings or images.

## [0.4.2] - 2026-11-08

### Changed

- The open file's path, and any open or save error, now show in the status bar at the bottom of the window instead of a row above the editor.

### Removed

- The Open and Save toolbar buttons. Both stay in the File menu and on Ctrl+O and Ctrl+S.

## [0.4.1] - 2026-11-07

### Changed

- Mermaid diagrams render inside `marky.exe`; the separate diagram helper executable is gone.
- The program-size budget is now 22 MB target / 24 MB hard, which includes every Mermaid diagram type.

### Fixed

- Starting Marky without a file, for example from the Start menu, opens an empty Untitled tab instead of failing with an error about a missing file.
- Upgrading from 0.4.0 removes the old diagram helper program, and uninstalling removes the whole Marky folder.

## [0.4.0] - 2026-11-07

### Added

- Tabs with independent undo histories, New Tab, Save As, Open Recent, auto-save, and the line ending used by new files.
- Crash recovery every 30 seconds, file-change reloading with Reload / Keep mine, drag and drop, and single-instance opening from Explorer.
- Syntax highlighting in code fences, math, Mermaid diagrams, and the Markdown syntax Marky supports in both panes.
- Windows high-contrast themes, menu access keys, a real UI Automation caret, and character/word/line review of the preview.
- Subscript and superscript are drawn at 80% size in the editor.

### Changed

- Marky is now a native Rust application drawn with GPUI. It no longer needs WebView2, and a typical document uses about 17 MB of memory and starts in under half a second.
- The installer is per-user and carries both Marky programs; the portable ZIP does the same.
- Menus are drawn in the window, and the preview is one keyboard tab stop with arrow-key link selection.
- Settings and recent files stay in `%APPDATA%\dev.marky.editor`; recovery snapshots and the log stay in `%LOCALAPPDATA%\dev.marky.editor`.
- Marky is a stable release, and new GitHub releases are published as stable.
- The README describes the app in plain language.

### Removed

- The previous browser-based shell, WebView2, CodeMirror, markdown-it, and the browser development mode.

## [0.3.3] - 2026-10-29

### Fixed

- The end-to-end smoke test now passes WebView2 debugging arguments through to its test window, and pane-toggle accessibility state stays correct when switching tabs.

## [0.3.2] - 2026-10-29

### Security

- Update DOMPurify and markdown-it to patched releases to resolve npm audit advisories.

## [0.3.1] - 2026-10-29

### Added

- The main window remembers its size, position and maximized state between sessions (`window.json` in the app's config folder).
- Frontend unit tests for path helpers and preview Markdown plugins (`npm run test`).
- A manual **Benchmark** GitHub Actions workflow (`bench.yml`) for cold-start and size checks on demand.

### Changed

- The editor tabs, preview toggle, and open-file control are easier to discover and use with the keyboard; editor text defaults to 15 px.
- Centralized `main.ts` timing, size, tab, toggle, and keyboard shortcut constants in `constants.ts`.
- Harness scripts under `scripts/` are TypeScript (`tsx`, checked via `tsconfig.scripts.json`) instead of JavaScript.
- Failed file watches (for example on some network shares) are recorded in `marky.log` instead of failing silently.
- Removed TypeScript exports that were only used inside their own modules; added `knip.json` for optional dead-code scans (`npx knip`).

### Fixed

- App-owned settings, recent-file, and window JSON files are size-limited when read, so unexpectedly large files cannot consume unbounded startup memory.
- Opening paths whose names differ only by case now opens distinct tabs, including in case-sensitive Windows directories.
- Crash-recovery snapshots that exceed the 8 MB limit no longer replace a previously recoverable snapshot; Marky reports when it cannot save recovery data.
- Crash-recovery files larger than 8 MB are ignored at launch so a leftover snapshot cannot slow startup or use extra memory. A line is written to `marky.log` when that happens.

## [0.3.0] - 2026-10-09

### Added

- A local log at `%LOCALAPPDATA%\dev.marky.editor\marky.log` records crashes and internal errors, so a bug report can include what went wrong. It stays on your machine.

### Changed

- Files larger than 128 MB are refused with a message instead of risking running out of memory. Files up to that size open as before.
- The preview keeps up with your typing much sooner: about 40 ms after you stop typing in a typical document, instead of about 160 ms. Large documents keep the longer pause, so typing in them stays smooth.

### Security

- Mermaid diagrams now use the same up-to-date KaTeX as the rest of the preview for math in labels, replacing an older copy with a known advisory.

### Fixed

- Pressing Esc or closing the "Restore your unsaved changes?" prompt no longer deletes your unsaved work. The prompt now offers Restore, Discard and Not now; Esc and the close button mean Not now, and the work is offered again at the next launch.
- The untitled document Marky opens with now uses the line ending chosen under "Line ending for new files". It was always CRLF.
- Crash-recovery copies, settings and the recent-files list are now flushed to disk before they replace the old file, as documents already were, so a power cut can no longer leave them empty.
- Open Recent no longer lists one file twice when the two spellings differ only in the case of a non-English letter (for example `Ä.md` and `ä.md`).
- Marky no longer offers to restore a file you had already saved. An older crash-recovery copy could land after the newer one.
- Opening and saving at the same moment (for example, an auto-save while a file opens) no longer drops a file from Open Recent.

## [0.2.9] - 2026-10-01

### Removed

- Inserted text: `++inserted++` now stays as typed. Only one Markdown library understood it, and everywhere else the plus signs show literally. `==marked==` stays.

## [0.2.8] - 2026-10-01

### Added

- Subscript and superscript: `H~2~O` and `19^th^` show as H₂O and 19ᵗʰ in the preview, and small and shifted in the editor. `~~strikethrough~~`, code and math are unaffected.
- Inserted and marked text: `++inserted++` is underlined and `==marked==` highlighted, in the editor and the preview.
- Footnotes: `[^1]` references with `[^1]: …` definitions, and inline `^[…]` footnotes, listed at the end of the preview. Clicking a footnote number jumps to its definition.
- Definition lists in the preview: a term on one line, then its definition on a line starting with `:`.
- Abbreviations in the preview: define one with `*[HTML]: Hyper Text Markup Language` and every HTML in the document shows the full form on hover.

### Removed

Marky targets Markdown documents, not one platform's flavour of them, so syntax that only one site understands is gone from the preview:

- GitHub alerts: `> [!NOTE]`, `[!TIP]` and the rest now show as ordinary blockquotes.
- Emoji shortcodes: `:rocket:` stays as typed.
- GitHub-style heading ids: headings no longer get ids, so `#heading` links no longer jump. Footnote links still do.

## [0.2.7] - 2026-10-01

### Added

- Emoji shortcodes in the preview: `:rocket:`, `:+1:`, `:tada:` and the rest of GitHub's names show as emoji. Text smileys like `:)` stay as you typed them, and shortcodes inside code are left alone.
- Smart typography in the preview: straight quotes become curly, `--` and `---` become en and em dashes, `...` becomes an ellipsis, and (c), (r), (tm) and +- become ©, ®, ™ and ±. Code and math are left alone. It is on by default; turn it off in Settings if you write things like `--force` without backticks.

## [0.2.6] - 2026-09-29

### Changed

- Marky gives memory back when you leave it alone: after 30 seconds without a key press, click or scroll (and while minimised) it drops from about 99 MB to about 77 MB for a typical document. The first key press afterwards takes a few milliseconds longer.
- Editing large documents is much smoother: the preview now updates only the part you changed instead of redrawing everything. On a 1 MB file the longest freeze drops from 0.9 s to 0.1 s, typing latency from 30 ms to 18 ms, and memory while typing from 1.5 GB to 0.57 GB. On a 4 MB file typing goes from 67 ms to 19 ms. Diagrams stay drawn while you edit elsewhere.

### Fixed

- No more white flash when opening Marky in dark mode: the window used to show white for about 0.65 s before the editor appeared. It now starts in the theme's own colour, for System, Light and Dark.

## [0.2.5] - 2026-09-28

### Changed

- Faster startup: a cold start now takes about 816 ms instead of 924 ms on the test laptop. The startup code is 23% smaller, and WebView2 starts one process fewer.
- Lower memory use: about 104 MB idle instead of 110 MB, and about 70 MB while Marky is minimised.

### Fixed

- Changing two settings in quick succession could save the older value.

## [0.2.4] - 2026-09-28

### Added

- Hide the editor for a preview-only reading view: the panel button beside the settings gear, View → Editor, Ctrl+Shift+E, or Settings → Show editor. The choice is remembered.

### Changed

- Hiding the editor or the preview turns the other one on, so the window never goes empty.
- Find and Replace bring the editor back when it is hidden.

## [0.2.3] - 2026-09-28

### Added

- A + button after the last tab opens a new tab, like Ctrl+N.

## [0.2.2] - 2026-09-28

### Added

- Tick marks on the native menu's toggle items: View → Preview, Outline and Word Wrap, and File → Auto Save. They stay in step with the shortcuts and the settings panel.
- View → Word Wrap (Alt+Z) and File → Auto Save menu items.

### Changed

- View menu items are named after what they show ("Preview", "Outline") instead of "Toggle Preview" and "Toggle Outline"; the tick shows the state.

### Fixed

- Ctrl+Shift+V could not turn the preview setting off while a very large file had the preview hidden automatically.

## [0.2.1] - 2026-09-28

The first release after 0.1.0 (0.2.0 was never tagged).

### Added

- Tabs: several documents in one window, each with its own undo history, selection, file watcher and recovery snapshot. Ctrl+N opens a new tab, Ctrl+W closes one, Ctrl+Tab and Ctrl+Shift+Tab switch between them.
- Native menu bar (File, Edit, View, Help) with shortcut hints, and Help → About.
- Drag and drop: drop Markdown files on the window to open them.
- Settings panel (gear at the right of the tab row, File → Settings…, Ctrl+,): theme (System, Light or Dark, including the title bar and menu), editor font size, word wrap, auto-save, line ending for new files, and preview and outline visibility. Saved to `settings.json`.
- Auto-save, off by default: saves a file about a second after typing stops. Untitled and read-only documents are never auto-saved.
- Preview features for technical writing:
  - Code blocks highlighted with the same colours as the editor.
  - YAML frontmatter shown as a metadata block.
  - GitHub alerts (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`).
  - Heading anchors, and `#anchor` links that jump within the document.
  - Links to other `.md` files open them; web and mailto links open in the default app.
  - Mermaid diagrams, drawn with strict security and following the theme.
  - KaTeX math (`$…$` and `$$…$$`), where prices like $5 stay plain text.
- Outline sidebar (Ctrl+Shift+O) listing the document's headings and highlighting the current one.

### Changed

- The frontend runs in a plain browser (`npm run dev`) against an in-memory stand-in for the Rust core.
- The end-to-end test covers technical Markdown instead of Japanese and Hindi IME input.

## [0.1.0] - 2026-09-27

The first public beta. It is unsigned, so Windows SmartScreen asks for confirmation.

### Added

- Markdown editing with GFM syntax highlighting, and fenced code blocks highlighted through lazily loaded language packs.
- Live preview rendered in a Web Worker, with tables, task lists, strikethrough and autolinks, scrolled in sync with the editor.
- Local images in the preview, resolved against the file's folder. Remote images are blocked and raw HTML is shown as text.
- Light and dark themes that follow Windows.
- Find and replace.
- Status bar showing line and column, word and character count, line ending and encoding.
- Opening files from the command line and Explorer's "Open with". UTF-8 with or without a BOM, and CRLF or LF line endings, are preserved on save; files in other encodings open read-only.
- Crash-safe saves: a temporary file, a flush, then an atomic rename.
- A Save, Don't save or Cancel prompt before unsaved changes are lost.
- External change detection: a file with no unsaved edits reloads by itself when another program changes it; with unsaved edits, Marky asks whether to reload or keep your version.
- Recent files (Ctrl+R).
- Crash recovery: unsaved changes are saved every 30 seconds and offered back after a crash.
- WCAG 2.2 AA contrast in both themes, and full keyboard access.
- Per-user NSIS installer (no admin prompt), portable ZIP, and a SHA-256 checksum file with every GitHub Release.
