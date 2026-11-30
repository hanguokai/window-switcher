> [中文版](./README-zh.md)

# Window Switcher

A lightweight, native macOS utility for quickly switching between multiple windows of the **currently active application**.

## Features

- **Global Hotkey**: Default `⌥` + `` ` `` (Option + Backtick), customizable in Settings
- **Window Cycling**: Press the hotkey repeatedly to cycle forward, or hold `Shift` + hotkey to cycle backward; release the modifier key to focus the selected window
- **Keyboard & Mouse Navigation**: Navigate with `Tab` / arrow keys (`↑` `↓`), confirm with `Return` or a direct mouse click, and press `Esc` to cancel
- **Lightweight Menu Bar App**: Built with pure native AppKit — no Dock icon and minimal memory footprint
- **Launch at Login**: Optionally start automatically when you log in
- **Update Check**: One-click update check in Settings

## System Requirements

- macOS 15.0 (Sequoia) or later
- Apple Silicon Mac (M1 or later)

---

## Installation

1. Go to the [Releases](https://github.com/hanguokai/window-switcher/releases) page and download the latest `.dmg` file
2. Open the downloaded DMG file
3. Drag **Window Switcher** into the **Applications** folder
4. Launch **Window Switcher** from Applications
5. On first use, the system will prompt you to grant **Accessibility** permission — click **"Open System Settings"** and enable it (see details below)

## Usage

1. After launch, the overlapping-windows icon appears in the menu bar
2. Open multiple windows of the same app (e.g., multiple Finder or browser windows)
3. Press `⌥` + `` ` `` (Option + Backtick) to bring up the window switcher overlay
4. Continue pressing `⌥` + `` ` `` to cycle through windows (hold `Shift` to cycle backward), or click a window directly with the mouse
5. Release the `Option` key (or press `Return`) to switch to the highlighted window
6. Press `Esc` to cancel

### Menu Bar Options

Click the Window Switcher icon in the menu bar:

- **Settings...** — Check Accessibility permission, customize hotkey, toggle Launch at Login, and check for updates
- **Quit Window Switcher** — Quit the app

---

## Updating

1. Click the Window Switcher icon in the menu bar → **Settings...**
2. In the **About** section, click **Check for Updates**
3. If a new version is available, click **Download** to open the release page in your browser (or visit [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) directly)
4. Download the new DMG file
5. Click the Window Switcher icon in the menu bar → **Quit Window Switcher**
6. Open the new DMG, drag **Window Switcher** into **Applications**, and click **Replace** when prompted
7. Relaunch **Window Switcher**

---

## Accessibility Permission

Window Switcher requires macOS Accessibility permission to enumerate and focus windows of the active application.

### First-Time Authorization

The first time you press the hotkey, macOS will automatically display an authorization prompt. Click **"Open System Settings"** and enable **Window Switcher**.

You can also check permission status or open Accessibility settings anytime via menu bar → **Settings...**.

### Troubleshooting

If the hotkey doesn't respond or window switching stops working (for example, after reinstalling):

1. Open **System Settings** → **Privacy & Security** → **Accessibility**
2. Locate **Window Switcher** in the list
3. **Toggle it off** (or click `−` to remove it), then **toggle it back on** (or click `+` to re-add it)
4. Click the Window Switcher icon in the menu bar → **Quit Window Switcher**
5. Relaunch **Window Switcher**

---

## License

Copyright © 2026 Guokai Han. All Rights Reserved.

Free to download and use for both personal and commercial purposes. Redistribution, modification, and reverse engineering are prohibited. Distributed exclusively via official [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) — see [LICENSE](./LICENSE) for full terms.
