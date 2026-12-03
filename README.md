<p align="center">
  <img src="docs/icon.png" alt="Frame Shot icon" width="128" height="128">
</p>

<h1 align="center">Frame Shot</h1>

<p align="center">
  <a href="https://github.com/danillo-ao/frame-shot-releases/releases/latest"><img src="https://img.shields.io/github/v/release/danillo-ao/frame-shot-releases?label=version&color=e5484d" alt="version"></a>
  <a href="https://github.com/danillo-ao/frame-shot-releases/releases/latest"><img src="https://img.shields.io/github/release-date/danillo-ao/frame-shot-releases?label=released" alt="released"></a>
  <a href="https://github.com/danillo-ao/frame-shot-releases/releases"><img src="https://img.shields.io/github/downloads/danillo-ao/frame-shot-releases/total?label=downloads&color=3b82f6" alt="downloads"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&logoColor=white" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%7C%20Intel-6b7280" alt="Apple Silicon and Intel">
</p>

Capture any part of your screen, draw on it, and copy or save it in seconds.

Press a shortcut, drag over what you want (or click a window to grab it whole), mark it up with arrows, shapes and highlights, then press **⌘C**. Frame Shot lives in the menu bar and stays out of your way until you need it.

## Download

Get the latest version from the [Releases page](../../releases/latest).

| System | File |
| --- | --- |
| macOS 14 Sonoma or later (Apple Silicon and Intel) | `FrameShot-<version>.dmg` |

## Getting started

1. **Install.** Open the `.dmg` and drag **Frame Shot** to **Applications**.
2. **Open it.** The first time, macOS may say it can't verify the developer. Go to **System Settings → Privacy & Security** and click **Open Anyway**.
3. **Grant the permissions** Frame Shot asks for in **System Settings → Privacy & Security**:
   - **Screen Recording**: needed to capture what's on your screen.
   - **Accessibility**: needed to detect windows and areas under the cursor.

   **Settings → Permissions** in Frame Shot shows whether each one is granted.
4. **Capture.** Press **⌥⇧⌘4** and drag over the part of the screen you want.

Frame Shot has no Dock icon: look for it in the menu bar. It opens at login by default.

## Features

### Capture an area

Press **⌥⇧⌘4**, or choose **Capture Area** from the menu bar icon. The screen freezes, so menus and tooltips stay exactly as they were.

- **Drag** to select any region. Its size is shown above the selection.
- **Click a window** to select it whole. Windows are highlighted as you hover them. Click the desktop to select the entire screen.
- **Move and resize** the selection with its handles, or press **⌘A** to select the whole screen.

### Draw on it

Mark up the selection before you export it:

- **Pen** and **highlighter** for freehand notes.
- **Arrow**, **rectangle** and **ellipse**, with optional fill.
- **Eraser** to remove a drawing.
- **6 colors**, with undo and redo.

What you see on screen is exactly what ends up in the image.

### Copy or save

| Action | Keys |
| --- | --- |
| Copy to the clipboard | **⌘C** or **Return** |
| Save as PNG | **⌘S** |
| Cancel | **Esc** |

### Capture the full screen

Press **⌥⇧⌘3**, or choose **Capture Full Screen**, to copy the screen under the cursor straight to the clipboard.

### Settings

Open **Settings…** from the menu bar icon.

- **General**: open Frame Shot at login.
- **Shortcuts**: change the capture shortcuts.
- **Permissions**: see and grant Screen Recording and Accessibility.
- **Updates**: check for updates automatically, and choose whether to install them silently.

## Updating

Frame Shot checks this repository for new versions once a day. In **Settings → Updates** you can:

- click **Check Now** at any time;
- turn on **Install updates silently**, so new versions install in the background (never while you're in the middle of a capture).

When an update is ready and silent install is off, **Install Update** appears in the menu bar menu. You can also download the new `.dmg` from the [Releases page](../../releases/latest) and replace the app in **Applications**.

Every release is signed with the same certificate, so you don't need to grant the permissions again after updating.

## Troubleshooting

- **Capturing fails, or shows only the wallpaper**: Screen Recording isn't granted. Check **Settings → Permissions**, then quit and reopen Frame Shot.
- **Clicking a window doesn't select it**: Accessibility isn't granted. Check **Settings → Permissions**.
- **The shortcut does nothing**: another app may use the same keys. Pick a different one in **Settings → Shortcuts**.
- **An update fails to install**: make sure Frame Shot runs from **Applications** (not from the `.dmg`) and that your user can change apps there, or install the new `.dmg` by hand.
