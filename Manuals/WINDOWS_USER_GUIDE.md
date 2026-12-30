# DayZ Suite — Windows installation

**1.0.0 RC13 · 30 December 2026**

RC13 is the latest privately validated candidate for Windows and Linux, pending an in-game visual check and public release. RC12 remains the last public package, but affected master exports may have missing textures. Keep existing projects; use RC13 to re-export affected mods when available.

- [RC12 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc12)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip.sha256)

1. Download the complete ZIP and checksum from the release page. In PowerShell, compare its SHA-256 to the line in DayZSuite-1.0.0-rc12-Windows-x64.zip.sha256. If it differs, download again.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc12-Windows-x64.zip
   ```

2. Extract all files to a writable folder, e.g. Documents\DayZSuite-RC13. Start Run-DayZSuite.cmd in that folder, not inside the ZIP. Keep the executable, DLLs, Qt plugins, Python and helpers together. No installer or administrator account is normally needed. Do not overwrite your existing projects.
3. If it does not start, check extraction, free space, security software quarantine and the launch diagnostics. Do not disable security protections; confirm the file is from the official download repository. Scan the locally installed DayZ and Workshop content. Back up projects, test your mod and keep the reports. Physical Windows GUI/GPU and DayZ validation remain required.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE.md) · [Manual](USER_MANUAL.md)

The private RC13 test packages include repair guidance. The public RC12 packages and their offline manuals ZIP remain historical; the current online guides below describe RC13. Download links and example commands use RC12 public filenames until RC13 is published. For private RC13 testing use its actual filenames.


RC13 passed 64 native, 179 Python and 5 PBO-helper tests per platform; the packaged Linux AppImage passed X11 and Wayland UI smoke tests, and the Windows portable runtime audit passed. Physical desktop/GPU and DayZ tests remain required.


If the application opens, use Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Review the local redacted preview before sharing. If it cannot start, keep the terminal/launcher error and any available previous-session log; very early startup failures may not be captured.

## RC9 — Preview, recovery and workspace improvements

- In **Collection Wizard → Collections → Collection tools → Preview**, select a saved item; a loading indicator appears. Use **Retry** if loading fails. Choose compact, standard or large preview size and a viewing angle; these choices are remembered. Collapsing the preview or selecting a different item cancels unnecessary work. The Linux AppImage now includes the offscreen runtime.
- **Menu → Recover autosaved project…** opens a separate local recovery copy. Automatic snapshots run approximately every 90 seconds when the unified project has eligible saved module changes or committed wizard metadata. Original project files are not overwritten; unfinished Studio drafts are not automatically saved. Use **Save As** after recovery. Toggle automatic recovery in Settings.
- In the collection tree, right-click for **Undo collection change** / **Redo collection change** (or use Ctrl+Z and platform-standard Redo). A changed or missing snapshot blocks unsafe restoration.
- In Asset Library choose **All assets**, **Favourites** or **Recently used** and use the star or the context menu to add/remove favourites. The context menu can copy the asset name.
- **Workspace → Remember current workspace layout** remembers the normal workspace. Common artwork and preview dialogs remember their size and position. **Menu → Keyboard shortcuts…** shows available shortcuts.
- **Settings → Resource usage…** shows logical CPUs, available RAM, the resource budget and retained preview-cache usage. **Clear temporary preview caches** clears temporary images/analysis, not projects or export files.
- The export summary shows the actual number and total MiB of PBOs. Decal composition and export engines are unchanged.

## RC10–RC11 — Inventory, precision colour picking and storage

- **Inventory links:** Master export repairs an outdated linked classname only when exactly one packed appearance matches the saved collection, variant, installed source, base class and model family. Missing or ambiguous matches block export. Family settings also apply to future verified generated appearances.
- **Slot order:** In Item Studio, select **Proposed inventory**, then drag a slot onto another slot to move it to that index, or select it and use **Move slot up / Move slot down**. The Slot Designer also has move controls. Original inventory is read-only. Save the project; use **Apply all inventory settings to family** for linked variants. Slots, their compatible items, icons and dimensions are retained. The resulting attachment order is written into the exported configuration; confirm how DayZ displays it on a test server.
- **Colour picker:** In the workspace picker, choose **3D preview** when available, or **Workspace / Current dialog**. Scroll or use +/− to zoom up to 1600%, right/middle-drag to pan, **Fit preview** to reset, and click to sample the original rendered pixel. The swatch and HEX value update under the cursor. Esc cancels. The picker does not change texture pixels.
- **Storage:** In Collection Wizard → Mod setup, click **Optimize texture storage (protect decals)** to select Auto DXT1/DXT5, optional lossless LZO, max 2048 for eligible opaque colour textures and byte-identical sharing. It does not force a profile on existing projects. Visible decals, alpha and material-linked vehicle atlases keep original resolution; cache reuse only speeds subsequent exports. Split PBOs changes layout, not compression. Save and export to a fresh folder. The illustrative size is not a final PBO estimate: multiple texture slots and original 4096 textures can be larger. Read **Extras/Texture_Encoding_Report.txt** for the requested settings, actual PAA formats, dimensions, compressed mipmaps and bytes. Compare original and optimized exports of the same saved project.
- Back up projects before upgrading. Old builds may not understand a saved slot-order preference. Existing decal composition, orientation, masks and texture encoding safeguards are unchanged.

## RC12 — Automatic PBO filenames and unique addon identities

Retexture, Zombies and Animals: the collection name now determines the default exported PBO filename (RC_SpecialItems_Gear → rc_specialitems_gear.pbo). Export settings → Collection names and PBO filenames: Rename PBO overrides the default; Reset filename restores it. Inventory and vehicle defaults remain inventory.pbo and vehicle.pbo. Master export now assigns a unique internal addon identity based on the master mod identifier and the original module identifier. Public classnames, slot IDs and texture bytes remain unchanged; linked inventory dependencies and generated resource paths are updated. Reopen the old project, save, export to a clean folder, sign the new PBOs and replace obsolete PBOs on server and client. Keep the master identifier stable; external addons that explicitly depend on an old internal addon name must be updated.

## RC13 — Fix missing colours and decals after export

RC13 restores native texture/material path separators in final master PBOs, including shared and split textures. The saved designs, classnames, internal addon identities and decal placement remain unchanged. Back up your project, open and save it, export into an empty folder, sign the new PBOs if required, and replace all previous mod files on server and client. Spawn a fresh item and check worn, inventory and in-world appearance. If textures are still missing, provide the final PBO and client RPT log.
