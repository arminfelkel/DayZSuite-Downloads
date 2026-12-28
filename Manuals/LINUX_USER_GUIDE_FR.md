# DayZ Suite — Installation Linux

**1.0.0 RC4 · 28 décembre 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256)

Téléchargez l’AppImage dans un dossier accessible en écriture. Dans le gestionnaire de fichiers, ouvrez Propriétés → Permissions, autorisez l’exécution comme programme puis double-cliquez en mode bureau. Ni compilation ni Wine nécessaires. Le lanceur choisit XCB/XWayland si DISPLAY existe, sinon Wayland. En cas d’échec, lancez depuis un terminal pour obtenir les diagnostics ; essayez `QT_QPA_PLATFORM=xcb` ou `QT_QPA_PLATFORM=wayland`. Si FUSE ne fonctionne pas, essayez l’extraction. Base Ubuntu 24.04 ; Bazzite, SteamOS et autres distributions sont des cibles non certifiées. Sauvegardez vos projets, analysez uniquement les ressources locales DayZ/Workshop autorisées et testez les exports en jeu.

```bash
sha256sum -c DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manual](USER_MANUAL_FR.md)

