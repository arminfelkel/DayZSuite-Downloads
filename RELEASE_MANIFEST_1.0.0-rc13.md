# DayZ Suite 1.0.0 RC13 — Release manifest

**Published 30 December 2026 · Release candidate · Windows x64 and Linux x86_64**

| File | Bytes | SHA-256 |
|---|---:|---|
| `DayZSuite-1.0.0-rc13-Windows-x64.zip` | 80786915 | `ab5373d0aa3eb4c26a2e5ff324fe6b98b5262b80ca7243eecd41895d3d721410` |
| `DayZSuite-1.0.0-rc13-Linux-x86_64.AppImage` | 71137784 | `c010d28a7aad6a03fbbfc1e469633e5eabf015f79ff911754c35e5807e02f021` |

Both native build jobs passed 64 native, 179 Python and 5 helper tests each; portable Windows runtime, extracted Windows diagnostics and saved preview worker, extracted Linux preview worker, and actual Linux AppImage X11/Wayland UI and diagnostics smoke tests passed. Saved preview, decal orientation, inventory links and slot order, colour-picker geometry, texture encoding, collection-derived PBO names, unique addon identities and linked dependency migration, binary and text vehicle material paths and export regressions passed. Physical desktop/GPU and in-game DayZ tests remain required.

[Manuals](Manuals/README.md) · [Third-party sources](THIRD_PARTY_SOURCES.md)

All 73 actual generated texture paths resolved against the final packed PBOs, and all 73 PAA payload hashes were unchanged. RC12 is superseded. [Public RC13 download](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc13).
