# Installation

Install Worktrees for Eclipse, then restart Eclipse.

## Prerequisites

- Eclipse 2025-03 (4.35) or later, or an Eclipse-based product built on it,
  running on Java 17 or later.
- Eclipse's Git support (the Git perspective), version 7.2 or later. It's
  included in most Eclipse packages; if it's missing, it's installed with
  Worktrees for Eclipse.
- **Git 2.36 or later** (the git command line). Worktrees for Eclipse finds it
  on your `PATH` or in the usual install locations. Without it, worktrees are
  read-only: you can see them but not create or change them.
- Windows 11 or 10, macOS, or Linux.

Optional: **m2e** for Maven projects and **Buildship** for Gradle projects, so
their projects are imported correctly when you open or switch to a worktree.

## Install

{/* TODO: Confirm how 1.0.0 is distributed (Eclipse Marketplace listing or an update-site URL) and update these steps. The EULA allows Eclipse Marketplace or Genuitec directly. */}

1. Open **Help > Eclipse Marketplace**.
2. Search for **Worktrees for Eclipse** and click **Install**.
3. Follow the prompts, review and accept the license, and finish installation.
4. Restart Eclipse when prompted.

{/* TODO: Screenshot of Eclipse Marketplace search results for Worktrees for Eclipse, with the product name, icon, and Install button visible. Suggested filename: static/img/worktrees/marketplace-install.png. */}

![Screenshot needed: Eclipse Marketplace search results for Worktrees for Eclipse, with the product name, icon, and Install button visible](/img/worktrees/todo/marketplace-install.svg)

After restarting, open **Window > Preferences > Worktrees for Eclipse** (on
macOS, **Eclipse > Settings > Worktrees for Eclipse**). Its **Status** line shows
the git that Worktrees for Eclipse found:

<img src={require('@site/static/img/worktrees/worktrees-prefs-hub.png').default} alt={"Worktrees for Eclipse preference page with \"Git: 2.x at \u2026\" and the settings links"} width="803" style={{maxWidth: '100%', height: 'auto'}} />

If it says git wasn't found or is too old, install git (on Windows,
[Git for Windows](https://git-scm.com/download/win)), or set its path on
**Version Control (Team) > Git > Worktrees > Git Command Line**.

<img src={require('@site/static/img/worktrees/git-command-line-prefs.png').default} alt={"Git Command Line preference page showing \"Using git 2.x at ...\", the path field, and Browse"} width="915" style={{maxWidth: '100%', height: 'auto'}} />

Then open the **Git Repositories** view (**Window > Show View > Other > Git >
Git Repositories**) and expand a repository's **Worktrees** node. See
[New Worktree](./new-worktree.md) to create your first one.

<img src={require('@site/static/img/worktrees/first-worktrees-node.png').default} alt={"Worktrees node under a repository with only its main worktree and the \"New Worktree...\" hint row"} width="233" style={{maxWidth: '100%', height: 'auto'}} />

## Updating

Open **Help > Check for Updates**, select an available Worktrees for Eclipse
update, and follow the prompts. Restart Eclipse to complete the update.

## Uninstalling

Open **Help > About Eclipse IDE > Installation Details**. Select Worktrees for
Eclipse on the **Installed Software** tab, click **Uninstall**, and follow the
prompts. Restart Eclipse when prompted.

Your worktrees are ordinary git worktrees: they stay on disk and keep working
with the git command line and other tools.

Need assistance? See [Getting Help](./getting-help.md).
