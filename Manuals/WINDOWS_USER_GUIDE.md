# DayZ Suite — Windows installation

**1.0.0 RC9 · 29 December 2026**

RC9 is the current portable Windows x64 release.

- [RC9 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc9)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256)

1. Download the complete ZIP and checksum from the release page. In PowerShell, compare its SHA-256 to the line in DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256. If it differs, download again.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc9-Windows-x64.zip
   ```

2. Extract all files to a writable folder, e.g. Documents\DayZSuite-RC9. Start Run-DayZSuite.cmd in that folder, not inside the ZIP. Keep the executable, DLLs, Qt plugins, Python and helpers together. No installer or administrator account is normally needed. Do not overwrite your existing projects.
3. If it does not start, check extraction, free space, security software quarantine and the launch diagnostics. Do not disable security protections; confirm the file is from the official download repository. Scan the locally installed DayZ and Workshop content. Back up projects, test your mod and keep the reports. Physical Windows GUI/GPU and DayZ validation remain required.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE.md) · [Manual](USER_MANUAL.md)

Both packages include the full updated RC9 manuals in the Manuals folder; a separate manuals ZIP is also available from the release.


RC9 passed 62 native, 164 Python and 5 PBO-helper tests per platform; the packaged Linux AppImage passed X11 and Wayland UI smoke tests, and the Windows portable runtime audit passed. Physical desktop/GPU and DayZ tests remain required.


If the application opens, use Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Review the local redacted preview before sharing. If it cannot start, keep the terminal/launcher error and any available previous-session log; very early startup failures may not be captured.

## RC9 — Preview, recovery and workspace improvements

- In **Collection Wizard → Collections → Collection tools → Preview**, select a saved item; a loading indicator appears. Use **Retry** if loading fails. Choose compact, standard or large preview size and a viewing angle; these choices are remembered. Collapsing the preview or selecting a different item cancels unnecessary work. The Linux AppImage now includes the offscreen runtime.
- **Menu → Recover autosaved project…** opens a separate local recovery copy. Automatic snapshots run approximately every 90 seconds when the unified project has eligible saved module changes or committed wizard metadata. Original project files are not overwritten; unfinished Studio drafts are not automatically saved. Use **Save As** after recovery. Toggle automatic recovery in Settings.
- In the collection tree, right-click for **Undo collection change** / **Redo collection change** (or use Ctrl+Z and platform-standard Redo). A changed or missing snapshot blocks unsafe restoration.
- In Asset Library choose **All assets**, **Favourites** or **Recently used** and use the star or the context menu to add/remove favourites. The context menu can copy the asset name.
- **Workspace → Remember current workspace layout** remembers the normal workspace. Common artwork and preview dialogs remember their size and position. **Menu → Keyboard shortcuts…** shows available shortcuts.
- **Settings → Resource usage…** shows logical CPUs, available RAM, the resource budget and retained preview-cache usage. **Clear temporary preview caches** clears temporary images/analysis, not projects or export files.
- The export summary shows the actual number and total MiB of PBOs. Decal composition and export engines are unchanged.

