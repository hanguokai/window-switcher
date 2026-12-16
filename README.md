> [中文版](./README-zh.md)

# Window Switcher

A practical macOS menu-bar utility for **switching between multiple windows of the current app** and **managing window positions & sizes** with keyboard shortcuts.

## Features

### 1. Switch Windows Within the Current App
When you have multiple browser, Finder, or editor windows open, switch directly between windows of the active app without cycling through unrelated apps:
- **Shortcut Trigger**: Press `⌥` + `` ` `` (Option + Backtick) by default; choose from 4 built-in presets or record your own custom shortcut in Settings
- **Quick Forward & Reverse**: Press repeatedly to cycle forward, hold `Shift` + shortcut to cycle backward, and release the modifier key to switch to the selected window (minimized windows are restored automatically)
- **Arrow Keys & Mouse Support**: When the window list is open, you can also pick a window using the `↑` / `↓` arrow keys or a direct mouse click, or press `Esc` to cancel

### 2. Window Position & Size Management
Arrange windows side by side, center a document comfortably, or move a window to an external monitor without dragging borders with the mouse.

Only 6 everyday shortcuts are enabled by default so they won't get in the way of your other apps:

| Action | Default Shortcut | What It Does |
| :--- | :--- | :--- |
| **Center** | `⌃⌥C` | Centers the window at its current size; press again (or on a maximized window) to toggle a comfortable **80% centered size** |
| **Maximize** | `⌃⌥F` | Fills the available screen area (excluding the menu bar and Dock) |
| **Left Half** | `⌃⌥←` | Places the window on the left half; press repeatedly to cycle **`1/2 → 2/3 → 1/3`** widths |
| **Right Half** | `⌃⌥→` | Places the window on the right half; press repeatedly to cycle **`1/2 → 2/3 → 1/3`** widths |
| **Next Display** | `⌃⌥⌘→` | Moves the window to the next monitor |
| **Previous Display** | `⌃⌥⌘←` | Moves the window to the previous monitor |

- **More Layout Options on Demand**: In **Settings → Window Layout**, you can assign shortcuts for *Top / Bottom Half*, *Four Corners (Quarters)*, *Thirds* (3 columns on landscape screens, 3 rows on vertical screens), and *Make Larger / Smaller*
- **Adjustable Window Gaps**: Keep windows flush (`0 pt`) or add clean spacing (`6 pt`, `10 pt`, or `16 pt`) around and between tiled windows

### 3. Other Highlights
- **Native & Lightweight**: Built natively for macOS — tiny download size, low memory usage, and lives quietly in the menu bar without cluttering your Dock
- **Multilingual**: Supports English, Simplified Chinese, Traditional Chinese, Japanese, French, German, Spanish, and Portuguese (automatically follows your system language)
- **Launch at Login & Version Check**: Can start automatically when you log in, with a built-in version check in Settings to see when a new release is available

---

## System Requirements

- macOS 15.0 (Sequoia) or later
- Apple Silicon Mac (M1 or later)

---

## Installation

1. Go to the [Releases](https://github.com/hanguokai/window-switcher/releases) page and download the latest `.dmg` file
2. Open the downloaded DMG file and drag **Window Switcher** into the **Applications** folder
3. Launch **Window Switcher** from Applications
4. On first use, grant the required window-control permission in **System Settings** according to your macOS version (see [Permissions Setup](#permissions-setup) below)

---

## Updating

1. Click the Window Switcher icon in the menu bar → **Settings...**
2. Under **General → About**, click **Check for Updates**
3. If a newer version is available, click **Download** to open the release page in your browser (or visit [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) directly)
4. Download the new `.dmg` file, drag **Window Switcher** into **Applications** to replace the old version, and open it

---

## Permissions Setup

Window Switcher needs system permission to list, focus, move, and resize windows when you press shortcuts. Depending on your macOS version, enable it as follows:

### macOS 27.3 and Later

Starting in macOS 27.3, this setting is located under **System & App Protection Override**:

1. Click the menu-bar icon → **Settings... → General** and click **Grant Permission** (or press a shortcut once) to open **System Settings** → **Privacy & Security** → **System & App Protection Override**
2. Click the **`+`** button at the bottom-left of the list and select **Window Switcher** under **Recently Requested** (or click **Choose App…** and pick **Window Switcher** from **Applications**)
3. In the confirmation sheet, click **Override System Protections** on the lower-left *(choosing "Choose Apps" only allows the app to work in specific apps you pick)*
4. Click **OK** next to each of the 5 security notices, then click **Allow System & App Protection Override** and confirm with Touch ID or your password

> **Privacy & Live Activity Note**:
> - macOS 27.3 shows the same standard security notice for all window management utilities. Window Switcher runs completely offline on your Mac and never reads or uploads your personal files, browsing history, or keystrokes.
> - If you prefer not to see the expanded **Live Activity** indicator in the menu bar, click **`ⓘ`** next to **Window Switcher** in **System & App Protection Override** and turn off **Live Activity**.

### macOS 27.0 – 27.2

1. Open **Settings... → General** and click **Grant Permission** (or press a shortcut once)
2. Go to **System Settings** → **Privacy & Security** → **Device Control and Data Access** and turn on **Window Switcher**

### macOS 15 (Sequoia) & macOS 26 (Tahoe)

1. Open **Settings... → General** and click **Grant Permission** (or press a shortcut once)
2. Go to **System Settings** → **Privacy & Security** → **Accessibility** and turn on **Window Switcher**

### Troubleshooting

If shortcuts stop working after reinstalling or moving the app:

1. Open **System Settings** → **Privacy & Security**, then open **System & App Protection Override** (macOS 27.3+), **Device Control and Data Access** (macOS 27.0–27.2), or **Accessibility** (macOS 15 / 26)
2. Select **Window Switcher**, click `−` to remove it, and click `+` to add it back (or toggle the switch off and back on in macOS 27.2 and earlier)
3. Relaunch **Window Switcher**

---

## License

Copyright © 2026 Guokai Han. All Rights Reserved.

Free to download and use for both personal and commercial purposes. Redistribution, modification, and reverse engineering are prohibited. Distributed exclusively via official [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) — see [LICENSE](./LICENSE) for full terms.
