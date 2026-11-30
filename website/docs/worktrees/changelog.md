# Changelog

## 1.0 Early Access 1

*Not yet released*

{/* TODO: Set the release date and confirm the version name (the feature is labelled "1.0 (Early Access)", bundles are 0.99.0). */}

First early-access release.

- **Worktrees in Git Repositories:** a Worktrees node under each repository,
  with EGit's own commands (Switch To, Commit, Stashes, Push, Fetch, Pull,
  Merge, Rebase, Reset, and more) on each worktree.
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
- **EGit safety checks:** Delete Branch, Switch To, Rename Branch, Delete
  Repository, and Collect Garbage refuse what would break another worktree,
  and EGit's operations in a linked worktree record their history there.
- Maven (m2e) and Gradle (Buildship) projects are imported when you switch or
  open a worktree.

Share feedback and report issues on the
[Community Forum](https://github.com/Genuitec/eclipse-ai-tools/discussions).
