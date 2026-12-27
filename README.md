<div align="center">

# WindHawk Mods

**个人精选 Windows 桌面、开始菜单与资源管理器 Windhawk 原生 C++ Mod 集合**

<sub>零后台常驻进程 · 直接挂载系统外壳 · 双击隐藏桌面图标 · 亚克力毛玻璃开始菜单 · 剪贴板图片直接粘贴成 PNG</sub>

<p>
  <strong>简体中文</strong>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p>
  <a href="#mod-总览">Mod 总览</a>
  &nbsp;·&nbsp;
  <a href="#模块详解">模块详解</a>
  &nbsp;·&nbsp;
  <a href="#安装步骤">安装步骤</a>
  &nbsp;·&nbsp;
  <a href="#安全须知">安全须知</a>
  &nbsp;·&nbsp;
  <a href="#致谢与协议说明">致谢与协议</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Mods-3-1267b5?style=flat-square" alt="Mods: 3">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/Runtime-Windhawk-1f6feb?style=flat-square" alt="Windhawk">
</p>

</div>

---

## 简介

本仓库收录了一组个人日常使用的 [Windhawk](https://windhawk.net/) 原生 C++ Mod，用于修正 Windows 桌面、开始菜单与文件资源管理器中持续影响手感的交互细节。所有模块均通过 Windhawk 直接运行在对应系统外壳进程内，无独立托盘或后台常驻 EXE。

---

## Mod 总览

| Mod | 源文件与版本 | 目标进程 | 核心能力 |
| :--- | :--- | :--- | :--- |
| **桌面图标双击切换与自动隐藏** | [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) (`v3.4.0`) | `explorer.exe` | 双击桌面空白显隐图标、3–60 秒无操作自动隐藏、全屏自动暂停 |
| **开始菜单亚克力主题美化** | [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) (`v3.4.0`) | `StartMenuExperienceHost.exe`<br>`SearchHost.exe` / `SearchApp.exe` | Windows 11 开始菜单毛玻璃/液态玻璃主题、模糊与配色预设 |
| **资源管理器剪贴板图片直贴** | [`paste_image_explorer_mod.cpp`](./paste_image_explorer_mod.cpp) (`v1.0.0`) | `explorer.exe` | `Ctrl+V` 或右键粘贴直接把截图存为带时间戳的 `.png` 文件 |

---

## 模块详解

### 1. ZenDesktop：桌面图标双击切换与自动隐藏

> 文件：[`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) · 架构：`x86-64` · 作者标记：`StarsOfDeduce`

- **原生命中检测**：仅双击桌面空白区域时切换图标显示/隐藏，双击文件、文件夹或快捷方式保持正常打开行为。
- **全局闲置自动隐藏**：基于 `GetLastInputInfo()` 检测全系统键鼠输入，可在 3–60 秒无操作后自动隐藏桌面图标。
- **智能恢复与状态隔离**：任意键鼠输入即刻恢复自动隐藏的图标，但不会干扰用户手动双击隐藏的状态。
- **高稳定重挂与全屏避让**：资源管理器重启或拔插显示器时自动重新挂载；检测到全屏窗口时暂停自动隐藏逻辑。
- **零额外界面开销**：调用原生 `WM_COMMAND (0x7402)` 信号，保留系统渐隐动画且不打乱桌面图标排列。

### 2. ZenDesktop：开始菜单亚克力主题美化

> 文件：[`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) · 架构：`x86-64` · 作者标记：`StarsOfDeduce`

- 为 Windows 11 开始菜单提供可配置的亚克力与磨砂玻璃视觉效果。
- 内置多套模糊度、色调与透明度预设，涵盖浅色、深色、蓝色、青色以及液态玻璃风格。
- 支持对兼容版本开始菜单的布局与标签可见性进行微调。
- 基于 m417z 的 Start Menu Styler 与社区主题体系扩展构建。

### 3. 资源管理器剪贴板图片直接粘贴为文件

> 文件：[`paste_image_explorer_mod.cpp`](./paste_image_explorer_mod.cpp) · 目标：`explorer.exe` · 作者标记：`Antigravity`

- 自动识别剪贴板中的 PNG、DIB 与位图图像数据（兼容微信、浏览器及常见截图工具）。
- 在桌面、文件夹或文件对话框内直接按 `Ctrl + V` 或使用右键「粘贴」，即自动落盘为 PNG 文件。
- 默认生成形如 `PastedImage_20261023_142530.png` 的时间戳文件名，重名时自动追加序号后缀。
- 直接集成于资源管理器进程，无需常驻独立监听程序。

---

## 安装步骤

1. 下载并安装 [Windhawk](https://windhawk.net/)。
2. 打开 Windhawk，进入高级工具并新建一个 Mod（**Create a new mod**）。
3. 复制本仓库中对应 `.cpp` 文件的**完整源码**并粘贴至 Windhawk 编辑器。
4. 点击保存并编译（Windhawk 会自动拉取编译组件并注入元数据声明的目标进程）。
5. 根据需要调整 Mod 设置项后启用即可。

> [!TIP]
> 若 Windows 系统更新或 Windhawk 升级后出现编译失败，请先在 Windhawk 中禁用对应 Mod，再检查源码或提交 Issue 排查。

---

## 安全须知

> [!WARNING]
> 本仓库中的所有模块均为**原生系统进程注入 Mod**。代码缺陷或 Windows 内部外壳结构变更可能导致资源管理器、开始菜单或搜索进程重启或不稳定。

- **逐个测试**：每次仅启用一个新 Mod 进行验证，并保留随时打开 Windhawk 禁用模块的操作路径。
- **系统版本波动**：Windows 外壳内部实现并非稳定公开 API，大版本更新后可能需要适配。
- **剪贴板路径留意**：图片直贴模块会将图像写入当前资源管理器选中的目录，粘贴敏感截图前请确认目标文件夹。

---

## 致谢与协议说明

| 项目 / 文件 | 归属与协议说明 |
| :--- | :--- |
| [Windhawk](https://windhawk.net/) | 由 m417z / Ramen Software 打造 |
| [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) | 桌面交互思路参考 [Lanbo](https://github.com/Liset999) 与 m417z 的工作 |
| [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) | 源码头明确声明基于 **GNU General Public License v3.0 (GPL-3.0)** 发布并保留上游致谢 |
| 仓库整体协议 | 本仓库未声明统一的仓库级许可证，二次分发前请逐一核对各 `.cpp` 文件头部与上游条款 |
