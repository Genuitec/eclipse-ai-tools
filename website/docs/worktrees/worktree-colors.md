# Worktree Colors

With several Eclipse windows open, or after Switch to Worktree, it's easy to
lose track of which worktree you're editing. A window on a linked worktree is
tinted with that worktree's color. Windows on the main worktree keep Eclipse's
normal look.

{/* TODO: Screenshot of two Eclipse windows, one on the main worktree and one tinted, showing the status bar chip and the strip under the toolbar. Suggested filename: worktree-colors.png. */}

## What's colored

- **Status bar:** the worktree's name on its color.
- **A thin strip** in that color under the toolbar.
- **Windows:** a colored dot on the window's taskbar button. On Windows 11 the
  title bar can be colored too (off by default).
- **macOS:** the worktree's name as the Dock badge.

Editors, views, toolbars, syntax colors, and your theme are never recolored.
Color is never the only clue: the name is always in the status bar and the
window title.

## Choosing a color

Each worktree gets a color automatically, the same in every window and
session. To pick another, choose **Change Color…** on the worktree's row in
Git Repositories, or right-click the worktree's name in the status bar. The
choice applies to every window of your Eclipse installation.

There are eight colors, chosen to be told apart in light and dark themes and
with common forms of color blindness, and to stay clear of Eclipse's error and
warning colors.

## Turning colors off

Open **Window > Preferences > Version Control (Team) > Git > Worktrees** and,
under **Worktree color**, untick **Color windows on a linked worktree**. The
same section has **Also color the title bar (Windows 11)** and the
notification shown after Switch to Worktree.

Colors are turned off automatically when your operating system is in
high-contrast mode.
