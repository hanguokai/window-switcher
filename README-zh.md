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
5. 首次使用时，请按当前 macOS 版本在**系统设置**中授予窗口控制权限（详见下方[权限设置](#权限设置)）

## 使用方法

1. 启动后，菜单栏会出现双层叠放窗口图标
2. 打开同一应用的多个窗口（例如多个 Finder 窗口或多个浏览器窗口）
3. 按下 `⌥` + `` ` ``（Option + 反引号）呼出窗口切换浮层
4. 继续按 `⌥` + `` ` `` 循环切换目标窗口（按住 `Shift` 反向循环），或直接用鼠标点击列表中的窗口
5. 松开 `Option` 键（或按 `Return` 键），即可聚焦并切换到选中窗口
6. 按 `Esc` 键取消本次切换

### 菜单栏选项

点击菜单栏中的 Window Switcher 图标：

- **Settings...** — 查看/授予系统权限、自定义快捷键、开机自启、检查更新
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

## 权限设置

Window Switcher 需要系统窗口控制权限来读取当前应用的窗口列表并切换窗口焦点。不同 macOS 版本的权限名称与开启方式如下：

### macOS 27.3 及更高版本

Apple 在 macOS 27.3 中将该权限拆分并重命名为 **系统与App保护覆盖（System & App Protection Override）**：

1. 按一次快捷键触发请求（或通过菜单栏 → **Settings...** 点击授权按钮），系统会自动打开 **系统设置** → **隐私与安全性** → **系统与App保护覆盖**
2. 点击列表左下角的 **`+`** 按钮，在 **最近请求（Recently Requested）** 中选择 **Window Switcher**（若未显示，点击 **选取App…** 从 **应用程序** 文件夹中选择 **Window Switcher**）
3. 在弹出的窗口中，点击左下角的 **覆盖系统保护（Override System Protections）** *(注：请勿点击右侧默认的“选取App”，否则无法在所有应用中全局生效)*
4. 依次点击 5 项系统安全说明右侧的 **好（OK）**，再点击左下角 **允许系统与App保护覆盖** 并通过 Touch ID 或密码确认

> **关于系统风险提示与菜单栏蓝标**：
> - macOS 27.3 会对所有窗口管理与效率工具统一展示相同的系统级风险告知页。Window Switcher 完全在本地离线运行（空闲时零后台轮询），不会读取、收集或上传任何个人文件、照片、浏览记录或按键内容。
> - 如需关闭操作时的扩展实时活动提示，可在 **系统与App保护覆盖** 列表中点击 **Window Switcher** 右侧的 **`ⓘ`**，关闭 **实时活动（Live Activity）** 开关。

### macOS 27.0 – 27.2

1. 首次按快捷键时在弹窗中点击 **"打开系统设置"**（或通过 **Settings...** 跳转）
2. 前往 **系统设置** → **隐私与安全性** → **设备控制和数据访问（Device Control and Data Access）**，找到 **Window Switcher** 并开启右侧开关

### macOS 15 (Sequoia) / macOS 26 (Tahoe)

1. 首次按快捷键时在弹窗中点击 **"打开系统设置"**（或通过 **Settings...** 跳转）
2. 前往 **系统设置** → **隐私与安全性** → **辅助功能（Accessibility）**，找到 **Window Switcher** 并开启右侧开关

### 权限故障排除

如果快捷键无响应或无法切换窗口（例如重装应用后），请按以下步骤重置权限：

1. 打开 **系统设置** → **隐私与安全性**，进入对应系统版本的权限页：**系统与App保护覆盖**（macOS 27.3+）、**设备控制和数据访问**（macOS 27.0–27.2）或 **辅助功能**（macOS 15 / 26）
2. 在列表中找到 **Window Switcher**
3. 点击 `−` 将其移除后再点击 `+` 重新添加（或在 macOS 27.2 及更早版本中先关闭开关再重新开启）
4. 点击菜单栏中的 Window Switcher 图标 → **Quit Window Switcher** 退出应用
5. 重新启动 **Window Switcher**

---

## 许可协议

Copyright © 2026 Guokai Han. All Rights Reserved.

本软件免费供个人及商业用途下载使用，禁止二次分发、修改或逆向工程，仅通过官方 [GitHub Releases](https://github.com/hanguokai/window-switcher/releases) 分发。完整条款请参阅 [LICENSE](./LICENSE)。
