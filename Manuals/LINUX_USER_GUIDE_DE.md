# DayZ Suite — Linux-Installation

**1.0.0 RC4 · 28. Dezember 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256)

AppImage in einen beschreibbaren Ordner herunterladen. Im Dateimanager unter Eigenschaften → Berechtigungen die Ausführung als Programm zulassen und im Desktopmodus doppelklicken. Kompilierung und Wine sind nicht erforderlich. Der Starter wählt XCB/XWayland bei verfügbarem DISPLAY, sonst Wayland. Bei Startproblemen im Terminal ausführen; `QT_QPA_PLATFORM=xcb` oder `QT_QPA_PLATFORM=wayland` kann explizit gesetzt werden. Falls FUSE fehlt, die AppImage-Extraktionsalternative verwenden. Basis ist Ubuntu 24.04; Bazzite, SteamOS und andere Distributionen sind Zielplattformen, nicht zertifiziert. Projekte sichern, nur autorisierte lokale DayZ-/Workshop-Ressourcen scannen und Exporte im Spiel testen.

```bash
sha256sum -c DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_DE.md) · [Manual](USER_MANUAL_DE.md)

