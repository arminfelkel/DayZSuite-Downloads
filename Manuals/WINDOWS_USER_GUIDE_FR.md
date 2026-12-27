# DayZ Suite — Installation Windows

**1.0.0 RC3 · RC4 preview · 27 December 2026**

RC3 est la version portable Windows x64 disponible. RC4 n’est pas encore publiée ; les anciennes alphas ne disposent pas de toutes les commandes.

- [RC3 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc3)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc3/DayZSuite-1.0.0-rc3-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc3/RC3-SHA256SUMS.txt)

1. Téléchargez le ZIP complet et la somme de contrôle depuis la page de version. Comparez SHA-256 dans PowerShell avec RC3-SHA256SUMS.txt. En cas de différence, retéléchargez.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc3-Windows-x64.zip
   ```

2. Extrayez tous les fichiers dans un dossier accessible en écriture, par exemple Documents\DayZSuite-RC3. Lancez Run-DayZSuite.cmd dans ce dossier, pas dans le ZIP. Conservez EXE, DLL, plugins Qt, Python et utilitaires ensemble. Ni installateur ni droits administrateur ne sont normalement nécessaires. N’écrasez pas vos projets.
3. En cas d’échec, vérifiez extraction, espace libre, quarantaine de sécurité et diagnostic de lancement. Ne désactivez pas les protections ; confirmez la provenance officielle. Analysez les contenus DayZ et Workshop installés. Sauvegardez vos projets, testez le mod et gardez les rapports. La validation GUI/GPU sur Windows physique et dans DayZ reste nécessaire.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manuel](USER_MANUAL_FR.md)
