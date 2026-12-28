# DayZ Suite — Windows-Installation

**1.0.0 RC7 · 28. Dezember 2026**

RC7 ist die aktuelle portable Windows-x64-Version.

- [RC7 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc7)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256)

1. Komplettes ZIP und Prüfsumme von der Release-Seite laden. In PowerShell SHA-256 mit der Zeile in DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256 vergleichen. Bei Abweichung erneut laden.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc7-Windows-x64.zip
   ```

2. Alle Dateien in einen beschreibbaren Ordner entpacken, z. B. Documents\DayZSuite-RC7. Dort Run-DayZSuite.cmd starten, nicht im ZIP. EXE, DLLs, Qt-Plugins, Python und Hilfsprogramme zusammenlassen. Normalerweise sind weder Installer noch Administratorrechte nötig. Bestehende Projekte nicht überschreiben.
3. Bei Startproblemen Entpacken, Speicherplatz, Quarantäne der Sicherheitssoftware und Startdiagnose prüfen. Schutzfunktionen nicht deaktivieren; offizielle Downloadquelle kontrollieren. Installierte DayZ- und Workshop-Inhalte scannen. Projekte sichern, Mod testen und Berichte aufbewahren. Physische Windows-GUI-/GPU- und DayZ-Tests bleiben erforderlich.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Anleitung](USER_GUIDE_DE.md) · [Handbuch](USER_MANUAL_DE.md)

Die geprüften Binärpakete enthalten ältere Handbücher; die aktuellen RC7-Anleitungen online oder als separate Dokumentations-ZIP im RC7-Release nutzen.


RC7 bestand je Plattform 59 native, 164 Python- und 5 PBO-Hilfstests; AppImage-UI-Tests unter X11/Wayland und die Windows-Laufzeitprüfung waren erfolgreich. Physische Desktop-/GPU- und DayZ-Tests bleiben erforderlich.
