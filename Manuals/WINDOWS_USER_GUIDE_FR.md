# DayZ Suite — Installation Windows

**1.0.0 RC7 · 28 décembre 2026**

RC7 est la version portable Windows x64 actuelle.

- [RC7 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc7)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256)

1. Téléchargez le ZIP complet et la somme de contrôle depuis la page de version. Comparez SHA-256 dans PowerShell avec DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256. En cas de différence, retéléchargez.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc7-Windows-x64.zip
   ```

2. Extrayez tous les fichiers dans un dossier accessible en écriture, par exemple Documents\DayZSuite-RC7. Lancez Run-DayZSuite.cmd dans ce dossier, pas dans le ZIP. Conservez EXE, DLL, plugins Qt, Python et utilitaires ensemble. Ni installateur ni droits administrateur ne sont normalement nécessaires. N’écrasez pas vos projets.
3. En cas d’échec, vérifiez extraction, espace libre, quarantaine de sécurité et diagnostic de lancement. Ne désactivez pas les protections ; confirmez la provenance officielle. Analysez les contenus DayZ et Workshop installés. Sauvegardez vos projets, testez le mod et gardez les rapports. La validation GUI/GPU sur Windows physique et dans DayZ reste nécessaire.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manuel](USER_MANUAL_FR.md)

Les binaires vérifiés incluent des manuels plus anciens ; consultez les guides RC7 en ligne ou téléchargez séparément le ZIP de documentation actualisé sur la page RC7.


RC7 a réussi 59 tests natifs, 164 Python et 5 de l’assistant PBO par plateforme, les tests d’interface AppImage sous X11/Wayland et l’audit de l’environnement Windows portable. Les essais sur bureau/GPU réel et dans DayZ restent nécessaires.
