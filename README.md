# DayZ Suite — Windows & Linux

![DayZ Suite](dayz-suite.png)

**Freeware for the DayZ modding community.** DayZ Suite is an independent, unofficial desktop application for creating and organizing custom appearances, equipment configurations and vehicle liveries. It works with authorized, locally installed DayZ and Workshop assets, from design to mod packaging. No subscription is required.

## Features

- **Retexture Studio:** clothing, gear, weapons, animals and infected; patterns, colours, UV masks, independent decals and live 3D previews.
- **Item Configuration Studio:** cargo dimensions, draggable and moveable attachment-slot order, linked inventory families and supported equipment settings.
- **Vehicle Paint Studio:** vehicle bodies, parts, paint surfaces and custom liveries.
- **Collection Wizard:** organized variants, batch texture and decal replacement, category-specific gameplay settings and linked inventory configurations.
- **Resource library:** textures, patterns, masks, decals, materials and icons; search, drag folders within categories, dock or float the library, and preview assets on hover with larger fitted thumbnails and details on the right.
- **Mod export:** PAA textures, separate PBO modules, configuration, classnames, economy XML, reports and preview images. Select export layout, encoding and resolution, or use **Optimize texture storage (protect decals)**; verify final packed texture sizes and formats in Extras/Texture_Encoding_Report.txt.
- **Collection previews:** expandable, read-only saved-item preview with front/back/side views, zoom and an enlarged view across all five categories; RC9 adds adjustable preview size, loading and retry, and fixes the offscreen runtime.
- **Precision colour picker:** choose the rendered 3D viewport, zoom up to 1600%, pan and sample exact rendered pixels.
- **Linked inventory:** RC10 verified classname repair and RC11 order preferences apply to linked families without changing compatible items.
- **Project recovery and navigation:** local committed-revision recovery copies, revision-checked undo/redo, favourites, recently used assets and remembered layout.
- **Troubleshooting:** local session logs, system information and an optional redacted troubleshooting ZIP; no automatic upload or telemetry.
- **Adaptive workspace:** hardware-aware preview workers and cache, draggable toolbar commands and automatic overflow.
- Six interface/documentation languages: English, Deutsch, Español, Français, Русский and 繁體中文.

- **RC12 addon identities:** collection-derived PBO filenames, explicit overrides and unique internal addon identities per master project and module; public classnames and linked inventory settings are preserved.

- **RC13 runtime appearance hotfix:** restores native texture/material paths in final PBOs, including shared and split textures, without changing encoded pixels or public classnames.

## Release status and downloads

**RC13 — latest validated test candidate (not yet public).** Both Windows and Linux packages have passed automated validation. In an actual customer export, all 73 generated texture references resolved to their packed PAA files, with all texture payloads unchanged. The in-game visual test is still outstanding. [RC13 repair notes](RELEASE_NOTES_1.0.0-rc13.md) · [RC13 validation manifest](RELEASE_MANIFEST_1.0.0-rc13.md).

**RC12 — last public release. Known issue:** an internal addon-identity rewrite may produce missing textures/decals in newly exported mods. Preserve projects and wait for RC13 to re-export affected mods. Do not recreate designs or overwrite working deployed exports.

### Public RC12 downloads

| Platform | Package | Checksum |
|---|---|---|
| Windows x64 | [Portable ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip) | [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip.sha256) |
| Linux x86_64 | [AppImage](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage) | [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage.sha256) |

[RC12 release notes and downloads](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc12) · [All releases](https://github.com/arminfelkel/DayZSuite-Downloads/releases) · [RC12 release manifest](RELEASE_MANIFEST_1.0.0-rc12.md)

The privately built RC13 is a **release candidate**, not a final stable release. Both platforms passed all 64 native tests, 179 Python regression tests and 5 embedded PBO-helper tests per platform. The actual Linux AppImage passed X11 and Wayland UI smoke tests, and the exact extracted Windows and Linux runtime passed the saved-appearance preview fixture with asymmetric decal orientation. Physical Windows and Linux GUI/GPU and in-game DayZ validation remain required. The Linux AppImage targets modern x86_64 desktop systems, including Bazzite and SteamOS desktop mode, using Ubuntu 24.04 as its build baseline; compatibility is not certified on all distributions.

**Updating existing exports:** Once RC13 is available to you, back up and reopen the old master project in RC13, save, then re-export to a clean folder. Sign the new PBOs as required and replace all obsolete PBOs on the server and client. Keep the master mod identifier stable; update external addons that explicitly depend on previous internal addon identities. Merely renaming an exported PBO does not repair an internal identity collision or missing runtime texture paths. RC12 exports that appear grey must be regenerated with RC13; no reapplication of saved textures or decals is necessary.

### Windows

Extract the complete portable ZIP into a writable folder, then run `Run-DayZSuite.cmd`. Keep the executable, DLLs, Qt plugins, Python runtime and helpers together. Do not launch from inside the ZIP.

### Linux

Download the AppImage. In your file manager, open **Properties → Permissions**, enable execution as a program and double-click the file in desktop mode. No separate installer, Wine or source compilation is needed. The launcher prefers an active Wayland compositor, uses XCB/XWayland as fallback when available and respects explicitly specified Qt platforms. See the Linux installation guide for terminal diagnostics and a FUSE fallback.

## Manuals and user guides

Online documentation covers RC13, with screenshots from real builds, batch decal replacement, Fit decal, Done editing, collections, inventory, vehicle workflows, asset hover thumbnails, folder drag-and-drop, docking, adaptive resources, draggable overflow commands, final PBO/PAA encoding and resolution verification, the foldable saved-item preview in all five categories, local diagnostics, recovery snapshots, undo/redo, favourites and the improved RC9 preview, RC10 inventory link repair, RC11 precise colour picker, attachment-slot ordering and texture storage optimization, and RC12 collection-derived PBO filenames and unique internal addon identities, plus RC13 runtime texture-path repair. Private RC13 test packages include repair guidance. Public RC12 packages contain older documentation; download the historical [RC12 manuals ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Manuals.zip) for offline use. [Documentation index](Manuals/README.md) · [Screenshot notes](Manuals/screenshots/README.md).

| Language | Quick guide | User manual | Windows | Linux |
|---|---|---|---|---|
| English | [Guide](Manuals/USER_GUIDE.md) | [Manual](Manuals/USER_MANUAL.md) | [Windows installation](Manuals/WINDOWS_USER_GUIDE.md) | [Linux installation](Manuals/LINUX_USER_GUIDE.md) |
| Deutsch | [Anleitung](Manuals/USER_GUIDE_DE.md) | [Handbuch](Manuals/USER_MANUAL_DE.md) | [Windows-Installation](Manuals/WINDOWS_USER_GUIDE_DE.md) | [Linux-Installation](Manuals/LINUX_USER_GUIDE_DE.md) |
| Español | [Guía](Manuals/USER_GUIDE_ES.md) | [Manual](Manuals/USER_MANUAL_ES.md) | [Instalación Windows](Manuals/WINDOWS_USER_GUIDE_ES.md) | [Instalación en Linux](Manuals/LINUX_USER_GUIDE_ES.md) |
| Français | [Guide](Manuals/USER_GUIDE_FR.md) | [Manuel](Manuals/USER_MANUAL_FR.md) | [Installation Windows](Manuals/WINDOWS_USER_GUIDE_FR.md) | [Installation Linux](Manuals/LINUX_USER_GUIDE_FR.md) |
| Русский | [Руководство](Manuals/USER_GUIDE_RU.md) | [Справочник](Manuals/USER_MANUAL_RU.md) | [Установка Windows](Manuals/WINDOWS_USER_GUIDE_RU.md) | [Установка Linux](Manuals/LINUX_USER_GUIDE_RU.md) |
| 繁體中文 | [指南](Manuals/USER_GUIDE_ZH_TW.md) | [手冊](Manuals/USER_MANUAL_ZH_TW.md) | [Windows 安裝](Manuals/WINDOWS_USER_GUIDE_ZH_TW.md) | [Linux 安裝](Manuals/LINUX_USER_GUIDE_ZH_TW.md) |


## Community feedback

[Community feedback guide](COMMUNITY.md) · Use [GitHub Discussions](https://github.com/arminfelkel/DayZSuite-Downloads/discussions) for questions, suggestions and version-specific testing experiences. For reproducible defects, use [Issues](https://github.com/arminfelkel/DayZSuite-Downloads/issues). Include your DayZ Suite version, Windows/Linux distribution, steps, expected and actual behavior, and optional screenshots or relevant export report excerpts. Do not include credentials, private server data, signing keys or full game/mod assets.

## Licensing and community

DayZ Suite is independent, unofficial freeware. DayZ is a trademark of Bohemia Interactive a.s. Only use assets you have permission to modify and distribute. Third-party components retain their own licenses; the packages contain notices and build-package manifests. The application development repository remains private. [Earlier third-party source archives](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v0.9.9.9.37-alpha) remain accessible; [RC12 third-party notices and source references](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/RC12-Third-Party-Notices.zip) provide the public package manifests and links. Back up your projects and test exports in DayZ before publishing mods.


