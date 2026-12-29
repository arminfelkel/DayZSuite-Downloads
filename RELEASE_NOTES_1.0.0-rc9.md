# DayZ Suite 1.0.0 RC9 — Windows & Linux

Release candidate, 29 December 2026.

- Fixed the Linux AppImage saved-item preview runtime: the missing Qt offscreen platform plugin is now bundled and verified against the actual extracted package. The Windows portable runtime is checked with the same synthetic preview-worker fixture.
- Collection Wizard Preview (all five categories): loading indicator, Retry, more specific errors, remembered camera angle and compact/standard/large preview sizes. Obsolete preview processes are cancelled; collapsed previews do not launch workers.
- Local recovery copies of committed unified-module revisions and wizard metadata every 90 seconds when eligible changes exist. Recovery is separate from the original project; unsaved editor drafts are not automatically committed. Recover via **Menu → Recover autosaved project…** and save to a new file.
- Revision-checked Collection Wizard undo/redo, including moves, removals, imports, rename and relink; actions are disabled if snapshots are no longer safe to restore.
- Asset favourites, recently used assets, context-menu favourite/copy-name actions, remembered workspace layout and common dialog geometry, shortcut overview, actual cache usage and safe temporary preview cache clearing.
- Export result shows actual PBO count and total size. Existing mask/retexture rendering, decal placement, rotation, scaling, mirroring, texture encoding and PBO export engines remain unchanged.
- Updated six-language manuals: English, German, Spanish, French, Russian and Traditional Chinese. Existing authentic screenshots are retained; new RC9 controls are explained in text.
- Release gate: 62 native tests, 164 Python tests and 5 helper tests per platform; exact portable runtime and AppImage smoke tests including saved appearance and decal orientation, and Linux X11/Wayland UI checks.
- Physical Windows GPU, Linux/Bazzite and DayZ tests remain required. Back up projects before testing. This is a release candidate, not a certified stable release.
