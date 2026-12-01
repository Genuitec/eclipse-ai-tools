---
title: EGit and Worktrees
description: How Worktrees for Eclipse builds on EGit, Eclipse's Git integration, to add full worktree support.
---

# EGit and Worktrees

*Technical note*

EGit is Eclipse's Git integration: the Git Repositories, Git Staging, and
History views, and the Team menu. It doesn't yet fully support git worktrees.
It doesn't show a repository's worktrees, and its commands work on one
worktree at a time, without regard to the others that share the repository.

Worktrees for Eclipse builds on EGit rather than replacing it. It adds
worktrees to the Git views you already use, and supplements EGit's own
commands so they handle worktrees the way the git command line does.

## Worktrees in the Git views you know

Worktrees for Eclipse integrates worktrees directly into EGit's views and
menus, with nothing new to learn:

- **Git Repositories:** every repository has a **Worktrees** node listing its
  worktrees, with EGit's familiar labels, icons, and decorations.
- **EGit's own commands on each worktree:** a worktree has the same
  context menu as a repository, so Commit, Pull, Merge, Rebase, Switch To,
  Stashes, and the rest work on that worktree directly, with EGit's dialogs and
  saved logins.
- **Git Staging and History** follow the worktree you select, as they follow a
  repository.
- **New Worktree** is on branches, tags, and the Worktrees node in Git
  Repositories, and on commits in the History view.
- **Show In** from an editor or Project Explorer takes you to the file's
  worktree.

<img src={require('@site/static/img/worktrees/egit-integration.png').default} alt={"Git Repositories with a Worktrees node expanded beside EGit's Branches, Tags, and Working Tree nodes, and Git Staging showing the selected worktree"} width="1043" style={{maxWidth: '100%', height: 'auto'}} />

See [Worktrees in Git Repositories](./git-repositories.md).

## Worktree-aware EGit commands

Git keeps worktrees consistent: a branch can be checked out in only one
worktree, and repository-wide operations take every worktree into account.
Worktrees for Eclipse brings the same rules to EGit's commands:

- **Branch commands** (Switch To, Check Out, Delete Branch, Rename Branch)
  respect branches checked out in other worktrees, and tell you which worktree
  has the branch.
- **Repository commands** (Delete Repository, Collect Garbage) protect the
  repository's linked worktrees. To remove a worktree, right-click it and choose **Remove…**;
  to clean up the repository, run `git gc` in a terminal.
- **History:** commits, merges, rebases, and other operations in a worktree
  are recorded in that worktree's history, as git does.

{/* TODO: Screenshot of EGit's Delete Branch refusing a branch that another worktree has checked out, naming that worktree. Suggested filename: static/img/worktrees/refused-delete-branch.png. */}

![Screenshot needed: EGit's Delete Branch refusing a branch that another worktree has checked out, naming that worktree](/img/worktrees/todo/refused-delete-branch.svg)

## When EGit is updated

Worktrees for Eclipse is tested with each EGit release it supports. If you
install an EGit version this release doesn't recognize yet, the worktree
features that depend on it are disabled and say "Not available with this
version of Eclipse's Git support. Update Worktrees for Eclipse." Open **Help > Check for Updates** to
get a release that supports it.

## Known limitations

- **Per-worktree identity:** EGit ignores a `user.name` or `user.email` set for
  one worktree only (`git config --worktree`). The worktree's tooltip warns
  when this applies. Use the command line to commit with it.
- **Leftover merge message:** after a rebase that stopped on a conflict, EGit
  can leave a `MERGE_MSG` file behind, so a later commit may start with the old
  message. This happens in any repository, not only worktrees. Delete
  `.git/MERGE_MSG` (for a linked worktree, `.git/worktrees/<name>/MERGE_MSG`
  in the main repository) if it gets in your way.
- **Opening the main worktree twice:** opening the main worktree in a new
  window from a worktree's window opens it even if the first window already has
  its projects.
- **Gradle builds without a wrapper:** Buildship then uses its default Gradle
  (8.9 in Buildship 3.1.11), which can't run on the Java 25 that recent Eclipse
  packages ship. The import fails with "Unsupported class file major version
  69". Add a wrapper for Gradle 9.1 or later, or set a Java 21 runtime in
  **Preferences > Gradle**.
