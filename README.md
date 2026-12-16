> [中文版](./README-zh.md)

# Window Switcher

A lightweight, native macOS menu-bar utility combining **visual same-app window switching** and **keyboard-driven window layout & multi-display tiling** in a single app.

## Features

### 1. Same-App Window Switcher
- **Customizable Trigger Shortcut**: Default `⌥` + `` ` `` (Option + Backtick), with 4 built-in presets (`⌥`+`` ` ``, `⌥`+`⇥`, `⌘`+`` ` ``, `⌃`+`` ` ``) plus click-to-record **Custom...** shortcuts
- **Forward & Reverse Cycling**: Press the shortcut repeatedly to cycle forward, or hold `Shift` + shortcut to cycle backward; release the modifier key to focus the highlighted window (automatically restores minimized windows)
- **Keyboard & Mouse Friendly**: Navigate the translucent native HUD with `Tab` / arrow keys (`↑` `↓`), confirm with `Return` or a direct mouse click, or press `Esc` to cancel

### 2. Keyboard Window Layout & Tiling
A modern, native window snapping and multi-monitor layout engine (a clean successor to classic Spectacle):

#### Default Shortcuts (6 Daily Essentials)
Only the 6 most common actions are bound out of the box so Window Switcher stays out of the way of your other apps:

| Action | Default Shortcut | Behavior |
| :--- | :--- | :--- |
| **Center (Smart Center)** | `⌃⌥C` | Centers an off-center window at its current size; pressing again (or on a maximized window) toggles an **80% centered size** |
| **Fullscreen (Maximize)** | `⌃⌥F` | Fills the usable screen area while respecting the menu bar and Dock |
| **Left Half** | `⌃⌥←` | Snaps to the left half; repeated presses cycle **`1/2 → 2/3 → 1/3`** widths |
| **Right Half** | `⌃⌥→` | Snaps to the right half; repeated presses cycle **`1/2 → 2/3 → 1/3`** widths |
| **Next Display** | `⌃⌥⌘→` | Moves to the next monitor (scales tiled windows proportionally; keeps floating window size) |
| **Previous Display** | `⌃⌥⌘←` | Moves to the previous monitor |

#### 10 Optional Extended Actions
Unbound by default and ready to record with one click in **Settings → Window Layout**:
- **Halves & Quarters**: `Top Half`, `Bottom Half`, `Upper Left`, `Lower Left`, `Upper Right`, `Lower Right` (quarters also support `1/2 → 2/3 → 1/3` ratio cycling)
- **Orientation-Aware Thirds**: `Next Third`, `Previous Third` — cycles 3 vertical columns on landscape displays, or 3 horizontal rows on portrait displays
- **Edge-Anchored Sizing**: `Make Larger`, `Make Smaller` — resizes stepwise while keeping any snapped screen edges flush
- **Uniform Window Gaps**: Adjustable `0 pt` (seamless), `6 pt`, `10 pt`, or `16 pt` outer margins and inner split gutters
- **Smooth Across Modern Apps**: Instant resize on Chrome & Electron apps, cross-Retina/4K display clamping prevention, and clean outer-edge alignment for character-grid windows like Terminal

### 3. Native, Ultra-Lightweight & Multilingual
- **Pure AppKit Architecture**: No Dock icon, ~14 MB physical memory footprint, zero background polling when idle, and instant UI deallocation when closed
- **Shortcut Conflict Detection**: Automatically detects shortcuts occupied by macOS or other apps and shows a non-intrusive reminder in the menu bar and Settings with one-click retry
- **8 Built-in Languages**: Automatically adapts to your macOS system language — **English (default), Simplified Chinese, Traditional Chinese, Japanese, French, German, Spanish, and Portuguese**
- **Launch at Login & One-Click Updates**: Optional startup at login and built-in GitHub Releases update check

---

## System Requirements

- macOS 15.0 (Sequoia) or later (fully compatible with macOS 15, 26, and 27.3+)
- Apple Silicon Mac (M1 or later)

---

## Installation

1. Go to the [Releases](https://github.com/hanguokai/window-switcher/releases) page and download the latest `.dmg` file
2. Open the downloaded DMG file
3. Drag **Window Switcher** into the **Applications** folder
4. Launch **Window Switcher** from Applications
5. On first use, grant the required window-control permission in **System Settings** according to your macOS version (see [Permissions Setup](#permissions-setup) below)

## Usage

### Switching Windows Within the Active App
1. Open multiple windows of the same app (e.g., multiple Finder, browser, or editor windows)
2. Press `⌥` + `` ` `` (Option + Backtick) to open the window switcher overlay
3. Keep pressing `⌥` + `` ` `` to cycle forward (hold `Shift` to cycle backward), or click a window directly with the mouse
4. Release the modifier key (or press `Return`) to focus the selected window, or press `Esc` to cancel

### Snapping & Moving Windows
- Focus any standard window and press a layout shortcut — for example `⌃⌥←` / `⌃⌥→` to tile left/right (press repeatedly for `1/2 → 2/3 → 1/3`), `⌃⌥C` for Smart Center, `⌃⌥F` to maximize, or `⌃⌥⌘→` to move across displays.
- Open **Settings... → Window Layout** to customize shortcuts, enable optional quarter/third/resize actions, or configure **Window Gap** (`0 / 6 / 10 / 16 pt`).

### Menu Bar Options

Click the Window Switcher icon in the menu bar:

- **Settings...** (`⌘,`) — Manage permissions, customize Window Switcher & Window Layout shortcuts, configure window gaps, toggle Launch at Login, and check for updates
- **Quit Window Switcher** (`⌘Q`) — Quit the app

*(If a configured shortcut is already in use by macOS or another running app, a non-intrusive conflict item also appears in the menu for quick review.)*

---

## Updating

1. Click the Window Switcher icon in the menu bar → **Settings...**
2. Under **General → About**, click **Check for Updates**
3. If a new version is available, click **Download** to open the release page in your browser (or visit [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) directly)
4. Download the new `.dmg` file
5. Open the new DMG, drag **Window Switcher** into **Applications** (click **Replace** when prompted), and launch the updated app (any previous running instance is automatically replaced on launch)

---

## Permissions Setup

Window Switcher requires system window-control permission to enumerate, focus, move, and resize windows when you press shortcuts. Apple renamed and restructured this setting across recent macOS releases:

### macOS 27.3 and Later

Starting in macOS 27.3, Apple moved this permission for window managers and productivity utilities to **System & App Protection Override**:

1. Open menu bar → **Settings... → General** and click **Grant Permission** (or press a shortcut once) to register the app and open **System Settings** → **Privacy & Security** → **System & App Protection Override**
2. Click the **`+`** button at the bottom-left of the list and select **Window Switcher** under **Recently Requested** (or click **Choose App…** and pick **Window Switcher** from **Applications**)
3. In the confirmation sheet, click **Override System Protections** on the lower-left *(note: choosing the default "Choose Apps" button restricts Window Switcher to selected apps only)*
4. Click **OK** next to each of the 5 security disclosures, then click **Allow System & App Protection Override** and confirm with Touch ID or your password

> **Privacy & Live Activity Note**:
> - macOS 27.3 displays the same generic data-risk warning for all window managers and productivity utilities. Window Switcher runs 100% locally on your Mac (with zero background polling when idle — it only reads window geometry at the exact moment a shortcut is pressed) and never accesses or transmits your personal files, photos, browsing history, or keystrokes.
> - To turn off the expanded **Live Activity** indicator, click **`ⓘ`** next to **Window Switcher** in **System & App Protection Override** and toggle off **Live Activity**.

### macOS 27.0 – 27.2

1. Open **Settings... → General** and click **Grant Permission** (or press a shortcut once)
2. Go to **System Settings** → **Privacy & Security** → **Device Control and Data Access** and toggle on **Window Switcher**

### macOS 15 (Sequoia) & macOS 26 (Tahoe)

1. Open **Settings... → General** and click **Grant Permission** (or press a shortcut once)
2. Go to **System Settings** → **Privacy & Security** → **Accessibility** and toggle on **Window Switcher**

### Troubleshooting

If shortcuts do not respond after reinstalling or moving the app:

1. Open **System Settings** → **Privacy & Security**, then open **System & App Protection Override** (macOS 27.3+), **Device Control and Data Access** (macOS 27.0–27.2), or **Accessibility** (macOS 15 / 26)
2. Locate **Window Switcher** in the list
3. Click `−` to remove it and click `+` to re-add it (or toggle it off and back on in macOS 27.2 and earlier)
4. Relaunch **Window Switcher**

---

## License

Copyright © 2026 Guokai Han. All Rights Reserved.

Free to download and use for both personal and commercial purposes. Redistribution, modification, and reverse engineering are prohibited. Distributed exclusively via official [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) — see [LICENSE](./LICENSE) for full terms.
