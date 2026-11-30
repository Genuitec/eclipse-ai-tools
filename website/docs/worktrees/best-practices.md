# Best Practices

If you've never used worktrees, this page shows where they help most and how
to keep them tidy. The short version: **one task, one worktree, one branch**,
and remove the worktree when the branch is merged.

## When to reach for a worktree

| Situation | What to do |
|---|---|
| **An urgent fix comes in** while you're mid-feature | Create a worktree from the release branch (for example `hotfix-142` from `release/4.2`), and [Switch to Worktree](./working-in-a-worktree.md#switch-to-worktree). Your feature's changes and editors wait for you in the main worktree. |
| **Reviewing a colleague's branch or pull request** | Create a worktree from their remote branch, run it, read it, then remove it. Your own branch is never touched. |
| **Working on two lines at once**, such as a release branch and main | Give each its own worktree and use [Open in New Window](./working-in-a-worktree.md#open-in-new-window), so both stay open side by side. |
| **Comparing behavior** between two versions | Run each from its own worktree at the same time. |
| **An experiment or risky refactoring** | Do it in a worktree. If it doesn't work out, remove the worktree and its branch; nothing else changes. |
| **Letting a coding agent work on a task** | Give the agent its own worktree, then review its branch with [Compare with Main Worktree](./git-repositories.md#compare-with-main-worktree). |

A worktree isn't worth it for a quick change on the branch you're already on,
or when you have no uncommitted work and just need another branch for a
minute: switching branches is fine then.

## Organize your worktrees

- **Name the worktree after its branch.** New Worktree suggests this
  (`feature/login` becomes `feature-login`), and it makes the Git Repositories
  view, the status bar, and the window title easy to read.
- **Keep them together, next to the repository.** The default location,
  `../<repository>.worktrees/<name>`, keeps every worktree of a repository in
  one folder and out of the repository itself. Change it once in the
  preferences if you prefer another place.
- **Copy your local files automatically.** Add a
  [`.worktreeinclude`](./new-worktree.md#copy-local-files) file listing files
  git doesn't track but you need to run the project, such as `.env` or local
  settings. Every new worktree then starts ready to run.
- **Let colors tell windows apart.** With several windows open, each linked
  worktree gets its own [color](./worktree-colors.md). Pick memorable ones for
  worktrees you keep for a long time, such as a release branch.

## Choose how to open a worktree

- **Switch to Worktree** is best for short detours: a hotfix, a quick review.
  Your workspace, perspectives, and other repositories' projects stay as they
  are, and your editors come back when you switch back.
- **Open in New Window** is best for work that lasts days, or when you want to
  run or compare two branches at the same time.
- Set what double-click does under **Window > Preferences > Version Control
  (Team) > Git > Worktrees**, so the one you use most is one click away.

## Don't stash, just leave it

Uncommitted changes belong to their worktree. You don't need to stash or
commit before switching to another worktree; your changes are still there when
you come back. Only unsaved editors need saving first, and Eclipse asks.

## Mind your builds

- Each worktree has its own build output, so switching back is fast, but the
  **first build in a new worktree** takes as long as a fresh checkout.
- Maven and Gradle projects are imported automatically when you switch to or
  open a worktree.
- Worktrees share the repository's history, so they don't copy it: a new
  worktree only adds the project's files and its build output to your disk.

## Keep things tidy

- **Remove a worktree when its branch is merged.** Use
  [Clean Up Merged Worktrees](./git-repositories.md#clean-up-merged-worktrees)
  every so often to remove them all at once, with their branches.
- **Use Remove and Move, not your file manager.** Deleting or moving a
  worktree's folder by hand leaves git with a stale record. If it happens,
  [Prune](./git-repositories.md#prune) cleans it up.
- **Lock worktrees on removable or network drives**, so they aren't cleaned up
  while the drive is disconnected.
- **Push branches you want to keep.** A worktree's commits are in the shared
  repository, but a branch that exists only locally is lost if you delete it.

## Learn the shortcuts

| Shortcut | Does |
|---|---|
| **Alt+Shift+Q, W** | Opens the worktree switcher: type part of a worktree, branch, or repository name, then **Enter** to switch or **Ctrl+Enter** to open in a new window. |
| Click the worktree in the status bar | Opens the same switcher. |
| Double-click a worktree | Switches to it or opens it in a new window (your choice in the preferences). |
