# DayZ Suite 1.0.0 RC13 — candidate validation manifest

**Status:** Privately built and automatically validated on 30 December 2026; not yet published to this repository. RC12 remains the last public release. Final in-game confirmation is pending.

| Platform | Candidate file | Size (bytes) | SHA-256 |
|---|---|---:|---|
| Windows x64 | `DayZSuite-1.0.0-rc13-Windows-x64.zip` | 80,786,915 | `ab5373d0aa3eb4c26a2e5ff324fe6b98b5262b80ca7243eecd41895d3d721410` |
| Linux x86_64 | `DayZSuite-1.0.0-rc13-Linux-x86_64.AppImage` | 71,137,784 | `c010d28a7aad6a03fbbfc1e469633e5eabf015f79ff911754c35e5807e02f021` |

Each platform passed 64 native tests, 179 Python regression tests, and 5 embedded PBO-helper tests. Packaged Linux X11/Wayland smoke checks, Windows portable runtime audit, and packaged saved-appearance preview checks passed. Representative real export verification resolved all 73 generated texture references against packed PAA files and confirmed identical texture payload hashes. This verifies the archive/path repair, not the outcome of a physical DayZ client or server test.

The candidate retains collection-scoped addon identities and public classnames while repairing native runtime texture/material path mapping. Re-export affected mods rather than renaming their PBOs manually. Preserve a copy of your existing project and last working deployment. See [repair notes](RELEASE_NOTES_1.0.0-rc13.md) and [online guides](Manuals/README.md).

Public download links will be added only after publication.
