# DayZ Suite 1.0.0 RC13 — runtime appearance hotfix

RC12 could register generated item classes while their textures/materials did not load in DayZ. RC13 restores engine-native backslash resource paths when assigning unique master addon identities, sharing identical encoded textures and splitting PBOs. Internal addon identities, public classnames, item slots, dependencies, existing decal transforms, PAA bytes and export encoding policies are preserved. The change is applied only to generated resource references; external resources and inventory imageset conventions remain unchanged.

**Status:** privately validated Windows and Linux candidate; public packages pending in-game visual confirmation. All 73 actual PBO resource paths resolve, and all 73 encoded texture payloads match the earlier exported texture bytes.

## Re-export affected mods

1. Back up the saved collection and previous published mod.
2. Open the existing project in RC13 and save it. Keep the master mod identifier and classnames stable.
3. Export to an empty output location. Do not rename individual PBOs manually or reapply patterns/decals.
4. Sign the new PBOs using your existing signing key if your server requires signatures. Replace the complete older mod on the server and client, including corresponding signatures. Avoid loading both old and new copies simultaneously.
5. Spawn a fresh affected item in DayZ. Check its inventory and worn/in-world appearance and decal orientation. If a texture or material is missing, collect the client RPT and final PBO.

Automated regression coverage checks exact runtime path spelling against archive members and identical PAA bytes through addon namespacing, deduplication and splitting. Physical GPU and in-game testing remain required.
