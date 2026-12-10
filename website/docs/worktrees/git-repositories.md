# Worktrees in Git Repositories

Worktrees live in the **Git Repositories** view, next to the branches, tags,
and working tree you already use. Each repository has a **Worktrees** node,
open by default when the repository has linked worktrees. To open the view,
use **Window > Show View > Other > Git > Git Repositories**, or switch to the
**Git** perspective.

<img src={require('@site/static/img/worktrees/worktree-rows-highlights.png').default} alt={"Worktrees node with the main worktree, a bold worktree with the check, one with \">\" (uncommitted changes) and ahead/behind counts, a locked one, and a missing one"} width="233" style={{maxWidth: '100%', height: 'auto'}} />

## What a worktree shows

Each worktree shows its name and branch, the way the view shows a repository:

```
> hotfix-142 [hotfix/142 ↑2 ↓1]
  feature-login [feature/login]
  review-pr-881 [a3f9c1e]
```

- **The worktree's name**, then its branch in brackets (a short commit ID when
  no branch is checked out).
- **↑ and ↓**: commits ahead of and behind the branch's upstream, shown only
  when they differ.
- **`>`**: the worktree has uncommitted changes. Hover to see how many.
- **Bold, with a check on the icon**: the worktree this workspace is on, the
  one its projects come from (see
  [Switch to Worktree](./working-in-a-worktree.md#switch-to-worktree)). Each
  repository has one, even with no projects imported.
- **A small window on the icon**: open in another Eclipse window.
- **A padlock**: locked.
- **Dimmed, with *missing***: the worktree's folder is gone (see
  [Missing worktrees](#missing-worktrees)).

The main worktree is always first. Hover over a worktree for its path, its last
commit, and its state.

{/* TODO: Screenshot of a worktree's tooltip showing its path, uncommitted changes, and last commit. Suggested filename: static/img/worktrees/worktree-tooltip.png. */}

![Screenshot needed: a worktree's tooltip showing its path, uncommitted changes, and last commit](/img/worktrees/todo/worktree-tooltip.svg)

## Always up to date

You don't need to refresh to see work done outside Eclipse, for example by a
coding agent or in a terminal. Each worktree keeps up on its own:

| Done outside Eclipse | Git Repositories shows it |
|---|---|
| A worktree added, removed, moved, locked, or switched to another branch | The list changes within a second or two |
| A commit, `git add`, reset, merge, rebase, or stash | `>` and ↑/↓ within a second or two |
| A fetch, push, or pull | ↑/↓ within a second or two |
| Files edited without any git command | `>` within about 10 seconds |

Worktrees are kept up to date only while they're shown (the Worktrees node is
expanded) and an Eclipse window is active, so nothing runs in the background
while you're in another application. When you come back to Eclipse, they
catch up at once.

In a very large worktree, where checking for changes is slow, Eclipse checks
less often, and the worktree's tooltip says so, for example *Changes checked every
minute*. If a worktree ever looks out of date, select it and press **F5** to
refresh.

## New worktrees

Choose **New Worktree…** from the Worktrees node, a repository, a worktree, or
a branch or tag, or click **New Worktree** on the view's toolbar. See
[New Worktree](./new-worktree.md).

To review a pull request in its own worktree, choose **New Worktree from Pull
Request…** on the Worktrees node or a repository's Worktrees submenu. See
[From a pull request](./new-worktree.md#from-a-pull-request).

## Working with a worktree's branch

Right-click a worktree to work with its branch without opening it first:
commit, pull, push, fetch, merge, rebase, reset, stash, or switch to another
branch. These are the Git commands you already use on a repository; on a
worktree they apply to that worktree.

<img src={require('@site/static/img/worktrees/worktree-row-menu-highlights.png').default} alt={"A worktree's full context menu: Switch to Worktree and Open in New Window, the Git commands for its branch, and the worktree actions"} width="300" style={{maxWidth: '100%', height: 'auto'}} />

- Select a worktree, and the **Git Staging** and **History** views show that
  worktree, as they do for a repository.
- If the worktree is open in another Eclipse window, commands that change its
  files ask first.
- A branch can be checked out in only one worktree at a time. If you try to
  switch to, delete, or rename a branch that another worktree has checked out,
  Eclipse tells you which worktree has it.

## Managing worktrees

These commands are on a worktree's context menu. You
can't remove, move, or lock the main worktree, and you can't remove a
worktree whose projects are open in this window or in another Eclipse window.
You can remove the worktree this workspace is on when none of its projects are
open; the repository then goes back to the main worktree.

### Remove

**Remove…** (or Delete) deletes the worktree's folder. Before anything
happens, the dialog lists what you would lose: uncommitted changes, untracked
files, and commits that aren't on any other branch.

<img src={require('@site/static/img/worktrees/remove-dialog.png').default} alt={"Remove Worktree dialog listing what would be lost (uncommitted changes, untracked files, unpushed commits), with Also delete branch and Also delete its workspace folder"} width="536" style={{maxWidth: '100%', height: 'auto'}} />

- **Also delete branch** deletes the worktree's branch too, if it's merged.
  An unmerged branch is always kept, so its commits aren't lost.
- **Also delete its workspace folder** removes the workspace that
  [Open in New Window](./working-in-a-worktree.md#open-in-new-window) created
  for the worktree.
- Git refuses to remove a worktree with changes or untracked files. Then the
  button reads **Force Remove**, which discards them. They can't be recovered.
- A locked worktree must be unlocked first.

### Move

**Move…** moves the worktree to a new folder,
with its files, uncommitted changes, and branch. The new folder must not exist
yet; missing parent folders are created. Use this rather than moving the folder
yourself, so git keeps track of the worktree.

<img src={require('@site/static/img/worktrees/move-dialog.png').default} alt={"Move Worktree dialog with a new location filled in"} width="472" style={{maxWidth: '100%', height: 'auto'}} />

### Lock and Unlock

**Lock…** keeps git from pruning, moving, or removing a worktree. Lock a
worktree whose folder isn't always available, such as one on a removable or
network drive, so it isn't cleaned up while the drive is disconnected. You can
give a reason, which shows in the worktree's tooltip. **Unlock** lifts the
lock.

<img src={require('@site/static/img/worktrees/lock-dialog.png').default} alt={"Lock Worktree dialog with the reason \"On USB drive\" typed in"} width="504" style={{maxWidth: '100%', height: 'auto'}} />

A locked worktree has a padlock on its icon.

### Clean

**Clean…** deletes files git doesn't track (and, if you choose, ignored
files) from the worktree's folder, after showing you the list. It doesn't
change your branch or committed files. Use it to clear out build leftovers or
scratch files.

<img src={require('@site/static/img/worktrees/clean-dialog.png').default} alt={"The Clean dialog for a worktree, listing untracked files to delete"} width="547" style={{maxWidth: '100%', height: 'auto'}} />

### Prune

**Prune…** on the Worktrees node removes git's records of
[missing worktrees](#missing-worktrees). No files are deleted, and locked
worktrees are left alone.

### Clean Up Merged Worktrees

**Clean Up Merged Worktrees…** on the Worktrees node lists worktrees whose
branch is merged or whose upstream branch is gone, and removes the ones you
tick, with their branches. Worktrees with changes, locked ones, and open ones
are listed but can't be ticked.

<img src={require('@site/static/img/worktrees/clean-up-merged.png').default} alt={"Clean Up Merged Worktrees dialog with two worktrees ticked, others greyed with their reason, and the Remove 2 button"} width="472" style={{maxWidth: '100%', height: 'auto'}} />

### Compare with Main Worktree

**Compare with Main Worktree** shows everything the worktree's branch changed
since it left the main worktree's branch, in the Compare editor. Uncommitted
changes aren't included. With [Inline Diff](/inline-diff/inline-compare)
installed, you can switch it to the inline view.

<img src={require('@site/static/img/worktrees/compare-with-main.png').default} alt={"Compare editor opened by Compare with Main Worktree, titled \"feature/login compared with main\", showing App.java side by side"} width="1043" style={{maxWidth: '100%', height: 'auto'}} />

### More

| Command | What it does |
|---|---|
| **Change Color…** | Picks a linked worktree's [color](./worktree-colors.md). |
| **Copy Path to Clipboard** (Ctrl+C), **Copy Branch Name** | Copy the worktree's folder or branch. |
| **Show In > System Explorer / Terminal** | Opens the worktree's folder. |

## Missing worktrees

A worktree whose folder has been deleted, or is on a drive that isn't
connected, reads **missing**: `wt-x [feature-x] missing`. Use **Prune…** to
clear missing worktrees from git's list. A locked worktree stays (git won't
prune it) and returns to normal when its folder comes back.

<img src={require('@site/static/img/worktrees/missing-and-prune.png').default} alt={"Missing worktree (dimmed, \"missing\"), a locked missing one, and the Prune Worktrees confirmation"} width="786" style={{maxWidth: '100%', height: 'auto'}} />

If a worktree whose projects are open in Eclipse is removed outside Eclipse, a
notification offers to remove those projects from the workspace. Nothing is
deleted: their files are already gone.

## Without git

If git is missing or older than 2.36, the Worktrees node says so, and offers
**Install Git** and **Set Path…**. You can still see worktrees, but not create
or change them.

{/* TODO: Screenshot of the Worktrees node's hint "Git command line not found. Worktrees are read-only." with Install Git and Set Path on its context menu. Suggested filename: static/img/worktrees/no-git.png. */}

![Screenshot needed: the Worktrees node's hint "Git command line not found. Worktrees are read-only." with Install Git and Set Path on its context menu](/img/worktrees/todo/no-git.svg)
