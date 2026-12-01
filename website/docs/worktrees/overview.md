---
title: Worktrees for Eclipse
slug: /worktrees/
hide_title: true
description: Git worktrees in Eclipse. Work on several branches at once, each in its own folder, without stashing or rebuilding.
---

import WorktreesIcon from '@site/static/img/worktrees.svg';

<div style={{display: 'flex', alignItems: 'center', gap: '20px', marginBottom: '24px'}}>
  <WorktreesIcon role="img" aria-label="Worktrees for Eclipse product icon" width="128" height="128" style={{flexShrink: 0}} />
  <div style={{display: 'flex', flexDirection: 'column', alignItems: 'flex-start', gap: '14px'}}>
    <h1 style={{margin: 0}}>Worktrees for Eclipse</h1>
    {/* Remove the stamp when 1.0.0 is released (Dec 2, 2026). */}
    <span className="coming-soon-stamp" title="Worktrees for Eclipse 1.0.0 releases on Eclipse Marketplace on Dec 2, 2026.">Coming Soon</span>
  </div>
</div>

You're halfway through a feature and a production bug comes in. Normally you
stash your changes, switch branch, wait for a rebuild, fix the bug, switch
back, and try to remember what you had open. With a worktree, the fix gets its
own folder on its own branch. Your half-finished feature stays exactly where
you left it, editors and all.

**Worktrees for Eclipse** brings git worktrees into Eclipse, right in the Git
views you already use. Create a worktree in a couple of clicks, switch to it or
open it in its own window, and always see which one you're working in.

<img src={require('@site/static/img/worktrees/overview-hero.png').default} alt={"Eclipse with Git Repositories showing a repository's Worktrees node, an editor, and the status bar chip on a tinted window"} width="1043" style={{maxWidth: '100%', height: 'auto'}} />

{/* TODO: Confirm 1.0.0 pricing and licensing before publication, and say so here. */}

[Install Worktrees for Eclipse](./installation.md)

## What's a worktree?

A worktree is a second (or third, or tenth) working folder for the same
repository, each with its own branch checked out. They all share one history,
so there's nothing to clone, push, or fetch between them: a commit made in one
worktree is immediately there in the others. The folder you cloned is the
**main worktree**; the others are **linked worktrees**.

Worktrees have been in git for years, but without IDE support most developers
never used them. They change how you work:

- **No more stashing.** Uncommitted work stays in its own worktree. Leave it
  half-done and come back to it whenever you like.
- **No more rebuilding after every branch switch.** Each worktree keeps its own
  files and build output, so going back is instant.
- **Several branches at once.** Keep a release branch and main open side by
  side, run both, and compare their behavior.
- **Safe places to experiment.** Try a risky refactoring or review a
  colleague's branch without touching your own work, then remove the worktree.

See [Best Practices](./best-practices.md) for when and how to use them.

## Right where you already work with Git

Every repository in the **Git Repositories** view has a **Worktrees** node.
Create a worktree from any branch, tag, or commit. Right-click a worktree to
commit, pull, push, merge, or switch its branch, without opening it first. The
Git Staging and History views follow the worktree you select.

<img src={require('@site/static/img/worktrees/worktrees-node-highlights.png').default} alt={"Git Repositories with a repository's Worktrees node expanded and a worktree's context menu"} width="320" style={{maxWidth: '100%', height: 'auto'}} />

[Use worktrees in Git Repositories](./git-repositories.md)

## Two ways to work in a worktree

- **Switch to Worktree** moves this window's projects into the worktree, in
  place. Eclipse restores your editors for each worktree when you return.
- **Open in New Window** opens the worktree in a second Eclipse window, with
  its own workspace, so you can work on both at once.

<img src={require('@site/static/img/worktrees/open-actions-menu-highlights.png').default} alt={"Worktree context menu with Switch to Worktree and Open in New Window at the top"} width="402" style={{maxWidth: '100%', height: 'auto'}} />

[Work in a worktree](./working-in-a-worktree.md)

## Always know where you are

The status bar, the window title, and an optional worktree color show which
worktree each window is on, so several Eclipse windows never look alike.

<img src={require('@site/static/img/worktrees/overview-two-windows.png').default} alt={"Two Eclipse windows side by side, one on the main worktree and one tinted for a linked worktree"} width="1579" style={{maxWidth: '100%', height: 'auto'}} />

[Worktree colors](./worktree-colors.md)

## Worktrees and coding agents

Worktrees are also the natural way to let a coding agent work on a task
without touching your own working copy: give it a worktree, and review its
branch when it's done. While it works, its worktree in Git Repositories
[shows its progress](./git-repositories.md#always-up-to-date) without a
refresh: `>` appears as soon as it edits files and clears when it has
committed everything.
**Compare with Main Worktree** shows everything a
worktree's branch changed, and with [Inline Diff for Eclipse](/inline-diff/)
installed you can read that comparison inline.

## Feedback and support

Questions, bugs, or ideas? Visit [Getting Help](./getting-help.md)
or the [Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).

Developed independently by [Genuitec](https://genuitec.com).
