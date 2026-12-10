# Changelog

## 1.1.0

*Dec 10, 2026*

- **New Worktree from Pull Request:** review a pull request in its own
  worktree in one step. Enter its number or paste its link (it's filled in
  when you've copied one), and New Worktree opens ready to create. Works with
  GitHub, GitLab merge requests, and Gitea, including self-hosted servers. A
  pull request from the same repository gets its own branch, so Pull and Push
  work as usual; one from a fork gets a `pr-<number>` branch that Pull keeps
  up to date. See [New Worktree](./new-worktree.md#from-a-pull-request).
- **Switch to Worktree works like Eclipse's branch switch:**
  - Each repository is always on one worktree, even with no projects
    imported. That worktree is bold, and the status bar, window title, colors,
    Git Staging, and History show it.
  - Switch to Worktree works with nothing imported, and with projects open
    from two worktrees of the same repository.
  - Projects the new worktree doesn't have are closed, not removed, and
    reopen when you switch back. Projects new on its branch are listed in the
    notification, with **Import Projects…**, instead of being imported.
    Projects you closed stay closed.
  - Bookmarks are kept when Maven or Gradle projects are imported again.
  - You can remove the worktree you're on when none of its projects are open.
  See [Switch to Worktree](./working-in-a-worktree.md#switch-to-worktree).

## 1.0.0

*Dec 10, 2026*

First release.

- **Worktrees in Git Repositories:** a Worktrees node under each repository.
  Commit, pull, push, merge, rebase, stash, or switch branch right from a
  worktree.
- **Always up to date:** commits, staging, edits, fetch, and push made
  outside Eclipse, such as by a coding agent, show on the worktree without a
  refresh.
- **New Worktree:** from a branch, tag, commit, or remote branch, with local
  files copied from `.worktreeinclude`.
- **Switch to Worktree:** move this window's projects into a worktree, with
  each worktree's editors restored when you return.
- **Open in New Window:** open a worktree in a second Eclipse window with its
  own workspace.
- **Worktree switcher** (**Alt+Shift+Q, W**), status bar item, and window
  title.
- **Worktree colors:** windows on a linked worktree are tinted, so several
  windows never look alike.
- **Remove, Move, Lock, Prune, and Clean Up Merged Worktrees.**
- **Compare with Main Worktree**, inline with Inline Diff installed.
- **Safe branch operations:** switching to, deleting, or renaming a branch
  that another worktree has checked out is refused, as git does, and tells you
  which worktree has it.
- Maven (m2e) and Gradle (Buildship) projects are imported when you switch or
  open a worktree.

Share feedback and report issues on the
[Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).
