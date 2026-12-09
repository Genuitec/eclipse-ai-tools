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
    {/* Remove the stamp when 1.0.0 is released (Dec 10, 2026). */}
    <span className="coming-soon-stamp" title="Worktrees for Eclipse 1.0.0 releases on Eclipse Marketplace on Dec 10, 2026.">Coming Soon</span>
  </div>
</div>

You’re halfway through a feature when a production bug comes in. 
With a traditional branch switch, you may need to stash your changes, 
switch branches, wait for a rebuild, then switch back and restore your workspace. 
A Git worktree gives the bug fix its own working directory on a separate branch, 
while your feature stays in its original folder.

**Worktrees for Eclipse** brings Git worktrees into Eclipse, right in the Git
views you already use. Create a worktree in a couple of clicks, switch to it or
open it in its own window. Your opened editors, views and preferences are preserved 
and restored when switching between worktrees. 

<img src={require('@site/static/img/worktrees/overview-hero.png').default} alt={"Eclipse with Git Repositories showing a repository's Worktrees node, an editor, and the status bar chip on a tinted window"} width="1043" style={{maxWidth: '100%', height: 'auto'}} />

{/* TODO: Confirm 1.0.0 pricing and licensing before publication, and say so here. */}

[Install Worktrees for Eclipse](./installation.md)

## What's a worktree?

A Git worktree is an additional working folder linked to the same local repository. 
Each worktree has its own files and checkout, usually on a different branch, while 
sharing the repository’s history. The folder you cloned is the main worktree; 
additional folders are linked worktrees. You don’t need to clone the repository 
or transfer commits between worktrees. A commit is available in the shared repository 
right away. The folder you cloned is the
**main worktree**; the others are **linked worktrees**.

Git has supported worktrees for years. Worktrees for Eclipse brings them into your 
IDE and preserves each worktree’s editors and workspace state:

- **No more stashing.** Uncommitted changes stay in their worktree, ready for you 
  to return to.
- **Avoid repeated branch-switch rebuilds.** Each worktree has its own files 
  and can keep its own build output, depending on your project setup.
- **Work on several branches at once.** Keep a release branch and `main` open side by
  side, run both, and compare their behavior.
- **Safe places to experiment.** Try a refactoring or review a colleague’s branch 
  without changing the files in your current worktree. Remove the extra worktree 
  when you’re done.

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

## Know which worktree you’re working in

The status bar and window title show the active worktree. For an extra visual cue, assign it a color that appears across the Eclipse workbench, making windows for different worktrees easier to distinguish at a glance.

<img src={require('@site/static/img/worktrees/overview-two-windows.png').default} alt={"Two Eclipse windows side by side, one on the main worktree and one tinted for a linked worktree"} width="1579" style={{maxWidth: '100%', height: 'auto'}} />

[Worktree colors](./worktree-colors.md)

## Worktrees and coding agents

Give a coding agent its own worktree and branch. It can make changes there while your working 
copy stays separate. 

While it works, its worktree in Git Repositories [shows its progress](./git-repositories.md#always-up-to-date) 
without a refresh. The `>` indicator appears as soon as it edits files and clears when it has committed everything.

Choose **Compare with Main Worktree** to see everything the worktree’s branch changed. 
With [Inline Diff for Eclipse](/inline-diff/) installed, you can review that comparison inline.

## Feedback and support

Questions, bugs, or ideas? Visit [Getting Help](./getting-help.md)
or the [Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).

Developed independently by [Genuitec](https://genuitec.com).
