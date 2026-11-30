# Worktrees in Git Repositories

Worktrees live in EGit's **Git Repositories** view, next to the branches,
tags, and working tree you already use. Each repository has a **Worktrees**
node, open by default when the repository has linked worktrees.

{/* TODO: Screenshot of a Worktrees node with the main worktree, a bold worktree with the check, one with ">" (uncommitted changes) and ahead/behind counts, a locked one, and a missing one. Suggested filename: static/img/worktrees/worktree-rows.png. */}

## Reading a worktree row

Each row follows EGit's own label style:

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
- **Bold, with a check on the icon**: the worktree open in this window.
- **A small window on the icon**: open in another Eclipse window.
- **A padlock**: locked.
- **Dimmed, with *missing***: the worktree's folder is gone (see
  [Missing worktrees](#missing-worktrees)).

The main worktree is always first. Hover over any row for its path, its last
commit, and its state.

{/* TODO: Screenshot of a worktree row's tooltip showing its path, uncommitted changes, and last commit. Suggested filename: static/img/worktrees/worktree-tooltip.png. */}

## New worktrees

Choose **New Worktree…** from the Worktrees node, a repository, a worktree, or
a branch or tag, or click **New Worktree** on the view's toolbar. See
[New Worktree](./new-worktree.md).

## EGit's commands on a worktree

A worktree's row has the same menu as EGit's repository node, but for that
worktree: **Switch To**, **Commit…**, **Stashes**, **Push**, **Fetch**,
**Pull**, **Merge…**, **Rebase…**, **Reset…**, **Rename Branch…**,
**Clean…**, and more, in EGit's order. They're EGit's own commands, with
EGit's dialogs, results, and saved logins. On the main worktree's row they do
exactly what the repository node does.

{/* TODO: Screenshot of a linked worktree row's full context menu, with EGit's commands (Switch To, Commit, Pull, Merge) and the worktree actions. Suggested filename: static/img/worktrees/worktree-row-menu.png. */}

- **Projects** works for the worktree open in this window.
- If your EGit version is newer than this release supports, commands that
  depend on it are disabled and their tooltip says why. See
  [EGit and Worktrees](./egit-and-worktrees.md).
- If the worktree is open in another Eclipse window, commands that change its
  files ask first.
- Worktrees for Eclipse never force-pushes.

Selecting a worktree row also points EGit's **Git Staging** and **History**
views at that worktree, as selecting a repository does.

## Managing worktrees

| Command | What it does |
|---|---|
| **Remove…** (Delete) | Deletes the worktree's folder. The dialog lists what would be lost first: uncommitted changes, untracked files, and commits that aren't on any other branch. Tick **Also delete branch** to delete a merged branch too. If git refuses because of changes, **Force Remove** discards them. |
| **Move…** | Moves the worktree to a new folder. |
| **Lock… / Unlock** | Keeps git from pruning, moving, or removing a worktree, for example one on a removable drive. You can give a reason. |
| **Prune…** | On the Worktrees node: removes git's records of missing worktrees. No files are deleted, and locked worktrees are left alone. |
| **Clean Up Merged Worktrees…** | On the Worktrees node: lists worktrees whose branch is merged or whose upstream branch is gone, and removes the ones you tick, with their branches. Worktrees with changes, locked ones, and open ones are listed but can't be ticked. |
| **Compare with Main Worktree** | Shows everything the worktree's branch changed since it left the main worktree's branch, in the Compare editor. With [Inline Diff](/inline-diff/inline-compare) installed you can switch it to the inline view. |
| **Change Color…** | Picks a linked worktree's [color](./worktree-colors.md). |
| **Copy Path to Clipboard** (Ctrl+C), **Copy Branch Name** | Copy the worktree's folder or branch. |
| **Show In > System Explorer / Terminal** | Opens the worktree's folder. |

You can't remove, move, or lock the main worktree, and you can't remove a
worktree that's open in this window or another one.

{/* TODO: Screenshot of the Remove Worktree dialog listing what would be lost (uncommitted changes, untracked files, unpushed commits), with Also delete branch and Also delete its workspace folder. Suggested filename: static/img/worktrees/remove-dialog.png. */}

{/* TODO: Screenshot of the Clean Up Merged Worktrees dialog with two worktrees ticked, others greyed with their reason, and the Remove 2 button. Suggested filename: static/img/worktrees/clean-up-merged.png. */}

{/* TODO: Screenshot of the Compare editor opened by Compare with Main Worktree, titled "branch compared with main", in Inline Diff's inline view. Suggested filename: static/img/worktrees/compare-with-main.png. */}

## Missing worktrees

A worktree whose folder has been deleted, or is on a drive that isn't
connected, reads **missing**: `wt-x [feature-x] missing`. Use **Prune…** to
clear missing worktrees from git's list. A locked worktree stays (git won't
prune it) and returns to normal when its folder comes back.

{/* TODO: Screenshot of a missing worktree row (dimmed, "missing"), a locked missing one, and the Prune Worktrees confirmation. Suggested filename: static/img/worktrees/missing-and-prune.png. */}

If a worktree whose projects are open in Eclipse is removed outside Eclipse, a
notification offers to remove those projects from the workspace. Nothing is
deleted: their files are already gone.

## Without git

If git is missing or older than 2.36, the Worktrees node says so, and offers
**Install Git** and **Set Path…**. You can still see worktrees, but not create
or change them.

{/* TODO: Screenshot of the Worktrees node's hint row "Git command line not found. Worktrees are read-only." with Install Git and Set Path on its context menu. Suggested filename: static/img/worktrees/no-git.png. */}
