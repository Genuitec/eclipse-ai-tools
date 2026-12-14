# Live Review

Live Review shows your uncommitted changes directly in the text editor you are
working in. Use it to check your own edits, or an AI agent's, before committing.
It works in every Eclipse text editor, for any language.

![Live Review in Eclipse showing inline additions, deletions, a hidden change's margin marker, and the floating change navigator with Undo All, the whitespace filter, and the hidden-change count.](/img/live-review.png)

{/* TODO: Retake once the navigator shows "1 hidden" in full (currently cut off as "1 hidd..."). */}

## How to use it

1. Open the file you want to review.
2. Click **Show Changes** in the Eclipse status bar.
3. Read the changes top to bottom, or use the floating navigator to step
   through them.
4. Use **Undo** beside a change to restore that change's original text.

Click the status bar item again to turn off the review. Use **Refresh Changes**
to recompute the comparison after the file changes.

### Reading changes

- **Green backgrounds** mark added lines.
- **Red gaps** mark deleted lines, shown where they used to be.
- **Word highlighting** picks out the exact words that changed within a
  replaced line.
- **Change markers** (+, -) in the left margin identify changed lines.

Syntax coloring stays visible, and the review matches your editor's theme,
font, and line numbers. Inline Compare and Time Machine use the same display.

## Undoing changes

The **Undo** button beside the current change restores that change to the
baseline's text; the rest of your edits stay as they are. **Undo All** on the
navigator does the same for every visible change.

**Undo** moves with its change when you scroll. In a change taller than the
editor, it stays at the top of the editor while you read through the change,
so you can undo it without scrolling back to where it starts.

{/* TODO: screenshot: Undo pinned to the top of a large change, scrolled part way through it. */}

## Focusing on what matters

Large diffs are easier to read when you can set changes aside or bring one
forward.

### Show changes only

Turn on **Changes only** to hide the unchanged lines and keep only the changes,
with a few lines of context around each one. Use any of these:

- Click the **Changes only** toggle on the navigator, beside **¶**.
- Press **Ctrl+Alt+.** (**Cmd+Alt+.** on macOS).
- Choose **Show Changes Only** from the Inline Diff menu.

![Live Review with Changes only on: the changes with three lines of context, and bars such as "15 unchanged lines" in place of the hidden lines.](/img/changes-only-editor.png)

Each stretch of hidden lines becomes a bar that says how many lines it hides,
such as **⋯ 53 unchanged lines ⋯**. The more lines a bar hides, the taller it
is, so large unchanged regions stand out at a glance. To see hidden lines:

- Click the expand icon at the bar's left to show 10 more lines at each end of
  the stretch. Point at the icon to see this as a tip.
- **Shift+click** the icon, or double-click the bar, to show every line it hides.
- Right-click the bar and choose **Expand Unchanged Lines** to show them all.

The text you are reading stays where it is on screen when lines open or close.
Click the toggle again to show every line.

Changes only works in Eclipse's text editors whether or not their folding is
turned on, and leaves your folding settings as they are. In the rare editor
that can't hide lines, the toggle is disabled and its tip says why. It only changes
the view: your file is unchanged. When the last change goes away (for example,
after **Undo All**), every line shows again.

Changes only is off by default, and Inline Diff remembers your last choice for
the next editor you review. To change the default or the number of context
lines (0, 3, 5, or 10; 3 by default), see [Preferences](#preferences).
[Inline Compare](./inline-compare.md#changes-only) and
[Time Machine](./time-machine.md#changes-only) offer Changes only too.

### Hide a change

Point at a change and click the small **minimize** icon in its top-right corner
to hide it. **Alt+click** the icon to hide every *other* change instead, so
only the one you are reading remains. Clicking a change's marker in the left
margin hides it too.

A hidden change leaves a dotted marker in the left margin. Hover over the marker to
see how many lines were added and removed, and click it to show the change
again. The navigator counts hidden changes: click **N hidden** to show them
all. Hiding only affects the view; your file is unchanged.

### Hide whitespace-only changes

Re-indented code, trailing spaces, re-wrapped lines, and blank-line changes can
bury the edits that matter. Click **¶** on the navigator to hide changes that
only touch whitespace; the number beside it counts them. Click **¶** again, or
a whitespace-only change's margin marker, to show them.

To hide whitespace-only changes every time a review starts, turn on **Hide
whitespace-only changes by default** in the preferences. It is off by default,
because whitespace matters in some languages, such as Python, YAML, and
Makefiles.

### Dim changes not in focus

Turn on **Dim Changes Not in Focus** in the Inline Diff menu to draw every
change except the one you are working on in faint colors. The focused change
is the one at the caret, under the pointer, or selected with the navigator.
When none is, the navigator's current change stays at full strength, so there
is always one change you can read.

![Focus dimming: the change being read is at full strength while the others are drawn faintly.](/img/live-review-dim.png)

## The navigator

The floating navigator at the bottom of the editor shows where you are
(for example **2 of 5**), with arrows to move to the previous or next change.
It also has:

- **Undo All**, while there are changes and the file is editable.
- **¶**, the whitespace-only filter.
- The **Changes only** toggle, which hides the unchanged lines.
- **N hidden**, shown while changes are hidden; click to show them all.
- **⋮**, which opens the Inline Diff menu. Right-clicking the navigator opens it too.

Drag the navigator to move it; double-click it to put it back.

## The Inline Diff menu

Open the menu from the navigator's **⋮**, by right-clicking the **Changes**
status bar item, or from **Edit > Inline Diff**. It has:

- **Show Changes** / **Hide Changes** and **Refresh Changes**.
- The baselines (below).
- **Show Change Markers (+/-)**, which shows or hides the +/- markers in the left margin.
- **Dim Changes Not in Focus**.
- **Show Changes Only**.
- **Diff Colors**, a submenu with **Subtle**, **Standard**, and **Strong**.
- **Preferences...**, **Online Documentation**, and **Getting Help**.

![The Inline Diff menu opened from the navigator, showing Hide Changes, the baselines, Show Change Markers, Dim Changes Not in Focus, Preferences, and help links.](/img/review-ctx-menu.png)

### Choose a baseline

A baseline is the version you compare your current content against.

| Baseline | Shows |
|---|---|
| **Compare with Git HEAD** | Changes since the last commit, including unsaved edits. |
| **Compare with Last Saved** | Unsaved changes relative to the file on disk. |
| **Compare with History...** | Opens [Time Machine](./time-machine.md) to explore earlier versions. |

## Preferences

Select **Preferences...** from the Inline Diff menu, or open
**General > Editors > Text Editors > Inline Diff - Live Review** in Eclipse
preferences. The top-level **Inline Diff** preference page links to all
Inline Diff settings.

![The Inline Diff preference page linking to the Live Review, Time Machine, and Compare settings, the online documentation, and help.](/img/inline-diff-prefs-hub.png)

{/* TODO: Replace with a screenshot from the new build (fixes "a files history" to "a file's history"). */}

![Live Review preferences showing the default baseline, word highlighting, focus dimming, diff color intensity, whitespace-only filtering, Changes only and its context lines, change markers, navigation, and automatic refresh settings.](/img/live-review-prefs.png)

Use this page to choose the default baseline and adjust:

- Word highlighting within replaced lines.
- Dimming changes other than the one in focus.
- **Diff color intensity** (see below).
- Hiding whitespace-only changes by default.
- **Show changes only (collapse unchanged lines) when an editor enters diff
  mode**, and the **Lines of context kept around changes in Changes only**
  (0, 3, 5, or 10).
- Change markers in the editor's left margin.
- Automatic navigation to the next change after **Undo**.
- Automatic refresh after editing, and the refresh delay in milliseconds.

Use the **Annotations** link on this page to configure change colors and decorations.

### Diff color intensity

Choose how strongly changes are colored: **Subtle**, **Standard** (the
default), or **Strong**. Each has its own colors for light and dark themes.
Set it from the **Diff Colors** submenu in any Inline Diff menu (the
navigator's **⋮**, the **Changes** status bar item, **Edit > Inline Diff**,
or the Compare Editor's **Inline Diff** button menu), or with **Diff color
intensity** on this page. Every open review repaints right away: editors,
Compare, and Time Machine.

![The same change drawn with the Subtle, Standard, and Strong diff colors.](/img/diff-colors.png)

{/* TODO: screenshot: the Diff Colors submenu open in the navigator's ⋮ menu. */}
