# Changelog

All notable changes to this Total Commander look-alike fork are documented here.
Only the fork's own changes on top of upstream Double Commander are listed; for the
upstream history see the
[upstream releases](https://github.com/doublecmd/doublecmd/releases).

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Version scheme: `<upstream-base>-tc.<n>` - the Double Commander base version plus a
fork revision counter.

## [Unreleased]

## [1.3.0-tc.17] - 2026-12-20

### Fixed
- German Tabs and ☆-Tabs menus: no duplicate accelerators any more (O, S), and
  all entries incl. Tab options have a letter (e.g. Alt+T,V previous tab,
  Alt+T,P save tabs to file, Alt+T,D close duplicate tabs).

### Added (via upstream merge)
- Copy dialog (F5): "Copy to all selected folders/links" - copies into every folder
  selected in the target panel (German: "In alle markierten Ordner/Links kopieren").
  Sits above the fork's "Keep directory structure (flat view)" checkbox.
- Switch tabs with the mouse wheel (Windows).

### Changed (via upstream merge)
- Non-blocking file views, continued: WCX, WDX, WLX, DSX and WFX plugins load on
  background threads; WFX plugins can run commands in the background (FTP plugin).

### Fixed (via upstream merge)
- WFX move no longer removes the source folder when files are left in it.
- Drag and drop: modifier keys released with the mouse button are respected;
  right-click drag shows the context menu again.
- Crash on Right arrow in a directory without files; several FileView threading
  crashes and deadlocks.
- Wrong text colours on tabs/menus after a dark/light theme switch (Qt 5/6).

### Internal
- Merged upstream Double Commander up to `c8da70d6a` (51 commits on top of tc.16);
  one conflict in the copy/move options dialog resolved by keeping both checkboxes.

## [1.3.0-tc.16] - 2026-12-13

### Changed
- German main menu aligned with Total Commander (WCMD_DEU.MNU): TC accelerators
  and wording in Dateien, Markieren, Befehle, Netzwerk, Ansicht, Konfigurieren
  (Alt+K) and Hilfe, e.g. Alt+D,P/E packen/entpacken, Alt+M,D/E alle/keine markieren,
  Alt+B,F Fenster tauschen, Alt+A,K/L Kurz/Lang. Fork-only entries got free
  letters, no letter is used twice per menu; "☆-Tabs" moved to Alt+S.
  German language file only.

## [1.3.0-tc.15] - 2026-12-13

### Fixed
- German Files menu: Alt+D, V opens "Vergleiche nach Inhalt" again (TC style).

### Changed
- Files menu: "Create Directory" entry hidden, as in Total Commander (F7 does it);
  frees V in the German menu.

### Changed (via upstream merge)
- Non-blocking directory loading: changing directories (incl. history, address bar,
  path header, Left arrow to parent) and loading WFX plugins now run in a background
  thread, so the UI no longer freezes on slow file sources.
- Faster file list and file properties loading (improved hash lists).

### Added (via upstream merge)
- libffmpegthumbnailer v5 support for video thumbnails (Linux).

### Fixed (via upstream merge)
- Executing files, commands and external tools in the external terminal.
- File associations: icon path can be changed and removed again.
- MultiArc: correct exit code, no over-wide error message box.
- FTP: empty path passed to FsFindFirstW.
- DateTimePicker manual input; wrong DragOver result (Qt).

### Internal
- Merged upstream Double Commander up to `7282ab288` (53 commits on top of tc.14),
  no conflicts. New unit `uthreadcoordinator.pas`.

## [1.3.0-tc.14] - 2026-11-30

### Changed (via upstream merge)
- Ctrl+Shift+C (copy full names) now belongs to the file panel, no longer clashing
  with the built-in terminal.
- Ctrl+G (jump to position) moved to hotkey list version 74, because upstream now
  uses version 73; existing configs get Ctrl+G added again if missing.

### Added (via upstream merge)
- Lua scripting: SysUtils.RunCommand and SysUtils.EscapeStr.

### Fixed (via upstream merge)
- File panel reload after file system changes is non-blocking and more reliable.
- cm_ShowCmdLineHistory with hidden command line; consistent name sorting in
  Open With and Synchronize Directories.

### Internal
- Merged upstream Double Commander up to `8b6da5e44` (47 commits on top of tc.13). One
  conflict in `uglobs.pas`: upstream took hotkey version 73, fork's Ctrl+G moved to 74.

## [1.3.0-tc.13] - 2026-11-16

### Added (via upstream merge)
- Change Attributes dialog: "Advanced..." section; load attributes from the file under
  the cursor or from a file in the clipboard.
- Built-in terminal: split terminal window layout; new "Terminal mode" option in
  Options > Layout (single shared terminal / per panel / per tab).
- Viewer: faster painting of large images, image scaling via the Image32 library.
- Delete: new options to confirm deleting read-only and hidden/system files (both on
  by default).
- Better captions/hints for panel tabs of archives, Stash, search results and iCloud.

### Fixed (via upstream merge)
- Built-in terminal starts in the correct directory on Windows.
- Memory leak in reading the file name from the clipboard; drag and drop on toolbars
  under Wayland; viewer repaint after mirroring an image.

### Internal
- Merged upstream Double Commander up to `da9dc1b47` (47 commits, 80 files). One conflict
  in `foptionslayout.lfm`: upstream's new `rgTermMode` shifted the tab order, so the fork's
  "Show file position index in footer" checkbox now has TabOrder 22.

## [1.3.0-tc.12] - 2026-11-10

### Added (via upstream merge)
- Search dialog: "Add to Stash" can now open the Stash afterwards (with confirmation).
- Synchronize Directories: auto-size columns by double-clicking a column border; last
  column fills the grid; long directory names may span multiple columns.
- Hebrew translation; better tab titles for special locations.

### Fixed (via upstream merge)
- Synchronize Directories: progress bar display; "compare by content" of huge files can be
  aborted quickly; less I/O when the two folders overlap little.
- Wrong cursor position in archives (Brief view); opening files from archives in flat view
  subfolders; selected-file count after cm_MarkPlus in search duplicates.

### Internal
- Merged upstream Double Commander up to `b33d3b3f3` (61 commits, conflict-free, 83 files):
  SyncDirs refactoring, Qt6/Wayland/macOS fixes, MultiArc, translations. Upstream removed
  `doc/changelog.txt` - links now point to the upstream releases page.

## [1.3.0-tc.11] - 2026-10-29

### Fixed (via upstream merge)
- Dark mode: selected items in list boxes and combo box drop-downs are readable again.
- Synchronize Directories: grid and status bar now update correctly after an aborted
  "compare by content" or delete; correct file counts; "only selected" works across file sources.

### Internal
- Merged upstream Double Commander up to `592412a84` (21 commits, conflict-free, 8 files):
  SyncDirs state/progress refactoring, memory-leak fixes, PT/RU translations, release workflow.

## [1.3.0-tc.10] - 2026-10-22

### Changed
- Synchronize Directories colors are back to the Double Commander defaults (red/green/
  blue, green directory selection). Reverts the Okabe-Ito palette from tc.8 and the
  yellow directory selection from tc.9: violet text on the blue selection bar was unreadable.

## [1.3.0-tc.9] - 2026-10-22

### Added (via upstream merge)
- Synchronize Directories: "Copy file properties" from the popup menu, with selectable
  properties, UAC support and Ignore/Abort on errors.
- Synchronize Directories: "Delete all empty directories" option in the sync confirm
  dialog, done in a single pass; multi-level directory creation (e.g. sync to FTP).
- Search dialog: "Add to Stash" for search results.

### Changed
- Synchronize Directories: the new upstream "Directory Selection" color (selected
  directory row) is yellow #F0E442 (dark theme: #806C00) instead of green, matching
  the colorblind-safe Okabe-Ito palette and keeping the bold row text readable.

### Internal
- Merged upstream Double Commander up to `cb7921913` (162 commits incl. v1.2.9,
  conflict-free, 104 files): SyncDirs model/service split, Swedish translations, fixes
  for multi-file drag & drop and Brief View cursor in archives. Detail in [`changelog.txt`](changelog.txt).

## [1.3.0-tc.8] - 2026-09-04

### Added
- The TC look-alike toolbar now comes ready to use: `default/default.bar` (Total
  Commander `[Buttonbar]` format, 16 commands + 7 separators) is dropped into a fresh
  config and imported by DC on first run - no manual toolbar setup any more.
- Bundled Silk toolbar icons (famfamfam, CC BY 2.5) under `pixmaps/silk/`, referenced via
  `%COMMANDER_PATH%`. The toolbar no longer depends on a local, proprietary
  `C:\totalcmd\WCMICONS.DLL`, so the config is portable between machines.

### Changed
- Synchronize Directories dialog uses the colorblind-safe Okabe-Ito palette instead of
  red/green: orange = copy to right, blue = copy to left (sky blue on dark backgrounds),
  violet = different. Light and dark theme, compiled defaults plus `default/colors.json`.
- Shell icon overlays now shown by default (`gIconOverlays`, Configuration > Icons,
  "Show overlay icons"). Picks up the same Windows shell overlay handlers Explorer uses,
  e.g. TortoiseGit/TortoiseSVN status badges and OneDrive markers.

### Fixed
- German menu entry "Verzeichnisse s&ynchronisieren" got its missing mnemonic back.

### Internal
- Merged upstream Double Commander up to `12fe40c33` (128 commits, conflict-free, 107
  files): new icon-theme unit, reworked Synchronize Directories dialog, MultiArchive/7z
  copy fixes. Upstream detail in [`changelog.txt`](changelog.txt).
- Build wrappers `build-dc.ps1`/`build-dc.cmd` (LAZARUS_HOME 8.3 short path + auto-retry
  on flaky FPC internal compiler errors) and Linux/cross-platform build notes.

## [1.3.0-tc.7] - 2026-06-27

### Added
- Option to show/hide the running file index in the panel footer
  (Configuration > Layout, "Show file position index in footer"; `gShowPositionIndex`,
  default on).
- The fork now ships default config files that are copied into a fresh user config on
  first run (`default/` directory + `CopySettingsFiles` in `src/uglobs.pas`):
  `colors.json` (colorblind-friendly blue marking colors), `shortcuts.scf`,
  `highlighters.xml` and `multiarc.ini`. Machine-specific configs (`doublecmd.xml`,
  `extassoc.xml`) are intentionally not shipped; `multiarc.ini` had its absolute ARJ
  path de-machined (`d:\tools\arj.exe` -> `arj.exe`).

## [1.3.0-tc.6] - 2026-06-25

### Changed
- Separate directory tree (Ctrl+Shift+F8): smarter scrolling when following the
  current path. Vertically the selected node is centred instead of stuck at the
  bottom; horizontally it is oriented direction-aware (deeper -> label toward the
  middle, up -> right edge) so parent folders stay visible in the narrow pane.

## [1.3.0-tc.5] - 2026-06-24

### Added
- XTree "ShowAll" feel: in flat view (Ctrl+B), the separate directory tree
  (Ctrl+Shift+F8) now follows the cursor's directory. The tree also follows into
  hidden folders (when hidden files are shown) and resolves 8.3 short paths
  (`GetLongName`), so it works under `Temp`/`AppData` too.

## [1.3.0-tc.4] - 2026-06-24

### Changed
- Double-clicking the path label now edits the path by default (TC behaviour),
  instead of opening the hot-dir menu (`gDblClickEditPath`). Right-click still
  opens the path edit too.

## [1.3.0-tc.3] - 2026-06-24

### Added
- Copy/move from a flat view (Ctrl+B) can now recreate the relative sub-directory
  structure at the target instead of flattening (XTree-style). Global default in
  Configuration > File operations, plus a per-operation checkbox in the F5/F6 dialog
  shown only for flat-view sources.

## [1.3.0-tc.2] - 2026-06-24

### Changed
- ZIP/ZIPX/JAR now default to the fast `sevenzip.wcx` decoder instead of the slow
  internal `zip.wcx`, removing the multi-second delay when opening/extracting ZIPs
  (`src/platform/udefaultplugins.pas`). Existing configs are migrated on start.

## [1.3.0-tc.1] - 2026-06-23

Baseline of the fork on top of Double Commander 1.3.0.

### Added
- Total Commander look & feel: `Microsoft Sans Serif` panel font, TC gray `[..]`
  up-arrow (`WCMICONS.DLL,15`), compact TC-like rows and toolbar.
- Running file index in the panel footer (position / total) with click-to-jump
  and a `Ctrl+G` shortcut.
- `ALT+B`, `d` accelerator opening the terminal / command-line window from the
  Commands menu.
- Windows build & TC setup guide
  ([`doc/WINDOWS-BUILD-AND-TC-SETUP.md`](doc/WINDOWS-BUILD-AND-TC-SETUP.md)).

### Fixed
- Keyboard navigation no longer dead-stops on menu separators; LCL Win32 owner-draw
  separators are forced back to real `MFT_SEPARATOR`
  (`src/platform/win/uwin32menufix.pas`).
