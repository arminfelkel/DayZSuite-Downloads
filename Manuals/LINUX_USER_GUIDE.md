# DayZ Suite — Linux installation

**1.0.0 RC8 · 29 December 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256)

Download the AppImage to a writable folder. In your file manager, open Properties → Permissions and enable executing the file as a program, then double-click from desktop mode. No compilation or Wine is needed. The launcher prefers a live Wayland compositor, falls back to XCB/XWayland when DISPLAY is available and respects an explicit QT_QPA_PLATFORM setting. If startup fails, run from a terminal to capture diagnostics; you may try `QT_QPA_PLATFORM=xcb` or `QT_QPA_PLATFORM=wayland` explicitly. On systems without working FUSE, try the AppImage extraction fallback. The build uses Ubuntu 24.04 as a baseline; Bazzite, SteamOS and other distributions are targets, not certified platforms. Back up projects, scan only authorized local DayZ/Workshop assets, and test exports in DayZ.

```bash
sha256sum -c DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE.md) · [Manual](USER_MANUAL.md)

Both packages include the full updated RC8 manuals in the Manuals folder; a separate manuals ZIP is also available from the release.


RC8 passed 61 native, 164 Python and 5 PBO-helper tests per platform; the packaged Linux AppImage passed X11 and Wayland UI smoke tests, and the Windows portable runtime audit passed. Physical desktop/GPU and DayZ tests remain required.


If the application opens, use Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Review the local redacted preview before sharing. If it cannot start, keep the terminal/launcher error and any available previous-session log; very early startup failures may not be captured.
