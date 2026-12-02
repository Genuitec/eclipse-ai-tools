# Changelog

## 1.0.1

*December 2026*

{/* TODO: Set the release date. */}

A maintenance release: fixes for Live Review and Undo, a smaller navigator,
and help links that lead to these docs.

### Fixes

- **Undo restores the baseline exactly:** Undo and Undo All now put back
  replaced blank lines and a last line with no final newline, and keep the
  file's line endings. If a change can't be undone, the file and the change
  are left as they were instead of the change silently disappearing.
- **Undo against Last Saved no longer saves the file:** when Undo brings the
  editor back to the last-saved text, the editor is marked clean instead of
  being saved again.
- **File encodings:** Live Review reads the Git HEAD, last-saved, and history
  baselines in the file's own encoding, so files that are not UTF-8 no longer
  show every line with a non-ASCII character as changed.
- **One file in two editors:** change highlights no longer drift out of place
  when the same file is open in two editors.
- **Several windows:** closing an editor in any workbench window now ends its
  review, so reviews no longer linger after their editor is gone.
- **Steadier refresh:** Live Review computes diffs as cancellable background
  jobs and applies only the newest one, so an older diff can no longer paint
  over a newer one while you type.

### Improvements

- **Compact navigator:** the floating navigator is shorter and lighter, and the
  per-change popups take less room.
- **Help links:** help and feedback links in Inline Diff now open these docs and
  the [Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).
- Inline Diff is now covered by automated tests run on every change, against
  Eclipse 2025-03, the latest Eclipse release, and the next milestone.

## 1.0.0

*November 2026*

{/* TODO: Set the release date. */}

First production release. For the first time, Eclipse gets a true inline diff:
in the Compare editor and in every text editor.

### Review tools

- **Live Review:** review uncommitted changes inline in any Eclipse text editor,
  against Git HEAD, the last saved version, or any point in the file's history.
- **Inline Compare:** switch Eclipse's Compare Editor between side-by-side and a
  single-pane inline view, or make inline the default.
- **Time Machine:** explore past file versions on a timeline without changing
  your editor buffer or the file on disk.

### Focus tools

- **Hide changes:** hide a change you've checked with one click, or Alt+click to
  hide every other change. Hidden changes leave a margin marker; **N hidden** on
  the navigator shows them all again.
- **Hide whitespace-only changes:** the **¶** toggle on the navigator filters out
  re-indents, trailing spaces, and blank-line edits, with a preference to hide
  them by default.
- **Dim Changes Not in Focus:** draw every change except the current one in
  faint colors.
- **Word highlighting** within replaced lines.

### Navigator and menus

- A floating navigator with **Undo** per change and **Undo All**, the ¶ filter,
  hidden-change count, and a **⋮** menu. Drag it anywhere; double-click to reset.
- The navigator and its **⋮** menu also appear in the Compare Editor and the
  Time Machine viewer.
- The Inline Diff menu is available from the navigator, the status bar, and
  **Edit > Inline Diff**.

### Look and settings

- Light and dark theme support for the navigator, change widgets, and Time Machine.
- Syntax coloring, line numbers, and change markers in every view.
- A top-level **Inline Diff** preference page that links to all Inline Diff
  settings.

Share feedback and report issues on the
[Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).
