# DayZ Suite — Installation Linux

**1.0.0 RC8 · 29 décembre 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256)

Téléchargez l’AppImage dans un dossier accessible en écriture. Dans le gestionnaire de fichiers, ouvrez Propriétés → Permissions, autorisez l’exécution comme programme puis double-cliquez en mode bureau. Ni compilation ni Wine nécessaires. Le lanceur privilégie un compositeur Wayland actif, utilise XCB/XWayland en repli si DISPLAY existe et respecte le réglage explicite de QT_QPA_PLATFORM. En cas d’échec, lancez depuis un terminal pour obtenir les diagnostics ; essayez `QT_QPA_PLATFORM=xcb` ou `QT_QPA_PLATFORM=wayland`. Si FUSE ne fonctionne pas, essayez l’extraction. Base Ubuntu 24.04 ; Bazzite, SteamOS et autres distributions sont des cibles non certifiées. Sauvegardez vos projets, analysez uniquement les ressources locales DayZ/Workshop autorisées et testez les exports en jeu.

```bash
sha256sum -c DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manual](USER_MANUAL_FR.md)

Les deux paquets incluent les manuels RC8 complets dans Manuals ; un ZIP séparé est aussi disponible sur la page de version.


RC8 a réussi 61 tests natifs, 164 Python et 5 de l’assistant PBO par plateforme, les tests d’interface AppImage sous X11/Wayland et l’audit de l’environnement Windows portable. Les essais sur bureau/GPU réel et dans DayZ restent nécessaires.


Si l’application démarre, utilisez Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Vérifiez l’aperçu local expurgé avant partage. Sinon, conservez l’erreur du terminal/lanceur et le journal précédent disponible ; les échecs très précoces peuvent ne pas être enregistrés.
