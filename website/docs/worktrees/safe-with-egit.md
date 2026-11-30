# Safe with EGit

Git refuses operations that would break another worktree, such as deleting a
branch a worktree has checked out. EGit, Eclipse's Git integration, doesn't
always know about your other worktrees. With Worktrees for Eclipse installed,
EGit's own commands refuse these operations too, and tell you which worktree
is in the way.

## What's protected

| EGit command | What Worktrees for Eclipse prevents | What to do instead |
|---|---|---|
| **Delete Branch** | Deleting a branch another worktree has checked out. That worktree would be left on a branch that no longer exists. | Switch that worktree to another branch, or remove the worktree, then delete the branch. |
| **Switch To / Check Out** | Checking out a branch another worktree already has. A branch can be checked out in only one worktree at a time. | Work on that branch in its worktree, or create a new branch. |
| **Rename Branch** | Renaming a branch another worktree has checked out. | Rename it from that worktree. |
| **Delete Repository** | Deleting a repository that has linked worktrees. They share its `.git` folder, so they would stop working, and commits only they had would be lost. | Remove the linked worktrees first (**Remove…** on each row), then delete the repository. To remove a single worktree, use **Remove…**, not Delete Repository. |
| **Collect Garbage** | Cleaning up a repository that has linked worktrees. EGit's cleanup can delete what only a linked worktree uses, and break it. | Run `git gc` in a terminal: it keeps what every worktree uses. |

When an operation is refused, a dialog names the worktree that's in the way:

{/* TODO: Screenshot of EGit's Delete Branch refused: "Can't delete branch 'feature/login': it is checked out in the worktree at …". Suggested filename: static/img/worktrees/refused-delete-branch.png. */}

## If your EGit version is newer

Worktrees for Eclipse is tested with specific EGit versions. If you install an
EGit version this release doesn't recognize yet, the commands that depend on
it are disabled and say "Not available with this EGit version. Update
Worktrees for Eclipse." Open **Help > Check for Updates** to get a release that
supports it.

{/* TODO: Screenshot of a worktree row's context menu with a disabled item showing the "Not available with this EGit version" tooltip. Suggested filename: static/img/worktrees/egit-not-supported.png. */}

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
