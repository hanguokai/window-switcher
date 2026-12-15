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
5. On first use, grant the required window-control permission in **System Settings** according to your macOS version (see [Permissions Setup](#permissions-setup) below)

## Usage

1. After launch, the overlapping-windows icon appears in the menu bar
2. Open multiple windows of the same app (e.g., multiple Finder or browser windows)
3. Press `⌥` + `` ` `` (Option + Backtick) to bring up the window switcher overlay
4. Continue pressing `⌥` + `` ` `` to cycle through windows (hold `Shift` to cycle backward), or click a window directly with the mouse
5. Release the `Option` key (or press `Return`) to switch to the highlighted window
6. Press `Esc` to cancel

### Menu Bar Options

Click the Window Switcher icon in the menu bar:

- **Settings...** — Check or grant permission, customize hotkey, toggle Launch at Login, and check for updates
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

## Permissions Setup

Window Switcher requires system window-control permission to enumerate and focus windows of the active application. Apple renamed and restructured this setting across recent macOS releases:

### macOS 27.3 and Later

Starting in macOS 27.3, Apple moved this permission for window managers and productivity utilities to **System & App Protection Override**:

1. Press the hotkey once (or open menu bar → **Settings...** and click the permission button) to open **System Settings** → **Privacy & Security** → **System & App Protection Override**
2. Click the **`+`** button at the bottom of the list and select **Window Switcher** under **Recently Requested** (or click **Choose App…** and select **Window Switcher** from **Applications**)
3. In the confirmation sheet, click **Override System Protections** on the lower-left *(note: choosing the default "Choose Apps" button restricts the app from working across all applications)*
4. Click **OK** next to each of the 5 security disclosures, then click **Allow System & App Protection Override** and confirm with Touch ID or your password

> **Privacy & Live Activity Note**:
> - macOS 27.3 displays the same generic data-risk warning for all window managers and productivity utilities. Window Switcher runs 100% locally on your Mac (with zero background polling when idle) and never reads or transmits your personal files, photos, browsing history, or keystrokes.
> - To turn off the expanded **Live Activity** indicator, click **`ⓘ`** next to **Window Switcher** in **System & App Protection Override** and toggle off **Live Activity**.

### macOS 27.0 – 27.2

1. Press the hotkey once (or open **Settings...**) and click **"Open System Settings"**
2. Go to **System Settings** → **Privacy & Security** → **Device Control and Data Access** and toggle on **Window Switcher**

### macOS 15 (Sequoia) & macOS 26 (Tahoe)

1. Press the hotkey once (or open **Settings...**) and click **"Open System Settings"**
2. Go to **System Settings** → **Privacy & Security** → **Accessibility** and toggle on **Window Switcher**

### Troubleshooting

If the hotkey doesn't respond or window switching stops working (for example, after reinstalling):

1. Open **System Settings** → **Privacy & Security**, then open **System & App Protection Override** (macOS 27.3+), **Device Control and Data Access** (macOS 27.0–27.2), or **Accessibility** (macOS 15 / 26)
2. Locate **Window Switcher** in the list
3. Click `−` to remove it and click `+` to re-add it (or toggle it off and back on in macOS 27.2 and earlier)
4. Click the Window Switcher icon in the menu bar → **Quit Window Switcher**
5. Relaunch **Window Switcher**

---

## License

Copyright © 2026 Guokai Han. All Rights Reserved.

Free to download and use for both personal and commercial purposes. Redistribution, modification, and reverse engineering are prohibited. Distributed exclusively via official [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) — see [LICENSE](./LICENSE) for full terms.
