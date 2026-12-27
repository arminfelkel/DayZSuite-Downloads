# DayZ Suite — Windows-Installation

**1.0.0 RC3 · RC4 preview · 27 December 2026**

RC3 ist die verfügbare portable Windows-x64-Version. RC4 ist noch nicht veröffentlicht; ältere Alpha-Versionen zeigen nicht alle neuen Funktionen.

- [RC3 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc3)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc3/DayZSuite-1.0.0-rc3-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc3/RC3-SHA256SUMS.txt)

1. Komplettes ZIP und Prüfsumme von der Release-Seite laden. In PowerShell SHA-256 mit der Zeile in RC3-SHA256SUMS.txt vergleichen. Bei Abweichung erneut laden.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc3-Windows-x64.zip
   ```

2. Alle Dateien in einen beschreibbaren Ordner entpacken, z. B. Documents\DayZSuite-RC3. Dort Run-DayZSuite.cmd starten, nicht im ZIP. EXE, DLLs, Qt-Plugins, Python und Hilfsprogramme zusammenlassen. Normalerweise sind weder Installer noch Administratorrechte nötig. Bestehende Projekte nicht überschreiben.
3. Bei Startproblemen Entpacken, Speicherplatz, Quarantäne der Sicherheitssoftware und Startdiagnose prüfen. Schutzfunktionen nicht deaktivieren; offizielle Downloadquelle kontrollieren. Installierte DayZ- und Workshop-Inhalte scannen. Projekte sichern, Mod testen und Berichte aufbewahren. Physische Windows-GUI-/GPU- und DayZ-Tests bleiben erforderlich.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Anleitung](USER_GUIDE_DE.md) · [Handbuch](USER_MANUAL_DE.md)
