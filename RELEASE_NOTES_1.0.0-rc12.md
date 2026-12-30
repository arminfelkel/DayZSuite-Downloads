# DayZ Suite 1.0.0 RC12 — Windows & Linux

**30 December 2026 · Release candidate · Freeware**

## Changes

- Retexture, Zombies and Animals default to PBO filenames derived from the collection name. Export settings support an explicit filename override and resetting the default.
- Master exports generate distinct internal addon identities from the master mod identifier and original module identifier. CfgPatches, PBO prefixes, dependent addon references and generated resource paths are updated together.
- Public item classnames, inventory slot IDs and generated texture bytes remain unchanged; linked inventory settings, decal orientation, placement, masks and texture storage safeguards are retained.
- Updated guides and manuals in English, German, Spanish, French, Russian and Traditional Chinese.

## Updating existing projects

Back up the project, open and save it in RC12, then re-export all affected modules to a clean destination. Sign the replacement PBOs if required and fully replace obsolete PBOs on the server and client. Keep the master mod identifier stable. Update external addons that explicitly reference old internal addon IDs. Renaming a PBO on disk alone cannot repair the internal collision.

## Verification

Both platforms passed 64 native, 178 Python regression and 5 helper tests each (494 total), including linked inventory, saved previews, decals and export. Portable Windows runtime checks and actual Linux AppImage X11/Wayland UI smoke tests passed. Physical desktop/GPU and actual DayZ server/client validation remain required. This is an independent, unofficial freeware release candidate.

See the [release manifest](https://github.com/arminfelkel/DayZSuite-Downloads/blob/main/RELEASE_MANIFEST_1.0.0-rc12.md) for checksums and [manuals](https://github.com/arminfelkel/DayZSuite-Downloads/tree/main/Manuals) for usage.

