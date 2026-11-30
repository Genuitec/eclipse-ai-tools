# New Worktree

Create a worktree for a new or existing branch, a tag, or a commit.

## Open the dialog

Choose **New Worktree…** from any of these. The dialog starts from what you
picked:

| Where | Based on |
|---|---|
| Git Repositories: a repository's **Worktrees** node, or the toolbar's **New Worktree** button | The main worktree's branch |
| A worktree's row | That worktree's branch (its commit if it has no branch) |
| A local or remote branch, or a tag, under **Worktrees** in its context menu | That branch or tag |
| The **History** view: a commit's context menu | That commit |
| The worktree switcher (**Alt+Shift+Q, W**): the last row | The main worktree's branch |

{/* TODO: Screenshot of a branch's context menu in Git Repositories with Worktrees > New Worktree. Suggested filename: static/img/worktrees/new-worktree-from-branch.png. */}

{/* TODO: Screenshot of the New Worktree dialog creating hotfix/142 from release/4.2, with the location, the Copy local files checkbox, and Create and Open. Suggested filename: static/img/worktrees/new-worktree.png. */}

## Fill it in

- **Based on**: the branch, tag, commit, or remote branch to start from.
- **Branch**: create a new branch (a name is suggested), check out an existing
  branch, or no branch (a detached commit, for example to look at a tag). A
  branch can be checked out in only one worktree at a time; if it already is,
  the dialog says where and links to it.
- **Name and location**: from the branch name (`feature/login` becomes
  `feature-login`). The first worktree of a repository goes in
  `../<repository>.worktrees/<name>`, beside the repository; after that, in the
  folder you used last. The full path is shown, with a warning if it's inside
  the repository.
- **Copy local files**: see below.
- **Show Git command** shows the exact `git worktree add` command.

{/* TODO: Screenshot of the New Worktree dialog with a branch that's already checked out elsewhere, showing the inline error and the link to that worktree. Suggested filename: static/img/worktrees/branch-already-checked-out.png. */}

Click **Create and Open** to create the worktree and open it right away (see
[Working in a worktree](./working-in-a-worktree.md)), or **Create** to only create it. The
new worktree is selected under the repository's Worktrees node.

## Copy local files

A new worktree has only the files git tracks. Files you keep out of git, such
as `.env` or local IDE settings, aren't there. To copy them, add a
`.worktreeinclude` file at the root of the repository, listing them in
`.gitignore` syntax:

```text
# Copied into every new worktree
.env
.settings/
config/local-*.yml
```

With **Copy local files** ticked, matching files are copied from the worktree
you started from. Only files git doesn't track are copied, and a file the new
worktree already has is never overwritten (the dialog tells you which were
left alone).

{/* TODO: Screenshot of the Copy local files checkbox reading "Copy local files: 2 listed by .worktreeinclude", with its tooltip. Suggested filename: static/img/worktrees/copy-local-files.png. */}

For repositories without a `.worktreeinclude`, list patterns under **Local
files to copy** in **Window > Preferences > Version Control (Team) > Git >
Worktrees**.

## Where worktrees go

Change the default location under **Location of new worktrees** in the same
preference page. Use `{repo}` for the repository's folder name and `{name}` for
the worktree's name, for example `../{repo}.worktrees/{name}`.

{/* TODO: Screenshot of the Version Control (Team) > Git > Worktrees preference page: New worktrees, Opening worktrees, and Worktree color. Suggested filename: static/img/worktrees/worktrees-prefs.png. */}

## Signing in for Git LFS and partial clones

Creating a worktree runs the git command line. If the repository uses Git LFS
or is a partial clone, git may need to download files and sign in to your
remote. It doesn't use EGit's saved logins: set up a git credential helper
(Git Credential Manager comes with Git for Windows).
