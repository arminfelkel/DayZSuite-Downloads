# DayZ Suite — Installation Windows

**1.0.0 RC8 · 29 décembre 2026**

RC8 est la version portable Windows x64 actuelle.

- [RC8 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc8)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Windows-x64.zip.sha256)

1. Téléchargez le ZIP complet et la somme de contrôle depuis la page de version. Comparez SHA-256 dans PowerShell avec DayZSuite-1.0.0-rc8-Windows-x64.zip.sha256. En cas de différence, retéléchargez.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc8-Windows-x64.zip
   ```

2. Extrayez tous les fichiers dans un dossier accessible en écriture, par exemple Documents\DayZSuite-RC8. Lancez Run-DayZSuite.cmd dans ce dossier, pas dans le ZIP. Conservez EXE, DLL, plugins Qt, Python et utilitaires ensemble. Ni installateur ni droits administrateur ne sont normalement nécessaires. N’écrasez pas vos projets.
3. En cas d’échec, vérifiez extraction, espace libre, quarantaine de sécurité et diagnostic de lancement. Ne désactivez pas les protections ; confirmez la provenance officielle. Analysez les contenus DayZ et Workshop installés. Sauvegardez vos projets, testez le mod et gardez les rapports. La validation GUI/GPU sur Windows physique et dans DayZ reste nécessaire.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manuel](USER_MANUAL_FR.md)

Les deux paquets incluent les manuels RC8 complets dans Manuals ; un ZIP séparé est aussi disponible sur la page de version.


RC8 a réussi 61 tests natifs, 164 Python et 5 de l’assistant PBO par plateforme, les tests d’interface AppImage sous X11/Wayland et l’audit de l’environnement Windows portable. Les essais sur bureau/GPU réel et dans DayZ restent nécessaires.


Si l’application démarre, utilisez Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Vérifiez l’aperçu local expurgé avant partage. Sinon, conservez l’erreur du terminal/lanceur et le journal précédent disponible ; les échecs très précoces peuvent ne pas être enregistrés.
