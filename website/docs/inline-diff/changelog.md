# Changelog

## 1.1.0

*Dec 17, 2026*

Changes only: hide the unchanged lines and read just what changed, in the
editor, the Compare editor, and Time Machine. Also in this release, choose how
strong the diff colors are, and Undo now stays with the change while you scroll.
See [What's New](./whats-new.md) for a tour.

- **Changes only:** collapse the unchanged lines so only the changes and a few
  lines around them show. Each hidden stretch becomes a bar, such as
  "⋯ 87 unchanged lines ⋯", that gets taller the more lines it hides.
  - Turn it on with the new toggle on the navigator, the **Show Changes Only**
    command (**Ctrl+Alt+.**, or **Cmd+Alt+.** on macOS), or the **⋮** menu.
  - Works in every text editor, including editors with folding turned off,
    in the inline Compare editor, and in the Time Machine viewer.
  - Click a bar's expand icon to show 10 more lines at each end.
    **Shift+click** the icon or double-click the bar to show the whole
    stretch. The text you are reading stays where it is on screen.
  - Off by default in editors and the Compare editor, on by default in Time
    Machine. Each remembers your last choice.
  - New preferences set the default for editors and the Compare editor, and
    how many lines of context to keep around each change (0, 3, 5, or 10;
    3 by default).
- **Diff color intensity:** choose **Subtle**, **Standard**, or **Strong**
  diff colors from the new **Diff Colors** submenu in every Inline Diff menu,
  or in the preferences. Standard keeps the colors you know. Open reviews
  repaint right away.
- **Undo follows the text:** the **Undo** button beside a change now moves
  with the change when you scroll, and stays at the top of a large change
  while you read through it.
- When the last change in a file goes away, Changes only shows every line
  again.
- The editor's hover (Javadoc, problems) no longer opens over an
  unchanged-lines bar or over deleted lines.

## 1.0.1

*Dec 3, 2026*

A quality update with fixes for Live Review, Undo, and the Compare editor, and a
more compact navigator.

- **More reliable Undo:** Undo puts back exactly the text you had, and undoing
  to the last-saved version no longer saves the file again.
- **Files in any encoding:** Live Review compares files that aren't UTF-8
  correctly, instead of marking lines with accented or other non-ASCII
  characters as changed.
- **Accurate highlights:** changes stay in place when a file is open in two
  editors or in more than one window, and while you type.
- **Inline Compare:** the Compare editor no longer opens with the first change
  selected, and shows the right version for files whose names contain "Index".
- **Compact navigator:** the navigator and the per-change popups are shorter and
  lighter.
- Help links open this documentation and the
  [Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).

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
