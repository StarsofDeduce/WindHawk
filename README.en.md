<div align="center">

# WindHawk Mods

**Personal native C++ Windhawk mods refining the Windows desktop, Start menu, and File Explorer**

<sub>Zero background daemons · Shell-native hooks · Double-click desktop icon toggle · Acrylic Start menu · Paste clipboard images as PNG</sub>

<p>
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <strong>English</strong>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p>
  <a href="#mod-overview">Overview</a>
  &nbsp;·&nbsp;
  <a href="#mod-details">Details</a>
  &nbsp;·&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;·&nbsp;
  <a href="#safety-notes">Safety</a>
  &nbsp;·&nbsp;
  <a href="#attribution--licensing">Licensing</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Mods-3-1267b5?style=flat-square" alt="Mods: 3">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/Runtime-Windhawk-1f6feb?style=flat-square" alt="Windhawk">
</p>

</div>

---

## Overview

A curated collection of personal [Windhawk](https://windhawk.net/) native C++ mods that refine persistent interaction rough edges across the Windows desktop, Start menu, and File Explorer. Each mod runs directly inside its target shell process via Windhawk with zero standalone background executables.

---

## Mod Overview

| Mod | Source &amp; Version | Target Process(es) | Summary |
| :--- | :--- | :--- | :--- |
| **ZenDesktop: Desktop Icon Toggle** | [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) (`v3.4.0`) | `explorer.exe` | Double-click empty desktop to toggle icons, 3–60 s idle auto-hide, fullscreen-aware |
| **ZenDesktop: Start Menu Acrylic** | [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) (`v3.4.0`) | `StartMenuExperienceHost.exe`<br>`SearchHost.exe` / `SearchApp.exe` | Configurable acrylic &amp; liquid-glass Start menu styling with blur/color presets |
| **Paste Clipboard Images in Explorer** | [`paste_image_explorer_mod.cpp`](./paste_image_explorer_mod.cpp) (`v1.0.0`) | `explorer.exe` | Press `Ctrl+V` or Paste to save copied images directly as timestamped PNG files |

---

## Mod Details

### 1. ZenDesktop: Desktop Icon Toggle and Auto-Hide

> File: [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) · Arch: `x86-64` · Author metadata: `StarsOfDeduce`

- **Native hit-testing**: double-click empty desktop space to hide or show icons while preserving normal double-click opening on icons, folders, and shortcuts.
- **System-wide inactivity auto-hide**: uses `GetLastInputInfo()` to optionally hide desktop icons after 3–60 seconds of genuine system idle time.
- **Smart auto-restore**: restores auto-hidden icons immediately on mouse or keyboard input without altering manually hidden icons.
- **Resilient hooking & fullscreen pause**: reattaches cleanly when Explorer restarts or displays change, and pauses inactivity hiding around fullscreen windows.
- **Native Windows signaling**: dispatches `WM_COMMAND (0x7402)` so native fade animations and icon layouts remain intact.

### 2. ZenDesktop: Start Menu Acrylic Styler

> File: [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) · Arch: `x86-64` · Author metadata: `StarsOfDeduce`

- Adds configurable acrylic and frosted-glass themes to the Windows 11 Start menu.
- Includes blur, tint, opacity, and color presets (light, dark, blue, cyan, and liquid-glass-inspired looks).
- Provides layout and label-visibility controls for supported Start menu variants.
- Built on m417z's Start Menu Styler and its community theme framework.

### 3. Paste Clipboard Images as Files in Explorer

> File: [`paste_image_explorer_mod.cpp`](./paste_image_explorer_mod.cpp) · Target: `explorer.exe` · Author metadata: `Antigravity`

- Detects PNG, DIB, and bitmap clipboard image formats from browsers, messaging apps, and screenshot tools.
- Saves copied images directly as PNG files in Desktop, folders, or file dialogs via `Ctrl + V` or right-click Paste.
- Generates timestamped filenames such as `PastedImage_20261023_142530.png` with automatic numeric collision suffixes.
- Runs directly inside Explorer with no separate background utility.

---

## Installation

1. Install and open [Windhawk](https://windhawk.net/).
2. Open Advanced Tools and choose **Create a new mod**.
3. Copy the complete contents of the desired `.cpp` file into the Windhawk editor.
4. Save and compile the mod (Windhawk downloads build components and injects into the declared target process).
5. Review the mod's settings and enable it.

> [!TIP]
> If compilation fails after a Windows or Windhawk update, disable the mod in Windhawk first and inspect the source or issue tracker before retrying.

---

## Safety Notes

> [!WARNING]
> These are **native process-injection mods**. Defects or Windows shell changes can restart or destabilize Explorer, Start Menu, or Search.

- Test one mod at a time and keep a way to open Windhawk and disable it.
- Compatibility can shift across Windows updates because shell internals are not a stable public API.
- Verify the active Explorer destination folder before pasting sensitive screenshots with the clipboard mod.

---

## Attribution & Licensing

| Component / File | Attribution & License |
| :--- | :--- |
| [Windhawk](https://windhawk.net/) | Created by m417z / Ramen Software |
| [`zen-desktop-toggle-icons.cpp`](./zen-desktop-toggle-icons.cpp) | Desktop interaction approach draws on work by [Lanbo](https://github.com/Liset999) and m417z |
| [`zen-startmenu-acrylic.cpp`](./zen-startmenu-acrylic.cpp) | Source header declares **GNU General Public License v3.0 (GPL-3.0)** with upstream attribution |
| Repository scope | No single repository-wide license is declared; review per-file headers and upstream terms before redistributing |
