# Changelog

## 1.1.0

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
- **New Worktree from Pull Request:** review a pull request in its own
  worktree in one step, by its number or link. Works with GitHub, GitLab merge
  requests, and Gitea, including self-hosted servers. See
  [New Worktree](./new-worktree.md#from-a-pull-request).
- **Switch to Worktree:** move this window's projects into a worktree, the way
  switching branches does in Eclipse. Projects the worktree doesn't have are
  closed and reopen when you switch back, and each worktree's editors are
  restored. See [Switch to Worktree](./working-in-a-worktree.md#switch-to-worktree).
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
