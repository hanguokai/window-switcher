# Window Switcher

[中文](#中文) | [English](#english)

---

## 中文

专为 macOS 15.0+（Apple Silicon）打造的原生菜单栏窗口切换与快捷键分屏工具，应用体积不到 1 MB，内存占用极低。

> **详细功能介绍、截图与演示视频请访问产品网站：[https://guokai.dev/window-switcher/](https://guokai.dev/window-switcher/)**

### 核心亮点

- **双模式可视化窗口切换**：支持同应用多窗口切换（`` ⌥` ``）与全部应用多窗口切换（`⌥⇥`），支持**按最近使用排序（MRU）**与**按应用分组**；按 `1–9` 可直达目标窗口，或在面板内直接按 `W` 关闭、`M` 最小化/恢复、`H` 隐藏、`Q` 退出应用，也可按需单独关闭任一模式。
- **全功能快捷键窗口布局**：默认提供 6 个无冲突高频快捷键——居中与智能 80% 居中（`⌃⌥C`）、最大化与还原（`⌃⌥F`）、左右半屏并连续循环 `1/2 → 2/3 → 1/3` 比例（`⌃⌥←`/`→`）、跨显示器移动（`⌃⌥⌘→`/`←`）；另提供 16 项可选布局动作按需录制（与上一窗口并排/互换、上下半屏、四角、横竖屏三等分、超宽屏居中半屏/三分之二/四等分、放大/缩小、还原等）及 4 档窗口间距（`0 / 6 / 10 / 16 pt`）。
- **原生轻量、低内存且防冲突**：纯原生构建，应用体积不到 1 MB；浮窗与设置关闭即释放内存，不占 Dock，仅静默驻留菜单栏；内置快捷键冲突检测，避免与系统或其他应用冲突。
- **100% 本地离线与多语言**：无需账号、云同步或后台联网，仅在触发快捷键时读取当前窗口信息；内置简体中文、繁体中文、English、日本語、Français、Deutsch、Español、Português 共 8 种语言并自动跟随系统。

### 安装

1. 前往 [Releases](https://github.com/hanguokai/window-switcher/releases/latest) 下载最新的 `.dmg` 安装包。
2. 打开 `.dmg`，将 **Window Switcher** 拖入 **应用程序（Applications）** 文件夹。
3. 从「应用程序」启动后，按当前 macOS 版本完成一次系统窗口控制授权（详见 **[权限设置指南](./PERMISSIONS.md#中文)**）。

### 更新

1. 点击菜单栏图标 → **设置… → 通用 → 检查更新**，或直接前往 [Releases](https://github.com/hanguokai/window-switcher/releases/latest) 下载最新版本的 `.dmg`。
2. 点击菜单栏图标 → **退出 Window Switcher**，先退出正在运行的现有程序。
3. 打开 `.dmg`，将新版本拖入 **应用程序（Applications）** 文件夹覆盖安装，重新启动即可。

### 许可协议

详见 [LICENSE](./LICENSE)。

---

## English

A native macOS 15.0+ (Apple Silicon) menu-bar utility for visual window switching and full keyboard window tiling — app size under 1 MB with a minimal memory footprint.

> **Interactive demos, screenshots, and full guide: [https://guokai.dev/window-switcher/](https://guokai.dev/window-switcher/)**

### Highlights

- **Dual-Mode Visual Window Switching**: Switch windows within the active app (`` ⌥` ``) or across all running apps and displays (`⌥⇥`) in **Recent Order (MRU)** or **Grouped by App**; press `1–9` to jump directly, or manage windows in place with `W` (close), `M` (minimize/restore), `H` (hide), and `Q` (quit app), with independent presets, custom shortcuts, or *Off* toggle.
- **Full-Featured Keyboard Window Layout**: 6 conflict-free everyday defaults out of the box — Center & Smart 80% Center (`⌃⌥C`), Fullscreen/restore (`⌃⌥F`), Left/Right Half with `1/2 → 2/3 → 1/3` ratio cycling (`⌃⌥←`/`→`), and Next/Previous Display (`⌃⌥⌘→`/`←`) — plus 16 optional one-click recordable actions (Pair with Previous & swap, Top/Bottom Halves, Quarters, portrait-aware Thirds, Ultrawide Center Half / Two-Thirds / Fourths, Make Larger/Smaller, Restore) and 4 Window Gap options (`0 / 6 / 10 / 16 pt`).
- **Native, Under 1 MB App Size & Conflict-Aware**: Built natively for macOS with an app size under 1 MB; overlays and settings free memory immediately when closed; sits quietly in the menu bar (no Dock icon) with automatic shortcut conflict detection.
- **100% Offline & 8 Languages**: Runs completely offline with no account, cloud sync, or telemetry — only reads window titles and positions at the moment you press a shortcut. Automatically adapts across 8 languages (English, Simplified/Traditional Chinese, Japanese, French, German, Spanish, and Portuguese).

### Installation

1. Download the latest `.dmg` installer from [Releases](https://github.com/hanguokai/window-switcher/releases/latest).
2. Open the DMG and drag **Window Switcher** into your **Applications** folder.
3. Launch from Applications and grant system window-control permission for your macOS version (see **[Permissions Guide](./PERMISSIONS.md#english)**).

### Updating

1. Click the menu bar icon → **Settings… → General → Check for Updates**, or download the latest `.dmg` from [Releases](https://github.com/hanguokai/window-switcher/releases/latest).
2. Click the menu bar icon → **Quit Window Switcher** to exit the currently running app first.
3. Open the `.dmg`, drag the updated app into **Applications** to replace the existing version, and launch it again.

### License

See [LICENSE](./LICENSE).
