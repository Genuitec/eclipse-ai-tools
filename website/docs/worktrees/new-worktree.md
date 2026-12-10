# New Worktree

Create a worktree for a new or existing branch, a tag, a commit, or a pull
request.

## Open the dialog

Choose **New Worktree…** from any of these. The dialog starts from what you
picked:

| Where | Based on |
|---|---|
| Git Repositories: a repository's **Worktrees** node, or the toolbar's **New Worktree** button | The main worktree's branch |
| A worktree | That worktree's branch (its commit if it has no branch) |
| A local or remote branch, or a tag, under **Worktrees** in its context menu | That branch or tag |
| The **History** view: a commit's context menu | That commit |
| The worktree switcher (**Alt+Shift+Q, W**): the last entry | The main worktree's branch |

{/* TODO: Screenshot of a branch's context menu in Git Repositories with Worktrees > New Worktree. Suggested filename: static/img/worktrees/new-worktree-from-branch.png. */}

![Screenshot needed: a branch's context menu in Git Repositories with Worktrees > New Worktree](/img/worktrees/todo/new-worktree-from-branch.svg)

<img src={require('@site/static/img/worktrees/new-worktree.png').default} alt={"New Worktree dialog creating hotfix/142 from release/4.2, with the location, the Copy local files checkbox, and Create and Open"} width="547" style={{maxWidth: '100%', height: 'auto'}} />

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

<img src={require('@site/static/img/worktrees/branch-already-checked-out.png').default} alt={"New Worktree dialog with a branch that's already checked out elsewhere, showing the inline error and the link to that worktree"} width="547" style={{maxWidth: '100%', height: 'auto'}} />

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

<img src={require('@site/static/img/worktrees/copy-local-files.png').default} alt={"Copy local files checkbox reading \"Copy local files: 2 listed by .worktreeinclude\", with its tooltip"} width="547" style={{maxWidth: '100%', height: 'auto'}} />

For repositories without a `.worktreeinclude`, list patterns under **Local
files to copy** in **Window > Preferences > Version Control (Team) > Git >
Worktrees**.

## Where worktrees go

Change the default location under **Location of new worktrees** in the same
preference page. Use `{repo}` for the repository's folder name and `{name}` for
the worktree's name, for example `../{repo}.worktrees/{name}`.

<img src={require('@site/static/img/worktrees/worktrees-prefs.png').default} alt={"Version Control (Team) > Git > Worktrees preference page: New worktrees, Opening worktrees, and Worktree color"} width="915" style={{maxWidth: '100%', height: 'auto'}} />

## From a pull request

To review a colleague's pull request without touching your own work, create a
worktree for it. Choose **New Worktree from Pull Request…** from a repository's
**Worktrees** submenu or from its **Worktrees** node in Git Repositories.

1. Enter the pull request's number (`123` or `#123`) or paste its link. If you
   copied a link or number before opening the dialog, it's already filled in.
   If the repository has more than one matching remote, pick the remote.
2. Click **OK**. The pull request is fetched with the login Eclipse saved for
   that remote. Nothing in your worktrees changes yet.
3. **New Worktree** opens, based on the pull request's commit (for example
   `PR #123 (a3f9c1e)`), with a branch and name filled in. Click **Create and
   Open** or **Create**.

The branch depends on where the pull request comes from:

- **From a branch of the same repository** (the usual case in a team): the
  worktree is on that branch, for example `feature/login` tracking
  `origin/feature/login`, so Pull and Push work as for any branch.
- **From a fork:** the worktree is on a new branch `pr-<number>` whose upstream
  is the pull request. **Pull** brings in commits pushed to the pull request
  later. You can't push to it; the worktree's tooltip says *from a fork:
  read-only*.

If a worktree already has the pull request's `pr-<number>` branch, you're asked whether to
**Open Existing Worktree** or **Create Anyway** (with a branch such as
`pr-123-2`).

This works with GitHub pull requests, GitLab merge requests (the dialog says
*merge request* and accepts `!123`), and Gitea. For GitHub Enterprise, a
self-managed GitLab, or your own Gitea server, add the server under
**Window > Preferences > Version Control (Team) > Git > Servers** first. The
command isn't shown for repositories whose remotes aren't on one of these
hosts.

{/* TODO: Screenshot of the Pull Request dialog with a pull request link pasted in. Suggested filename: static/img/worktrees/new-worktree-from-pull-request.png. */}

## Signing in for Git LFS and partial clones

Creating a worktree runs the git command line. If the repository uses Git LFS
or is a partial clone, git may need to download files and sign in to your
remote. It doesn't use the logins Eclipse saved for your remote: set up a git credential helper
(Git Credential Manager comes with Git for Windows).
