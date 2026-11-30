> [English](./README.md)

# Window Switcher

轻量级原生 macOS 窗口快速切换工具 —— 在**当前激活应用**的多个窗口之间快速切换。

## 功能特性

- **全局快捷键**：默认 `⌥` + `` ` ``（Option + 反引号）触发，可在设置中选择多种常用快捷键组合
- **正反向循环切换**：按快捷键正向循环选择窗口，按住 `Shift` + 快捷键反向循环，松开修饰键立即确认切换
- **键鼠双模交互**：浮层呼出后支持 `Tab` / 方向键（`↑` `↓`）选择、`Return` 确认、`Esc` 取消，也支持直接用鼠标点击目标窗口
- **轻量原生常驻**：纯原生 AppKit 构建，无 Dock 图标，极低内存占用
- **开机自启**：支持登录系统时自动启动
- **检查更新**：在设置面板一键检查新版本

## 系统要求

- macOS 15.0 (Sequoia) 或更高版本
- Apple Silicon 芯片 Mac（M1 及以上）

---

## 安装

1. 前往 [Releases](https://github.com/hanguokai/window-switcher/releases) 页面，下载最新版本的 `.dmg` 安装包
2. 打开下载的 DMG 文件
3. 将 **Window Switcher** 拖拽到 **Applications** 文件夹
4. 从 Applications 中启动 **Window Switcher**
5. 首次使用时，系统会提示授予 **Accessibility（辅助功能）权限**，点击 **"Open System Settings"** 开启即可（详见下方说明）

## 使用方法

1. 启动后，菜单栏会出现双层叠放窗口图标
2. 打开同一应用的多个窗口（例如多个 Finder 窗口或多个浏览器窗口）
3. 按下 `⌥` + `` ` ``（Option + 反引号）呼出窗口切换浮层
4. 继续按 `⌥` + `` ` `` 循环切换目标窗口（按住 `Shift` 反向循环），或直接用鼠标点击列表中的窗口
5. 松开 `Option` 键（或按 `Return` 键），即可聚焦并切换到选中窗口
6. 按 `Esc` 键取消本次切换

### 菜单栏选项

点击菜单栏中的 Window Switcher 图标：

- **Settings...** — 查看/授予辅助功能权限、自定义快捷键、开机自启、检查更新
- **Quit Window Switcher** — 退出应用

---

## 更新

1. 点击菜单栏中的 Window Switcher 图标 → **Settings...**
2. 在 **About** 区域点击 **Check for Updates**
3. 若有新版本，点击 **Download** 按钮打开下载页面（也可直接访问 [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) 页面）
4. 下载新版 `.dmg` 文件
5. 点击菜单栏中的 Window Switcher 图标 → **Quit Window Switcher** 退出当前版本
6. 打开新版 DMG，将 **Window Switcher** 拖入 **Applications** 文件夹，并在提示时点击**“替换”**
7. 重新启动 **Window Switcher**

---

## Accessibility 权限

Window Switcher 需要 macOS 辅助功能（Accessibility）权限来读取当前应用的窗口列表并切换窗口焦点。

### 首次授权

首次按下快捷键时，系统会自动弹出授权提示，点击 **"Open System Settings"** 并在列表中开启 **Window Switcher** 即可。

也可以随时通过菜单栏 → **Settings...** 查看权限状态或跳转系统设置授权。

### 权限故障排除

如果快捷键无响应或无法切换窗口，请按以下步骤重置权限：

1. 打开 **系统设置** → **隐私与安全性** → **辅助功能**
2. 在列表中找到 **Window Switcher**
3. 先将其**关闭**（或点击 `−` 移除），再重新**开启**（或点击 `+` 重新添加）
4. 点击菜单栏中的 Window Switcher 图标 → **Quit Window Switcher** 退出应用
5. 重新启动 **Window Switcher**

---

## 许可协议

Copyright © 2026 Guokai Han. All Rights Reserved.

本软件免费供个人及商业用途下载使用，禁止二次分发、修改或逆向工程，仅通过官方 [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) 分发。完整条款请参阅 [LICENSE](./LICENSE)。
