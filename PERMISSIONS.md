# Permissions Guide / 权限设置指南

[中文](#中文) | [English](#english)

---

## 中文

[← 返回首页 README](./README.md#中文)

Window Switcher 需要在你按下快捷键时列出、聚焦、移动并调整其他应用的窗口，因此首次使用时需要完成一次系统授权。授权入口会随 macOS 版本而有所不同：

### macOS 27.3 及以上

1. 点击菜单栏中的 Window Switcher 图标 → **设置… → 通用 → 立即授权**，系统将直接跳转到 **系统设置 → 隐私与安全性 → 系统与 App 保护覆盖**。
2. 点击列表左下角的 **`+`**，在 **「最近请求」** 下选中 **Window Switcher**。
3. 在弹出的选择界面中，选择左侧的 **「覆盖系统保护」**（请勿选择「选取 App」，否则快捷键仅对手动勾选的部分应用生效）并按提示确认。

> **关于系统安全提示的说明**：macOS 27.3 会对所有窗口管理与快捷键工具展示完全相同的通用警告模板，并非 Window Switcher 请求读取你的个人数据。Window Switcher **100% 本地离线运行**，仅在你按下快捷键的那一刻读取当前窗口标题与位置，绝不记录键盘输入、不读取文件或浏览历史，且除非你主动点击「检查更新」，否则不会发起任何网络请求。
>
> **隐藏菜单栏扩展提示（可选）**：授权后，如果菜单栏顶部出现「实时活动」扩展状态提示，可在 **系统与 App 保护覆盖** 列表中点击 **Window Switcher** 右侧的 **`ⓘ`**，关闭 **「实时活动」** 开关即可恢复清爽菜单栏。

### macOS 27.0 – 27.2

1. 打开 **系统设置 → 隐私与安全性 → 设备控制与数据访问**。
2. 找到 **Window Switcher** 并打开开关。

### macOS 15 (Sequoia) 与 macOS 26 (Tahoe)

1. 打开 **系统设置 → 隐私与安全性 → 辅助功能**。
2. 找到 **Window Switcher** 并打开开关。

### 常见问题排查

如果移动应用位置、覆盖更新或重装后快捷键无响应：

1. 打开 **系统设置 → 隐私与安全性**，进入对应当前系统版本的权限面板。
2. 选中 **Window Switcher**，点击左下角 **`−`** 移除后，再点击 **`+`** 重新添加（在 macOS 27.2 及更早版本中，也可以将开关先关闭再重新开启）。
3. 退出并重新启动 Window Switcher。

---

## English

[← Back to README](./README.md#english)

Window Switcher needs system window-control permission so shortcuts can list, focus, move, and resize windows across your apps. The permission pane name varies by macOS version:

### macOS 27.3 and Later

1. Click the Window Switcher menu bar icon → **Settings… → General → Grant Permission** to jump directly to **System Settings → Privacy & Security → System & App Protection Override**.
2. Click **`+`** at the bottom-left and choose **Window Switcher** under **Recently Requested**.
3. Choose **Override System Protections** on the left (do not pick “Choose Apps”, which restricts shortcuts to manually selected apps only) and confirm.

> **About the macOS 27.3 security warning**: macOS 27.3 displays the exact same generic warning template for every window manager and keyboard-shortcut utility—not a list of personal data requested by Window Switcher. Window Switcher runs **100% offline locally on your Mac**, only inspects window titles and positions at the moment you press a shortcut, never logs keystrokes or accesses your files/browsing data, and never connects to the internet unless you manually click **Check for Updates**.
>
> **Optional — hide the menu bar Live Activity banner**: After granting permission, if macOS displays an expanded Live Activity indicator in the menu bar, click **`ⓘ`** next to **Window Switcher** in **System & App Protection Override** and turn off **Live Activity**.

### macOS 27.0 – 27.2

1. Open **System Settings → Privacy & Security → Device Control and Data Access**.
2. Turn on **Window Switcher**.

### macOS 15 (Sequoia) & macOS 26 (Tahoe)

1. Open **System Settings → Privacy & Security → Accessibility**.
2. Turn on **Window Switcher**.

### Troubleshooting

If shortcuts stop responding after moving, updating, or reinstalling the app:

1. Open **System Settings → Privacy & Security** and open the permission pane for your macOS version.
2. Select **Window Switcher**, remove it with **`−`**, and add it back with **`+`** (or toggle the switch off and back on in macOS 27.2 and earlier).
3. Quit and relaunch Window Switcher.
