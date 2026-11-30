---
title: Worktrees for Eclipse
slug: /worktrees/
hide_title: true
description: Git worktrees in Eclipse. Work on several branches at once, each in its own folder, without stashing or rebuilding.
---

import WorktreesIcon from '@site/static/img/worktrees.svg';

<div style={{display: 'flex', alignItems: 'center', gap: '20px', marginBottom: '24px'}}>
  <WorktreesIcon role="img" aria-label="Worktrees for Eclipse product icon" width="128" height="128" style={{flexShrink: 0}} />
  <h1 style={{margin: 0}}>Worktrees for Eclipse</h1>
</div>

{/* TODO: Replace static/img/worktrees.svg with the final product icon. */}

You're halfway through a feature and a production bug comes in. Normally you
stash, switch branch, rebuild, and later try to remember what you had open.
With a git worktree, the fix gets its own folder on its own branch. Your
half-finished feature stays exactly where you left it.

**Worktrees for Eclipse** brings git worktrees into Eclipse. Create, open,
switch between, and remove worktrees from the Git Repositories view you
already use, and always see which worktree a window is on.

{/* TODO: Screenshot of Eclipse with Git Repositories showing a repository's Worktrees node, an editor, and the status bar chip on a tinted window (this page's hero image). Suggested filename: static/img/worktrees/overview-hero.png. */}

:::info 1.0 Early Access
Worktrees for Eclipse is in early access. Updates arrive through
**Help > Check for Updates**.

Share your feedback in
[Worktrees for Eclipse Early Access](https://github.com/Genuitec/eclipse-ai-tools/discussions/categories/worktrees-early-access).
Your feedback helps shape the production release.
:::

{/* TODO: Confirm early-access pricing and expiry before publication, and say so here as the ChangeReview overview does. */}

[Install Worktrees for Eclipse](./installation.md)

## What's a worktree?

A git repository can have several working folders, called worktrees, each
with its own branch checked out. They share one history: a commit made in one
worktree is immediately visible from the others, with no push or fetch. The
first one, where you cloned the repository, is the **main worktree**; the
others are **linked worktrees**.

## Built into the Git views you know

Worktrees for Eclipse integrates worktrees directly into Eclipse's Git
integration, EGit. Every repository in the Git Repositories view gets a
**Worktrees** node. Create a worktree from any branch, tag, or commit, and use
EGit's own commands (Commit, Pull, Merge, Rebase, Switch To, and more) on each
worktree without opening it first. Git Staging and History follow the
worktree you select.

EGit doesn't yet fully support worktrees on its own. Worktrees for Eclipse
supplements it, so EGit's commands handle worktrees the way git does. See the
technical note [EGit and Worktrees](./egit-and-worktrees.md).

{/* TODO: Screenshot of Git Repositories with a repository's Worktrees node expanded, showing the main worktree, two linked worktrees (one bold with the check), and the row's context menu. Suggested filename: static/img/worktrees/worktrees-node.png. */}

[Use worktrees in Git Repositories](./git-repositories.md)

## Two ways to work in a worktree

- **Switch to Worktree** moves this window's projects into the worktree, in
  place. Your editors for each worktree come back when you return.
- **Open in New Window** opens the worktree in a second Eclipse window, with
  its own workspace, so you can work on both at once.

{/* TODO: Screenshot of a worktree row's context menu with Switch to Worktree and Open in New Window at the top. Suggested filename: static/img/worktrees/open-actions-menu.png. */}

[Work in a worktree](./working-in-a-worktree.md)

## Always know where you are

The status bar, the window title, and an optional worktree color show which
worktree each window is on, so several Eclipse windows never look alike.

{/* TODO: Screenshot of two Eclipse windows side by side, one on the main worktree and one tinted for a linked worktree. Suggested filename: static/img/worktrees/overview-two-windows.png. */}

[Worktree colors](./worktree-colors.md)

## Worktrees and coding agents

Worktrees are also how you let a coding agent work on a task without touching
your own working copy: give it a worktree, and review its branch when it's
done. **Compare with Main Worktree** shows everything a worktree's branch
changed, and with [Inline Diff for Eclipse](/inline-diff/) installed you can
read that comparison inline.

## Feedback and support

Questions, bugs, or ideas? Visit [Getting Help](./getting-help.md)
or the [Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).

Developed independently by [Genuitec](https://genuitec.com).
