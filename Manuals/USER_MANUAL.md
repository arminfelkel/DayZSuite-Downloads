# DayZ Suite — User manual

**1.0.0 RC13 · 30 December 2026**

RC13 is the latest privately validated candidate for Windows and Linux, pending an in-game visual check and public release. RC12 remains the last public package, but affected master exports may have missing textures. Keep existing projects; use RC13 to re-export affected mods when available. English UI labels are shown for orientation in every language. Some real screenshots are from earlier builds with the same controls; newer controls are explained in text.

## 1. Install and open

On Windows, extract the complete x64 portable archive into a writable folder and run `Run-DayZSuite.cmd`. Keep the EXE, DLLs, Qt plugins, Python runtime and helpers together. Do not run inside the ZIP. See [Windows installation](WINDOWS_USER_GUIDE.md). On Linux, download the native x86_64 AppImage, allow execution in file properties, and double-click from desktop mode. See [Linux installation](LINUX_USER_GUIDE.md).

Start at **Home**. Three studios share the left Asset Library, central workspace, right properties/tools and lower Resource Library. Use Settings for language/theme; use `…` → Customize toolbar or drag commands to reorganize the adaptive toolbar. Export Mod stays prominent. Open or save your project using the toolbar.

![Home — three studios](screenshots/home-studios.jpg)

## 2. Create the master collection

**Collection Wizard → Mod setup → New unified project**: choose mod identifier, display name, author, version, description, classname prefix, export destination and performance profile. Save the `.dzcollection` in a writable location. Use Save as for a backup. Open old collections and keep the original backup before conversion.

In **Collections**, the order is **Retexture → Zombies → Animals → Item configuration → Vehicles**. Use Add asset, Import saved collections, Edit in Studio and Configure in Item Studio. Expand the collection and variant to select an actual item. The right dock provides Equipment/Models, Set settings, Gameplay and Tools appropriate to the selected category. Right-click the parent variant for New variant, Rename variant or Duplicate variant; right-click the item for Move to new variant / Move to variant. Ctrl/Shift selects multiple rows; undo moves/removals in the current wizard. Renaming/moving preserves existing generated identities; duplication makes new variants. Inventory-only groups organize classes rather than duplicating meshes or appearance classes. Remove only selected items and inspect dependencies.

![Collection categories and tools](screenshots/collection-categories.jpg)

![Variant context menu — earlier capture](screenshots/variant-context.jpg)

## 3. Retexture: assets, materials and masks

Use **Rescan** to index installed DayZ and Workshop PBOs, then filter Source, Category and asset type/capability. Search model filename, class, parent or localized display name (e.g. Assault Backpack / `boulder_m53`); indexed does not mean exportable. Choose the original class/source variant and the exact editable colour texture slot. Ground, male and female models can use different atlases.

Use **Artwork / import** for patterns, textures or solid colours; **Pattern / adjustments** for smart retexture vs replacement, tiling/fit, size, rotation and replacement strength. **Colour / details / graphics / masks** protects zippers, straps, belt, knee pads and other details. Review UV and 3D preview, original colour, normal/ambient material references and output. Resource tabs organize Patterns, Textures, Masks, Decals, Materials and Icons; add images, folders, search and select. Do not overwrite functional textures or the installed game.

![Resource library](screenshots/resource-tabs.jpg)

![Pattern and replacement strength on G3 pants](screenshots/g3-material-adjustments.jpg)

## 4. Decals and 50 patches in one batch

Open **Decals / graphics → Edit decal layers…** on the correct UV slot. Add a transparent image from file or library. Select the layer, click UV or use Place on 3D model, drag handles or adjust UV coordinates, logo size, rotation, opacity and weathering. Flip artwork horizontally/vertically for readable text; Flip UV position X moves the position, not the artwork. In RC3, **Fit decal** (button below the layer list or context menu) centres the selected layer, keeps aspect and rotation, and fits the canvas. It is not Fit artwork, which affects base art. A square unrotated patch on a square canvas can fit at 100%; a non-circular logo needs margin and possibly a plain base colour. Transparent pixels reveal the base; Fit decal does not infer a circular UV island. Shared/mirrored UVs can repeat artwork. Verify both sides, the encoded output and the in-game item.

![Independent layer position, size and rotation — before Fit decal was added](screenshots/decal-layer-controls.jpg)

**Batch decal replacement (RC3):**

1. Prepare one patch model with one correctly positioned named decal. Add/save the intended set.
2. In **Collection Wizard → Retexture**, right-click the parent set (not the model) → **Duplicate variant…**, or Tools → Duplicate selected set.
3. For that named layer choose **Replace logo (multiple variants)**. Keep existing base is selected automatically; “Replace base from resource library (multiple variants)” is a different batch operation.
4. Choose artwork → Decals → All folders. Ctrl-click for individual choices, Shift for a range or Ctrl+A for the current gallery/filter. Select the desired images, confirm and choose an optional name prefix (e.g. `Patch_`). One image = one new variant; duplicate/colliding names are skipped and reported. The source set is preserved.
5. Save the project; retain the same UV placement, size, rotation, flips, other layers, masks, gameplay and verified linked inventory rules. Batch only one named layer of one template at a time. Review any different-shaped artwork before export.

![Multiple decals selected in the gallery](screenshots/batch-decal-selection.jpg)

## 5. Zombies, animals and equipment settings

Edit creatures in Retexture Studio using the Infected or Animals category, but manage each in its dedicated wizard tab. Legacy creature-only sets can be moved with Move to dedicated creature collection; type is verified, not guessed from the set name. Clothing/gear Gameplay supports inherited durability, insulation and cargo where verified. Creature Gameplay has source-derived damage, detection/attack or behaviour fields; saved-only preferences are not guaranteed to export. Review each source class and supported overrides. Default verified creature packages are `zombies.pbo` and `animals.pbo`.

![Gear gameplay — individual values and Apply to all (earlier capture)](screenshots/gameplay-gear-settings.jpg)

## 6. Item Configuration Studio

Select a verified host or use Configure in Item Studio on a saved appearance. Link the generated appearance rather than making a duplicate inventory-only class unless intended. In **Edit slots → New slot / icon**, pick a compatible item, group or installed native slot; choose suffix, count, label, icon and internal inventory setting. Edit cargo/item dimensions and use Slots to reorder, edit or remove. Fill missing icons suggests available references and preserves explicit icons. Apply settings to Selected item, linked retextures or entire verified family; the last may patch original colour classes in the generated mod. A linked Item Studio rule owns inventory dimensions; retargeting a set must preserve links. Custom 3D placement is preview-only unless verified native proxies exist. Apply/Done or Back finishes a nested editor.

![Slot designer, cargo, family options and missing icons (earlier capture)](screenshots/inventory-slots.jpg)

## 7. Vehicle Paint Studio

Open the complete vehicle; verify chassis, doors, hood, cargo panels, source colour and compatible classes. Use Source → Resolve source classes and Panel diagnostics, Surfaces to select a verified paintable surface, Paint for colour/artwork and Decals / masks for independent layers. A chassis above a wheel can carry decals when its UV and hidden selection are writable; do not restrict placement to doors. Protect glass, trim and lights. Review / export preview compares original, painted draft and final verified result; shared UV coverage explains overlaps. Resolve shared atlas conflicts deliberately; repeated graphics can be unavoidable. A successful PBO may still omit unverified edits. Add the design to the vehicle collection and save.

![Vehicle source and verified panel preview (earlier capture)](screenshots/vehicle-source-preview.jpg)

## 8. Export safely

In **Mod setup**, Compatibility — DXT5 and original resolution are safe defaults. Auto — DXT1 opaque / DXT5 alpha uses DXT1 only for fully opaque final pixels. Optional LZO compresses mipmaps losslessly only when smaller; Maximum 2048 protects decals and alpha; share byte-identical generated textures only when verified; split oversized PBOs at 1.5 GiB only if safe. Reuse unchanged encoded textures uses a bounded local cache while all class/UV/decal checks still run. Pick a conservative performance profile on low-memory systems. Estimates are not exact.

In **Export settings**, choose classnames/types/dependencies, descriptions, individual details, collages, project backup, unpacked PBO sources, pre-PAA PNGs, economy, signing and delivery options. In-game item names: keep original localized display name or append variant colour; unresolved localization inherits the original. Short generated classnames are optional; changing existing classnames can break server persistence. Use stable prefix and names. PBO filename aliases do not rename internal classes/slots. Default vehicle PBO is `vehicle.pbo`; inventory is `inventory.pbo`, its extras folder `ItemConfiguration`.

Save every active edit and project. In **Review & export**, review warnings and dependency/selection conflicts; Export Mod runs verified modules without routine per-module confirmations. Verified subsets permit reported omissions, not a complete export; turn them off for strict completeness. Inspect PBOs under `Addons`, `Extras/Validation_Summary.json`, `Release_Manifest.json`, `Export_Report*.txt` and any failure report. Runtime-only Workshop ZIP does not publish to Steam. Test actual DayZ with dependencies, ground/worn appearances, damage, readable text, chassis/door logos, cargo/slots/icons, creatures and restart persistence before deployment.

![Collection export controls — earlier capture](screenshots/collection-export-991.jpg)

## 9. RC4 improvements

- **Save project** persists validated edits while leaving the editor open. **Done editing** (toolbar or main menu of all three studios) saves/stages validated edits, releases the item and returns to Collection Wizard. Switching studios, opening the wizard or exporting commits valid collection edits before release. Unfinished inventory forms, unplaced decals, unresolved sources or failed writes remain blocked. Use the form's Apply/Done or Back, complete/cancel placement, or resolve the source. Add standalone vehicle drafts to the collection before master export, or save them separately.
- **G3 combat pants:** reopen the exact male Altitude G3 variant, expand Model / texture slot and choose the CombatPants colour slot, not Belt. In Pattern / adjustments inspect Replacement strength and the mask. RC4 aligns the editor with the verified export source/UV alias and chooses the pants material first. If a previously saved slot shows 0%, set 100% if intended, save and press Done editing. Do not change the belt or discard masks. Reopen and inspect the report, ground/female/male and in-game results; existing explicit 0% overrides are not silently overwritten.
- Improved multiselect feedback; RC3 decal orientation and the PAA/export engine are retained. Windows and Linux native suites passed 57/57 each. Physical GUI/GPU and DayZ validation remain required.

### RC5 and RC6 — workflow improvements

- **Appearance duplication:** in Collection Wizard → Collections, right-click a variant → Duplicate variant… (or use Duplicate selected set in Tools). Retexture, Zombies, Animals and Vehicles support pattern/base and named decal replacement. Choose multiple base images OR a batch for one decal layer, not both. Each selected artwork creates a separate variant. Existing decal size, rotation, UV position, flips, opacity and blend, masks, gameplay and verified linked configuration are retained. In Item configuration, use Duplicate inventory configuration… for a host; change artwork from its appearance collection instead.

- **Asset preview:** pause over an asset in the Asset Library for about half a second. A supported model shows an independent neutral 3D shape (not the original colours); a supported image shows its original artwork. Unsupported, very large or unresolved assets may show metadata only. Settings → Asset hover previews → Off / Small / Medium / Large. The thumbnail never changes the editor selection, and previews are cached within the session.

- **Organize folders:** in the Resource library, drag a folder onto another folder in the same category, or onto All folders to return it to the root. Nested folders and files move together, and favourite/recent paths follow. Name conflicts, drops into the folder itself or its descendants, and unsafe paths are rejected. Siblings remain alphabetically sorted. To relocate selected images across categories, use Move to category…; folder drag is not a cross-category operation.

- **Docking:** in a floating Resource library choose View → Dock resource library. Alternatively use Menu → Workspace → Dock resource library, or Resource library height → Standard. Double-clicking its title bar also toggles docking where the window system supports it. Dialogs can be moved using title bars or workflow headers.

- **Linux colour and fullscreen:** on Wayland, use Pick colour from workspace… inside the colour dialog to sample a visible application image or viewport, rather than relying on unrestricted desktop screen capture. Use the viewport fullscreen action and its restore control. Both were tested in the actual AppImage on X11 and Wayland. Windows portable validation and the Linux packaged tests passed: 64 native tests and 173 Python regression tests each (RC11). Physical GUI/GPU and in-game validation remain required.



### RC7 — faster workspace and verifiable exports

- **Hover preview:** Settings → Asset hover previews → Small (160 px), Medium (256 px), Large (320 px) or Off. The thumbnail is fitted to visible model geometry with details on the right. A neutral model preview is not a colour preview; unsupported assets may show metadata only.

- **Adaptive resources:** Settings → Performance profile → Automatic (hardware-aware). New installations use Automatic; existing explicit profiles are preserved. On capable computers it can use up to 16 preview workers and a 2 GiB UI cache budget; available memory is checked periodically outside collection jobs. Lightweight, Balanced and High quality remain selectable. These limits are not forced allocations; GPU upload caps are separate. This does not change saved export settings.

- **Toolbar:** drag a command within the top row or from the … / More tools popup to its preferred position. Drop it on More tools to lower its priority. Following commands move into overflow when space runs out; Export Mod stays pinned and the order persists. Customize toolbar… is an alternative.

- **Verify texture encoding:** Collection Wizard → Mod setup → Texture encoding: Auto uses DXT1 for fully opaque output and DXT5 for alpha. Compatibility uses DXT5. Optional LZO only compresses mipmaps when smaller without changing decoded pixels. Texture resolution → 2048 limits eligible opaque colour textures; decal, alpha and material-linked vehicle atlases remain protected. The original resolution setting does not downsize. Save before exporting. Open Extras/Texture_Encoding_Report.txt to see actual final PBO and PAA header formats, dimensions, stored sizes and compressed mipmaps; the wizard estimate is not a guaranteed total. Check the export report for the reasons protected textures retain original size. Preserve decals and test representative items in DayZ.

RC11 passed 64 native, 173 Python and 5 PBO-helper tests per platform; the packaged Linux AppImage passed X11 and Wayland UI smoke tests, and the Windows portable runtime audit passed. Physical desktop/GPU and DayZ tests remain required.

Both packages include the full updated RC11 manuals in the Manuals folder; a separate manuals ZIP is also available from the release.


## 10. Reference and troubleshooting

### Texture and material diagnosis

Use the Source thumbnail versus Output and inspect both UV and 3D views. Normal/Ambient references, studio lighting and helper-triangle cleanup are preview aids; they do not change the installed mesh. Check the configured source class, hidden selection, decoded atlas size, slot-specific preset and mask. If a T-shirt looks correct when worn but not in inventory or on the ground, compare the ground, male and female colour slots and the exported hiddenSelectionsTextures arrays. Do not blindly copy one atlas to another UV layout. If a named-selection mapping is ambiguous (e.g. a Dingo door Desert variant), resolve source classes with the actual installed mod; do not force a guessed mapping or replace glass. If only the belt changed, inspect the CombatPants slot, not just the active slider.

![Pattern controls — earlier capture](screenshots/texture-adjustments.jpg)

![Detail and mask controls — earlier capture](screenshots/texture-details.jpg)

### Decal diagnosis

If text reads backwards in 3D, distinguish the artwork flip from the UV position flip. Confirm the saved layer orientation and compare the pre-PAA image with the encoded output and correct in-game surface. A single shared UV island can display a mirrored or repeated copy on another face; independent placement requires distinct writable UV coverage. If the export reports unverified layers or overlap, review the shared atlas in Vehicle Studio; accept a common layout only when its repeated appearance is intentional. Do not hide export failures by deleting reports. If a decal fits a canvas but not the patch face, reduce size or adjust centre; transparent non-circular artwork preserves the base behind it.

### Inventory and large projects

A host receives a compatible child. A native slot is an installed CfgSlots identity; a dedicated slot adds a unique name. Each internal dedicated slot takes one item. Avoid duplicate suffixes. First-aid kits can group pills, pens, IV bags and bandages; protector cases can group repair items. Use verified compatibility groups and native or supplied icon references. Reapply the intended family settings if members differ; changing the full family can affect installed original colour classes via the generated mod. Removing a linked appearance requires resolving its inventory rule first. Keep old module backups when importing .dzcollection, .dzitems or .dzvehiclecollection. For thousands of entries, use search/category filters, conservative memory settings and bounded cache, and export to a writable drive with free space. Avoid reopening the same operation while indexing/exporting; rescan after a Workshop update. Performance depends on hardware, decoded texture sizes and source data.

### Release checklist

Review the generated collage and individual photos against the actual encoded output. Check output paths/classes, dependencies, number of generated types, masks, UV orientation, missing/default icon notices and unsigned status. Compare files with the report; a successful verified subset is not a complete mod. Use your local trusted signing tools if required and never share signing keys. DayZ test: load required addons, inspect RPT logs, spawn on ground/in inventory/on character, check damage, attachments, animals and infected, vehicle panels, restart persistence, and economy entries. Keep the last tested mod backup.

![Collection review — earlier capture](screenshots/collection-preview-993.jpg)

### Linux / Bazzite

The native AppImage is the recommended Linux download. See [Linux installation](LINUX_USER_GUIDE.md) for desktop launch, checksum verification and troubleshooting. Building from source is not needed.


## RC8 — Collection Wizard preview and troubleshooting

In Collection Wizard → Collections, expand the **Preview** section in Collection Wizard Tools (right side) and select one saved item. It works in Retexture, Zombies, Animals, Item configuration and Vehicles. Choose Front (default), Back, Left, Right or Perspective; drag to orbit, scroll to zoom or use Enlarge… for a larger view. Saved appearances include verified textures, masks and decals when the required local source assets are available. Item configuration shows the saved linked appearance or original host, not its attachment layout. Vehicles show a draft paint preview; verify source selection and shared UVs during export. Missing or ambiguous sources produce a message instead of a guessed appearance. The preview is read-only, does not change the editor or exported textures, and does no rendering when collapsed. Hover thumbnails now default to the front view, still showing neutral model geometry rather than original colours.

Open **Menu → Help → Diagnostics & Troubleshooting**. View application log, Open log folder, System information and Previous session information help diagnose startup, project, scan and export issues. Logging level offers Normal, Verbose and Warnings and errors; use Verbose for reproduction, then return to Normal. Logs are stored locally in the app data Diagnostics folder (up to ten recent closed sessions, 2 MiB each; running sessions are retained). An interrupted session is not necessarily a crash. Export troubleshooting ZIP creates a local archive of logs and system information, with optional selected text/JSON reports. Review the redacted preview before saving or sharing; redaction is best effort. Report an issue on GitHub opens the issue page, but nothing is automatically uploaded. No game assets, project files, memory dumps or telemetry are collected. For export failures also inspect the existing export report and Texture_Encoding_Report.txt.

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
