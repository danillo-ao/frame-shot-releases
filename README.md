<p align="center">
  <img src="docs/icon.png" alt="Frame Shot icon" width="128" height="128">
</p>

<h1 align="center">Frame Shot</h1>

<p align="center">
  <strong>Capture any part of your screen, draw on it, and copy or save it in seconds.</strong>
</p>

<p align="center">
  <a href="https://github.com/danillo-ao/frame-shot-releases/releases/latest"><img src="https://img.shields.io/github/v/release/danillo-ao/frame-shot-releases?label=version&color=e5484d" alt="version"></a>
  <a href="https://github.com/danillo-ao/frame-shot-releases/releases/latest"><img src="https://img.shields.io/github/release-date/danillo-ao/frame-shot-releases?label=released" alt="released"></a>
  <a href="https://github.com/danillo-ao/frame-shot-releases/releases"><img src="https://img.shields.io/github/downloads/danillo-ao/frame-shot-releases/total?label=downloads&color=3b82f6" alt="downloads"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&logoColor=white" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%7C%20Intel-6b7280" alt="Apple Silicon and Intel">
</p>

<p align="center">
  <a href="https://github.com/danillo-ao/frame-shot-releases/releases/latest"><strong>Download the latest version →</strong></a>
</p>

<p align="center">
  <img src="docs/screenshots/capture-annotate.png" alt="A selected chart with a highlighted caption, an arrow and a box around the tallest bar, and the drawing toolbar below it" width="840">
</p>

Press a shortcut, drag over what you want (or click a window to grab it whole), mark it up with arrows, shapes and highlights, then press **⌘C**. Frame Shot lives in the menu bar and stays out of your way until you need it.

<table>
  <tr>
    <td width="33%" valign="top"><strong>⌥⇧⌘4 &nbsp;Select</strong><br>Drag any region, or click a window to snap to it.</td>
    <td width="33%" valign="top"><strong>✏️ &nbsp;Mark up</strong><br>Pen, highlighter, arrows and shapes in 6 colors.</td>
    <td width="33%" valign="top"><strong>⌘C &nbsp;Share</strong><br>Copy to the clipboard, or press ⌘S to save a PNG.</td>
  </tr>
</table>

## Contents

- [Download](#download)
- [Getting started](#getting-started)
- [Features](#features)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Settings](#settings)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)

## Download

Get the latest version from the [Releases page](https://github.com/danillo-ao/frame-shot-releases/releases/latest).

| System | File |
| --- | --- |
| macOS 14 Sonoma or later (Apple Silicon and Intel) | `FrameShot-<version>.dmg` |

## Getting started

1. **Install.** Open the `.dmg` and drag **Frame Shot** to **Applications**.
2. **Open it.** The first time, macOS may say it can't verify the developer. Go to **System Settings → Privacy & Security** and click **Open Anyway**.
3. **Grant the permissions** Frame Shot asks for in **System Settings → Privacy & Security**:
   - **Screen Recording**: needed to capture what's on your screen.
   - **Accessibility**: needed to detect windows and areas under the cursor.
4. **Capture.** Press **⌥⇧⌘4** and drag over the part of the screen you want.

> [!TIP]
> Frame Shot has no Dock icon: look for it in the menu bar. It opens at login by default.

## Features

### Capture an area

Press **⌥⇧⌘4**, or choose **Capture Area** from the menu bar icon. The screen freezes, so menus and tooltips stay exactly as they were.

<p align="center">
  <img src="docs/screenshots/capture-detect.png" alt="The dimmed screen with the window under the cursor highlighted in blue, and a hint to drag or click" width="720">
</p>

- **Click a window** to select it whole. The window under the cursor is highlighted as you move. Click the desktop to select the entire screen.
- **Drag** to select any region. Its size is shown above the selection.
- **Move and resize** the selection with its handles, or press **⌘A** to select the whole screen.

### Draw on it

Once something is selected, a toolbar appears below it:

- **Pen** and **highlighter** for freehand notes.
- **Arrow**, **rectangle** and **ellipse**, with optional fill.
- **Eraser** to remove a drawing.
- **6 colors**, with undo and redo.

What you see on screen is exactly what ends up in the image.

### Copy or save

Press **⌘C** or **Return** to copy the image to the clipboard, ready to paste anywhere. Press **⌘S** to save it as a PNG.

### Capture the full screen

Press **⌥⇧⌘3**, or choose **Capture Full Screen**, to copy the screen under the cursor straight to the clipboard.

## Keyboard shortcuts

| Action | Keys |
| --- | --- |
| Capture an area | **⌥⇧⌘4** |
| Capture the full screen | **⌥⇧⌘3** |
| Select the whole screen | **⌘A** |
| Copy to the clipboard | **⌘C** or **Return** |
| Save as PNG | **⌘S** |
| Undo / redo | **⌘Z** / **⇧⌘Z** |
| Cancel | **Esc** |

You can change both capture shortcuts in **Settings → Shortcuts**.

## Settings

Open **Settings…** from the menu bar icon. Each pane covers one thing:

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/settings-general.png" alt="General settings with the Open at login switch">
      <p><strong>General</strong>: open Frame Shot at login.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/settings-shortcuts.png" alt="Shortcuts settings with the capture area and full screen shortcuts">
      <p><strong>Shortcuts</strong>: click a shortcut and press the new keys.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/settings-permissions.png" alt="Permissions settings showing Screen Recording and Accessibility granted">
      <p><strong>Permissions</strong>: see and grant Screen Recording and Accessibility.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/settings-updates.png" alt="Updates settings with the current version, Check Now, and automatic update switches">
      <p><strong>Updates</strong>: check for updates and choose whether to install them silently.</p>
    </td>
  </tr>
</table>

## Updating

Frame Shot checks this repository for new versions once a day. In **Settings → Updates** you can:

- click **Check Now** at any time;
- turn on **Install updates silently**, so new versions install in the background (never while you're in the middle of a capture).

When an update is ready and silent install is off, **Install Update** appears in the menu bar menu. You can also download the new `.dmg` from the [Releases page](https://github.com/danillo-ao/frame-shot-releases/releases/latest) and replace the app in **Applications**.

> [!NOTE]
> Every release is signed with the same certificate, so you don't need to grant the permissions again after updating.

## Troubleshooting

<details>
<summary><strong>Capturing fails, or shows only the wallpaper</strong></summary>

Screen Recording isn't granted. Check **Settings → Permissions**, then quit and reopen Frame Shot.
</details>

<details>
<summary><strong>Clicking a window doesn't select it</strong></summary>

Accessibility isn't granted. Check **Settings → Permissions**.
</details>

<details>
<summary><strong>The shortcut does nothing</strong></summary>

Another app may use the same keys. Pick a different one in **Settings → Shortcuts**.
</details>

<details>
<summary><strong>An update fails to install</strong></summary>

Make sure Frame Shot runs from **Applications** (not from the `.dmg`) and that your user can change apps there, or install the new `.dmg` by hand.
</details>
