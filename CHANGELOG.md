# DayZ Suite — Changelog

## 1.0.0 RC13 — validated private candidate (Windows x64 and Linux x86_64)

- Repair engine-native texture and material references through addon namespacing, identical-texture sharing and PBO splitting; preserve classnames, decal transforms, encoding policies and PAA bytes.
- All 73 references in representative real exported PBOs resolve to the corresponding packed PAA with identical payload hashes.
- Both platforms passed 64 native, 179 Python and 5 PBO-helper tests each; packaged runtime checks passed. Physical desktop and in-game verification remain outstanding.
- [Repair instructions](RELEASE_NOTES_1.0.0-rc13.md) · [Candidate manifest](RELEASE_MANIFEST_1.0.0-rc13.md) · [Updated manuals in six languages](Manuals/README.md). RC12 remains the last public package.

## 1.0.0 RC12 — Windows x64 and Linux x86_64

- Default collection-derived PBO filenames for Retexture, Zombies and Animals, with explicit override and reset; inventory and vehicle defaults retained.
- Unique internal master/module addon identities, updated CfgPatches and dependent resource paths; existing public classnames, inventory slot IDs and texture bytes preserved.
- Reopen, save and re-export existing projects; replace obsolete PBOs and update external references to old addon identities.
- Both platforms passed 64 native, 178 Python and 5 helper tests each; package checks passed. Physical desktop and DayZ validation remain required.
- All 24 guides and manuals updated in six languages. [RC12 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc12) · [Manifest](RELEASE_MANIFEST_1.0.0-rc12.md).

## 1.0.0 RC11 — Windows x64 and Linux x86_64

- Viewport-first zoomable colour picker (up to 1600%), panning and exact rendered pixel sampling, including on Wayland.
- Persist proposed attachment slot order with drag-and-drop and up/down controls; apply to families and export order without changing slot identities, compatibility, icons or cargo.
- Explicit Optimize texture storage (protect decals) preset, lossless LZO, safe 2048 cap and byte-identical texture sharing; no silent changes to existing project settings.
- RC10 verified linked inventory classname repair and family-scope inheritance; ambiguous or missing matches still block export.
- Decal composition, orientation, UV masks and export safeguards retained. 64 native, 173 Python and 5 PBO-helper tests per platform; see the [release manifest](RELEASE_MANIFEST_1.0.0-rc11.md) for packaged verification and outstanding physical/in-game tests.
- All 24 guides and manuals plus index updated in six languages. [RC11 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc11).

## 1.0.0 RC9 — Windows x64 and Linux x86_64

- Fixed saved-appearance preview worker in both packaged runtimes; loading, retry and remembered preview size.
- Committed project recovery copies, revision-checked undo/redo, favourites, recently used assets, remembered window layout and resource diagnostics.
- Actual PBO size shown in export summary; existing decaling and export safeguards retained. [RC9 release notes](RELEASE_NOTES_1.0.0-rc9.md).

## 1.0.0 RC8 — Windows x64 and Linux x86_64

- Foldable read-only Collection Wizard Preview across all five categories; saved appearance, front default, back/side/perspective, orbit/zoom and enlarged viewing. Missing or ambiguous local sources are reported; vehicle previews are drafts.
- Front-facing asset hover thumbnails, independent of the editor and export cameras.
- Local diagnostics: session logs, previous session status, system information, adjustable logging levels, user-reviewed troubleshooting ZIP and issue reporting. No telemetry or automatic upload.
- Existing decal transforms, masks, PAA encoding and export pipeline remain unchanged; regression tests cover these paths.
- Both platforms passed 61 native, 164 Python and 5 helper tests. Extracted Windows diagnostics and actual AppImage X11/Wayland UI and diagnostics checks passed. Physical GPU and DayZ verification remain required.
- All 24 manuals/guides in six languages shipped within both packages and available separately. [RC8 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc8) · [Manuals](Manuals/README.md).

## 1.0.0 RC7 — Windows x64 and Linux x86_64

- Enlarged asset hover thumbnails (160/256/320 px), fitted to visible geometry, with details on the right and bounded metadata.
- Automatic hardware-aware resource profile, up to 16 preview workers and 2 GiB UI cache on capable systems; existing explicit selections retained.
- Drag commands directly from the More tools menu to the toolbar, with automatic overflow and persistent order.
- Preserve safe texture-encoding and resolution policies; apply the same cap to diagnostic PAA, and report actual packed PAA dimensions, format, storage and compressed mipmaps in Extras/Texture_Encoding_Report.txt.
- Both platforms passed 59 native, 164 Python and 5 PBO-helper tests; Windows portable runtime audit and actual Linux X11/Wayland UI smoke tests also passed. Physical desktop/GPU and DayZ validation remain required.
- [RC7 downloads](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc7) · [Guides in six languages](Manuals/README.md).

## 1.0.0 RC6 — Windows x64 and Linux x86_64

- Delayed, session-cached asset hover thumbnails: neutral 3D shape or original image, with size/disable settings and metadata-only fallback.
- Drag folders within each resource category; preserve nested files, favourites and recent paths. Reject collisions and unsafe moves. Direct Dock resource library action.
- Includes RC5 updates: independent appearance duplication for Retexture, Zombies, Animals and Vehicles, preserving decal transforms and settings; item inventory duplication; native movable dialogs, application-only colour sampling and improved fullscreen transitions on Linux; Wayland-first launcher.
- Verified optimized build pipeline: all 58 native and 162 Python tests on each platform, portable Windows runtime audit and real AppImage X11/Wayland UI smoke tests. Physical GPU and DayZ validation still required. The existing PAA/export and decal composition engines were retained.
- [RC6 downloads](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc6) · [Updated guides in six languages](Manuals/README.md).

## 1.0.0 RC4 — Windows x64 and Linux x86_64

- Shared Done editing workflow in all three studios; validated active edits are committed and released before master export.
- Verified source-colour/UV selection parity for the G3 combat-pants slot; explicit saved overrides are retained.
- Linux AppImage includes automatic XCB/XWayland or Wayland platform selection, uses host Fontconfig and preserves explicit platform overrides. Packaging-only correction; no changes to decal rendering or PAA/export.
- Windows and Linux native tests: 57/57 each; packaged runtime checks and Linux GUI startup smoke tests passed. Physical GUI/GPU and DayZ testing remain required. [RC4 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc4).

## 1.0.0 RC3 — Windows x64 portable

- Batch duplicate one template set using selected replacement decals; preserve positioning, masks, orientation and linked settings.
- Ctrl/Shift/Ctrl+A selection, optional variant-name prefix and collision reporting.
- 56 native Windows tests and portable runtime audit passed. See the [RC3 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc3) and [updated manuals](Manuals/README.md).

## 1.0.0 RC2 — source hotfix

- Resolve reported crash on closing the saved Master Project wizard.
- Fit decal centres and scales the selected layer within its UV canvas, retaining aspect and orientation.

## 1.0.0 RC1 — source candidate

- Optional DXT1 opaque/DXT5 alpha, lossless LZO, protected resolution limit, verified texture sharing and PBO splitting; compatibility defaults remain.
- Bounded incremental PAA cache, single-pass validation and delivery, disk checks and improved large collections.
- Three studios, five collection categories, linked inventory, readable decal orientation validation and configurable display names.


## 0.9.9.9.85 Alpha — rebrand / development documentation

- DayZ Suite now covers Retexture, Item Configuration and Vehicle Paint in one shared workspace.
- Updated repository name, logo and guides in English, German, Spanish, French, Russian and Traditional Chinese.
- Current documentation covers the unified collection wizard, export settings, family configuration, guided warning repair and PBO filename aliases.
- Windows .85 portable is a CI candidate; see Releases for published Windows downloads.

## 0.9.9.9.40 Alpha — Windows portable

- Verified named surface recovery for duplicate and missing texture slots.
- Selective export, shared review/export/collage mapping and more reliable preservation of original unedited surfaces.
- Faster large-collection collage generation from .39.
- No project migration or PAA encoding changes in .40.
- Unsigned alpha; back up your projects and validate in DayZ.

## 0.9.9.9.37 Alpha — Windows portable

- Includes the experimental vehicle collection workflow from .36, with independent variants, verified health settings, 3D review and export options.
- PAA compression uses MIT-licensed LZOkay in the LZO1X format.
- TIFF import is omitted in the Windows package; use PNG instead.
- Existing masks and project settings are not migrated or intentionally changed.
- Unsigned alpha: physical Windows/GPU and DayZ testing remain required.

## 0.9.9.9.35 Alpha — documented candidate

- Read-only 3D vehicle and export review: verified result, draft, original, mask overlay and UV previews.
- Source-class resolution and clear reasons for blocked texture overrides.
- Vehicle project Save and Save As separated with visible unsaved state.
- Improved vehicle 3D masking with neutral lighting, texture details, triangle edges and isolation.
- Existing equipment collections, masks and export engine remain unchanged by this update.

The candidate was built and tested in CI, but physical Windows/GPU and in-game verification remain required. Public binary distribution is pending review of dependency licenses.

