# Worktree Colors

With several Eclipse windows open, or after Switch to Worktree, it's easy to
lose track of which worktree you're editing. A window on a linked worktree is
tinted with that worktree's color. Windows on the main worktree keep Eclipse's
normal look.

<img src={require('@site/static/img/worktrees/worktree-colors.png').default} alt={"Two Eclipse windows, one on the main worktree and one tinted, showing the status bar chip and the strip under the toolbar"} width="1043" style={{maxWidth: '100%', height: 'auto'}} />

## What's colored

- **Status bar:** the worktree's name on its color.
- **A thin strip** in that color under the toolbar.
- **Windows:** a colored dot on the window's taskbar button. On Windows 11 the
  title bar can be colored too (off by default).
- **macOS:** the worktree's name as the Dock badge.

<img src={require('@site/static/img/worktrees/color-strip.png').default} alt={"The worktree color as a strip under the toolbar"} width="608" style={{maxWidth: '100%', height: 'auto'}} />

<img src={require('@site/static/img/worktrees/color-chip.png').default} alt={"The worktree's name on its color in the status bar"} width="496" style={{maxWidth: '100%', height: 'auto'}} />

{/* TODO: Screenshot of the Windows taskbar with two Eclipse buttons, one with a colored dot, and the macOS Dock with the worktree's name as the badge. Suggested filename: static/img/worktrees/color-taskbar-dock.png. */}

![Screenshot needed: the Windows taskbar with two Eclipse buttons, one with a colored dot, and the macOS Dock with the worktree's name as the badge](/img/worktrees/todo/color-taskbar-dock.svg)

<img src={require('@site/static/img/worktrees/color-title-bar.png').default} alt={"Windows 11 Eclipse window with its title bar colored"} width="720" style={{maxWidth: '100%', height: 'auto'}} />

Editors, views, toolbars, syntax colors, and your theme are never recolored.
Color is never the only clue: the name is always in the status bar and the
window title.

## Choosing a color

Each worktree gets a color automatically, the same in every window and
session. To pick another, right-click the worktree in Git Repositories and
choose **Change Color…**, or right-click the worktree's name in the status bar. The
choice applies to every window of your Eclipse installation.

<img src={require('@site/static/img/worktrees/change-color.png').default} alt={"Change Color dialog with Automatic and the eight colors"} width="312" style={{maxWidth: '100%', height: 'auto'}} />

There are eight colors, chosen to be told apart in light and dark themes and
with common forms of color blindness, and to stay clear of Eclipse's error and
warning colors.

## Turning colors off

Open **Window > Preferences > Version Control (Team) > Git > Worktrees** and,
under **Worktree color**, untick **Color windows on a linked worktree**. The
same section has **Also color the title bar (Windows 11)** and the
notification shown after Switch to Worktree.

<img src={require('@site/static/img/worktrees/color-prefs.png').default} alt={"Worktree color section of the Worktrees preference page"} width="752" style={{maxWidth: '100%', height: 'auto'}} />

<img src={require('@site/static/img/worktrees/switch-notification.png').default} alt={"The \"Now on hotfix-142 [hotfix/142]\" notification after Switch to Worktree"} width="183" style={{maxWidth: '100%', height: 'auto'}} />

Colors are turned off automatically when your operating system is in
high-contrast mode.
