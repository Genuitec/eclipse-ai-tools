# EGit and Worktrees

EGit works in worktrees, but some of its commands look only at the worktree
they run in. Git itself refuses operations that would break another worktree;
EGit doesn't always. Worktrees for Eclipse adds the missing checks to EGit's
own commands, so they behave the way git does.

## What's protected

| EGit command | Without Worktrees for Eclipse | With it |
|---|---|---|
| **Delete Branch** | Deletes a branch another worktree has checked out (a merged one without asking). That worktree is left on a branch that no longer exists. | Refused, naming the worktree that has the branch. |
| **Switch To / Check Out** | Checks out a branch another worktree already has. | Refused, naming the worktree. |
| **Rename Branch** | Renames a branch another worktree has checked out, leaving that worktree on a branch that no longer exists. | Refused; rename it from that worktree. |
| **Delete Repository** | Deletes the repository's `.git` folder, which its linked worktrees need too. They stop working, and commits only they had are lost. | Refused while the repository has linked worktrees, naming them. Remove the worktrees first. |
| **Collect Garbage** | Can delete what only a linked worktree uses (a detached commit, its history, staged files) once it's about two weeks old, breaking that worktree. | Refused while the repository has linked worktrees. Run `git gc` in a terminal instead: it keeps what every worktree uses. |
| Commit, Switch To, Reset, Merge, Rebase, Pull, and others in a linked worktree | Record their history (reflog) entry in the main worktree instead of the linked one. | Recorded in the linked worktree, as git does. |

These fixes are always on. If your EGit version isn't one this release knows,
the commands that depend on them are disabled with "Not available with this
EGit version. Update Worktrees for Eclipse." Update Worktrees for Eclipse to
get them back.

To remove a linked worktree, use **Remove…** on its row, not EGit's Delete
Repository.

## Known limitations

- **Per-worktree identity:** EGit ignores a `user.name` or `user.email` set for
  one worktree only (`git config --worktree`). The worktree's tooltip warns
  when this applies. Use the command line to commit with it.
- **Leftover merge message:** after a rebase that stopped on a conflict, EGit
  can leave a `MERGE_MSG` file behind, so a later commit may start with the old
  message. This happens in any repository, not only worktrees. Delete
  `.git/MERGE_MSG` (in a linked worktree,
  `.git/worktrees/<name>/MERGE_MSG` in the main repository) if it gets in
  your way.
- **Opening the main worktree twice:** opening the main worktree in a new
  window from a worktree's window opens it even if the first window already has
  its projects.
- **Gradle builds without a wrapper:** Buildship then uses its default Gradle
  (8.9 in Buildship 3.1.11), which can't run on the Java 25 that recent Eclipse
  packages ship. The import fails with "Unsupported class file major version
  69". Add a wrapper for Gradle 9.1 or later, or set a Java 21 runtime in
  **Preferences > Gradle**.

## Troubleshooting switches

Support may ask you to turn a part of Worktrees for Eclipse off without
reinstalling. Add the line they give you to `eclipse.ini`, after `-vmargs`,
then restart Eclipse:

| Turns off | Line |
|---|---|
| Worktrees in Git Repositories (a separate **Git Worktrees** view is used instead) | `-Dcom.genuitec.eclipse.worktrees.ui.gitRepositories=false` |
| The reflog fix | `-Dcom.genuitec.eclipse.worktrees.patches.reflog=false` |
| The Delete Branch check | `-Dcom.genuitec.eclipse.worktrees.patches.deleteBranch=false` |
| The Switch To / Check Out check | `-Dcom.genuitec.eclipse.worktrees.patches.checkout=false` |
| The Rename Branch check | `-Dcom.genuitec.eclipse.worktrees.patches.renameBranch=false` |
| The Delete Repository check | `-Dcom.genuitec.eclipse.worktrees.patches.deleteRepository=false` |
| The Collect Garbage check | `-Dcom.genuitec.eclipse.worktrees.patches.collectGarbage=false` |

With a check turned off, EGit's original behavior is back, along with the
problem it prevents. Commands that depend on a fix that's off are disabled and
say why.

### Recovering a deleted branch

If a branch a worktree had checked out was deleted while the Delete Branch
check was off, that worktree shows every file as new and `git status` says
"No commits yet". Find the branch's last commit with `git reflog` in that
worktree, and recreate it:

```bash
git branch <branch> <commit>
```
