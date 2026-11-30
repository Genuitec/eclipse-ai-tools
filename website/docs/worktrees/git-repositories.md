# Worktrees in Git Repositories

Worktrees live in EGit's **Git Repositories** view, next to the branches,
tags, and working tree you already use. Each repository has a **Worktrees**
node, open by default when the repository has linked worktrees.

<img src={require('@site/static/img/worktrees/worktree-rows.png').default} alt={"Worktrees node with the main worktree, a bold worktree with the check, one with \">\" (uncommitted changes) and ahead/behind counts, a locked one, and a missing one"} width="233" style={{maxWidth: '100%', height: 'auto'}} />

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

![Screenshot needed: a worktree row's tooltip showing its path, uncommitted changes, and last commit](/img/worktrees/todo/worktree-tooltip.svg)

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

<img src={require('@site/static/img/worktrees/worktree-row-menu.png').default} alt={"Linked worktree row's full context menu, with EGit's commands (Switch To, Commit, Pull, Merge) and the worktree actions"} width="300" style={{maxWidth: '100%', height: 'auto'}} />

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

These commands are on a worktree's context menu, after EGit's commands. You
can't remove, move, or lock the main worktree, and you can't remove a
worktree that's open in this window or in another Eclipse window.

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

**Move…** (F2 in the Git Worktrees view) moves the worktree to a new folder,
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

**Clean…** is EGit's Clean, for this worktree: it deletes files git doesn't
track (and, if you choose, ignored files) from the worktree's folder, after
showing you the list. It doesn't change your branch or committed files.

<img src={require('@site/static/img/worktrees/clean-dialog.png').default} alt={"EGit's Clean dialog for a worktree, listing untracked files to delete"} width="547" style={{maxWidth: '100%', height: 'auto'}} />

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

<img src={require('@site/static/img/worktrees/missing-and-prune.png').default} alt={"Missing worktree row (dimmed, \"missing\"), a locked missing one, and the Prune Worktrees confirmation"} width="786" style={{maxWidth: '100%', height: 'auto'}} />

If a worktree whose projects are open in Eclipse is removed outside Eclipse, a
notification offers to remove those projects from the workspace. Nothing is
deleted: their files are already gone.

## Without git

If git is missing or older than 2.36, the Worktrees node says so, and offers
**Install Git** and **Set Path…**. You can still see worktrees, but not create
or change them.

{/* TODO: Screenshot of the Worktrees node's hint row "Git command line not found. Worktrees are read-only." with Install Git and Set Path on its context menu. Suggested filename: static/img/worktrees/no-git.png. */}

![Screenshot needed: the Worktrees node's hint row "Git command line not found. Worktrees are read-only." with Install Git and Set Path on its context menu](/img/worktrees/todo/no-git.svg)
