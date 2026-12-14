# Inline Compare

Inline Compare displays an Eclipse comparison in a single pane, so you can read
changes from top to bottom. Switch between inline and side-by-side views with
one command.

![The same comparison in Eclipse's classic side-by-side view (back) and in Inline Compare (front). The Inline Diff and Side-by-Side buttons switch between them.](/img/inline-compare-modes.png)

## How to use it

1. Open a comparison in Eclipse's Compare Editor.
2. Click **Inline Diff** in the Compare Editor's toolbar to switch to a single pane.
3. Read added lines in green and deleted lines as red gaps. Use the floating
   navigator to move between changes.
4. Click **Side-by-Side** (the same button) to return to the two-pane view.

The inline view keeps syntax coloring and matches your editor's theme and font.

The [focus tools](./live-review.md#focusing-on-what-matters) from Live Review work here too: hide changes, filter whitespace-only changes with **¶**, and dim changes not in focus.

## Changes only

In the inline view, click the **Changes only** toggle on the navigator to hide
the unchanged lines and read just the changes, with a few lines of context
around each one. Hidden lines become bars, such as **⋯ 53 unchanged lines ⋯**,
that you expand as in [Live Review](./live-review.md#show-changes-only).
Switching back to side-by-side shows every line again.

Changes only is off by default in the Compare Editor. Inline Diff remembers
your last choice for the next comparison, and you can set the default in the
[preferences](#preferences).

{/* TODO: screenshot: an inline Compare editor with Changes only on. */}

## The navigator and menus

The floating navigator's **⋮** button lets you show or hide changes and open
Inline Diff settings. In the inline view, right-click the text and choose
**Show Inline Diff Markers (+/-/~)** to mark changed lines in the margin.

## Configuration

The review appearance follows your Eclipse editor settings, including the theme,
font, and line numbers.

### Preferences

Open **General > Compare/Patch > Inline Diff - Compare** in Eclipse preferences.

Enable **Open Compare Editor in inline diff mode by default** to start new
comparisons in the single-pane view.

Enable **Show changes only (collapse unchanged lines) in inline diff mode** to
start inline comparisons with [Changes only](#changes-only) on.

![Inline Diff - Compare preferences showing the options to open the Compare Editor in inline diff mode and to show changes only by default.](/img/inline-compare-prefs.png)

The link on this page opens the [Live Review preferences](./live-review.md#preferences)
for additional editor review settings.
