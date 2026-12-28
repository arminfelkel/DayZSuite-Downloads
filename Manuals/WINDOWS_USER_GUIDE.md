# DayZ Suite — Windows installation

**1.0.0 RC7 · 28 December 2026**

RC7 is the current portable Windows x64 release.

- [RC7 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc7)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256)

1. Download the complete ZIP and checksum from the release page. In PowerShell, compare its SHA-256 to the line in DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256. If it differs, download again.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc7-Windows-x64.zip
   ```

2. Extract all files to a writable folder, e.g. Documents\DayZSuite-RC7. Start Run-DayZSuite.cmd in that folder, not inside the ZIP. Keep the executable, DLLs, Qt plugins, Python and helpers together. No installer or administrator account is normally needed. Do not overwrite your existing projects.
3. If it does not start, check extraction, free space, security software quarantine and the launch diagnostics. Do not disable security protections; confirm the file is from the official download repository. Scan the locally installed DayZ and Workshop content. Back up projects, test your mod and keep the reports. Physical Windows GUI/GPU and DayZ validation remain required.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE.md) · [Manual](USER_MANUAL.md)

The tested binaries have earlier embedded manuals; consult the current RC7 online guides or download the separate updated documentation ZIP from the RC7 release.


RC7 passed 59 native, 164 Python and 5 PBO-helper tests per platform; the packaged Linux AppImage passed X11 and Wayland UI smoke tests, and the Windows portable runtime audit passed. Physical desktop/GPU and DayZ tests remain required.
