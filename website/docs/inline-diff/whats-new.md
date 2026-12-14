---
title: What's New
description: The highlights of the latest Inline Diff for Eclipse release.
---

{/*
  This page covers the current release only. For each release:
  1. Replace the version, date, intro and sections below with the new release's highlights.
  2. Keep one section per headline feature: a screenshot, two or three sentences,
     and a link to the page that explains it.
  3. Add the full list of changes to the Changelog; older releases live there.
  Screenshots come from DocsScreenshotTest in the ChangeReview repo
  (run it with -Ddocs.shots=<dir>).
*/}

# What's new in Inline Diff 1.1.0

*Released Dec 17, 2026*

This release is about reading less to review more. Hide the unchanged lines
and see only what changed, tune how strong the diff colors are, and keep
**Undo** in reach while you scroll. For every change in this release and
earlier ones, see the [Changelog](./changelog.md).

## Changes only

Turn on **Changes only** and Inline Diff hides the unchanged lines, keeping
only the changes and a few lines around each one. Every hidden stretch becomes
a bar that says how many lines it holds, and grows taller the more it hides, so
a long file reads as a short list of changes.

![Live Review with Changes only on: two changes with their context, and bars marking the unchanged lines hidden between them.](/img/changes-only-editor.png)

Click the toggle on the navigator, press **Ctrl+Alt+.** (**Cmd+Alt+.** on
macOS), or choose **Show Changes Only** from the **⋮** menu. Click a bar's
expand icon to show 10 more lines at each end, or double-click the bar to show
them all.

Changes only works in every text editor, in the inline
[Compare editor](./inline-compare.md#changes-only), and in
[Time Machine](./time-machine.md#changes-only), where it is on by default.
[Learn more about Changes only](./live-review.md#show-changes-only).

## Diff color intensity

Choose how strongly changes are colored: **Subtle**, **Standard**, or
**Strong**. Subtle keeps a busy diff calm; Strong makes every change stand out
on a bright screen or a projector. Pick one from the new **Diff Colors**
submenu in any Inline Diff menu, and every open review repaints right away.

![The same change in the Subtle, Standard, and Strong diff colors.](/img/diff-colors.png)

[Learn more about diff colors](./live-review.md#diff-color-intensity).

## Undo follows the text

The **Undo** button beside a change now moves with the change as you scroll.
In a large change it stays at the top of the editor while you read through,
so you can undo the change without scrolling back to where it starts.

{/* TODO: screenshot: Undo pinned to the top of a large change, scrolled part way through it. */}

[Learn more about undoing changes](./live-review.md#undoing-changes).

## Share your feedback

Tell us what you think on the
[Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).
