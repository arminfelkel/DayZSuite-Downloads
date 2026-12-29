# DayZ Suite 1.0.0 RC11 — Windows & Linux

## Changes since RC9

- **Precision colour picker:** defaults to the actual 3D viewport when available. Zoom to 1600%, pan, inspect the live swatch and HEX value, and sample the rendered pixel without modifying texture data. Workspace and dialog views remain available.
- **Inventory slot ordering:** drag proposed slots or use Move slot up/down, including in Slot Designer. Save the preferred order, optionally apply it to the family, and export it while preserving original slot IDs, compatibility, icons and cargo. DayZ may impose its own display order.
- **Decal-safe storage preset:** Collection Wizard → Mod setup → Optimize texture storage (protect decals). Enables Auto DXT1/DXT5, lossless LZO, eligible opaque 2048 maximum and byte-identical texture sharing. Existing project settings are never silently changed. Decals, alpha and material-linked vehicle atlases retain their resolution; no promise of a specific size reduction. Compare two exports of the same saved project using Extras/Texture_Encoding_Report.txt.
- **RC10 inventory link repair:** a stale linked generated classname is repaired only when exactly one packed appearance matches collection, variant, installed source, source class and model family. Missing/ambiguous matches remain blocked. Verified family settings apply to future appearances.
- Existing decal compositor, position, rotation, sizing, UV masks, orientation checks, preview and export validation are retained.
- Updated quick guides, full manuals, Windows/Linux installation guides in English, German, Spanish, French, Russian and Traditional Chinese. Authentic existing screenshots remain identified.

## Verification and limitations

The release is gated on both native regression jobs and both packaged runtime checks. See the release manifest for test results and checksums. Physical Windows and Linux desktop/GPU and in-game DayZ validation remain required; back up projects before upgrading.
