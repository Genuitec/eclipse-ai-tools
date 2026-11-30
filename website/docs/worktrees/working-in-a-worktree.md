# Working in a Worktree

A worktree is just a folder until Eclipse has its projects. There are two
ways to start working in one: bring its projects into this window, or open it
in a window of its own. Both are on a worktree's context menu, and
double-click or Enter can do either.

| | Switch to Worktree | Open in New Window |
|---|---|---|
| Where | This window | A second Eclipse window |
| Workspace | The same one | Its own, created the first time |
| Projects from other repositories | Stay, so dependencies on them keep working | Not imported |
| Best for | Getting interrupted, short reviews | Two lines of work side by side, such as a release branch and main |

## Switch to Worktree

**Switch to Worktree** moves this window's projects for that repository into
the worktree: each project is removed and imported again from the worktree's
folder. Projects from other repositories stay where they are.

{/* TODO: Screenshot or short GIF of Switch to Worktree: the progress, then the status bar chip and title changing. Suggested filename: static/img/worktrees/switch-to-worktree.png. */}

- **Before:** you're asked only about real blockers: editors with unsaved
  changes (**Save All**, **Discard**, or **Cancel**) and launches still running
  from those projects. Uncommitted changes aren't a blocker; they stay in the
  worktree you're leaving.

{/* TODO: Screenshot of the Switch to Worktree dialog: "Before switching to hotfix-142:", the unsaved editors, and Save All, Discard, Cancel. Suggested filename: static/img/worktrees/switch-unsaved-editors.png. */}

- **During:** the progress names each step, and you can cancel until projects
  start being removed. If a switch fails partway, you can return to where you
  were.
- **After:** the editors you had open in that worktree come back, along with
  your selection. Breakpoints and working sets are kept. The window title,
  status bar, and [color](./worktree-colors.md) change, and a notification says
  which worktree you're on.

Projects in a switched-to worktree are marked with the worktree's name in
Package Explorer and Project Explorer, for example `‹hotfix-142›`. Turn this
off under **General > Appearance > Label Decorations**.

{/* TODO: Screenshot of Package Explorer showing a project with the hotfix-142 worktree marker beside EGit's decoration. Suggested filename: static/img/worktrees/project-decorator.png. */}

Maven projects are imported with m2e and Gradle projects with Buildship.

## Open in New Window

**Open in New Window** starts a second Eclipse window on the worktree, with its
own workspace in `<your workspace>.worktrees/<repository>-<worktree>`. Starting
it takes 10 to 20 seconds; a notification tells you it's on its way.

The first time, you choose what to copy from this window into the new
workspace: **Preferences**, **Working sets**, and **Workbench layout**. Later
opens reuse that workspace as you left it.

{/* TODO: Screenshot of the "Open hotfix-142 in a New Window" dialog. Suggested filename: static/img/worktrees/open-in-new-window.png. */}

- Only the worktree's own repository is imported. If its projects depend on
  projects from other repositories, the dialog names them; use **Open Anyway**,
  or create worktrees in those repositories too, or use Switch to Worktree.

{/* TODO: Screenshot of the Open in New Window dialog warning about a dependency on a project from another repository, with Open Anyway. Suggested filename: static/img/worktrees/cross-repo-warning.png. */}

- A worktree open in another window shows a small window on its icon. Opening
  it again tells you it's already open.
- When you remove a worktree, **Also delete its workspace folder** removes the
  workspace Open in New Window created.

## The worktree switcher

Press **Alt+Shift+Q, W**, or click the worktree in the status bar, to open the
switcher: every repository in the workspace with its worktrees. Type to filter
by worktree, branch, or repository name.

- **Enter** switches to the selected worktree in this window.
- **Ctrl+Enter** opens it in a new window.
- The last row, **New Worktree…**, creates one.

{/* TODO: Screenshot of the worktree switcher popup with the filter field, repositories and their worktrees, and the Enter / Ctrl+Enter hint. Suggested filename: static/img/worktrees/switcher.png. */}

## Double-click and Enter

By default, double-clicking a worktree (or pressing Enter) asks whether to
switch or open a new window, with **Remember my choice**. To change it later,
open **Window > Preferences > Version Control (Team) > Git > Worktrees** and
pick **Ask**, **Switch to Worktree**, or **Open in New Window** under
**Double-click or Enter on a worktree**.

{/* TODO: Screenshot of the Open Worktree dialog: "How do you want to work in hotfix-142?", Switch, Open in New Window, and Remember my choice. Suggested filename: static/img/worktrees/open-worktree-ask.png. */}

## Where am I?

- **Window title:** `acme-app · hotfix-142` when a window is on a linked
  worktree.
- **Status bar:** the worktree's name. Hover for every repository in the
  window and its worktree.

{/* TODO: Screenshot of the status bar item's tooltip listing "Worktrees in this window:" with each repository and its worktree. Suggested filename: static/img/worktrees/status-bar-tooltip.png. */}

- **Worktree colors:** see [Worktree Colors](./worktree-colors.md).
