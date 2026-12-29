# DayZ Suite — Windows-Installation

**1.0.0 RC9 · 29. Dezember 2026**

RC9 ist die aktuelle portable Windows-x64-Version.

- [RC9 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc9)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256)

1. Komplettes ZIP und Prüfsumme von der Release-Seite laden. In PowerShell SHA-256 mit der Zeile in DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256 vergleichen. Bei Abweichung erneut laden.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc9-Windows-x64.zip
   ```

2. Alle Dateien in einen beschreibbaren Ordner entpacken, z. B. Documents\DayZSuite-RC9. Dort Run-DayZSuite.cmd starten, nicht im ZIP. EXE, DLLs, Qt-Plugins, Python und Hilfsprogramme zusammenlassen. Normalerweise sind weder Installer noch Administratorrechte nötig. Bestehende Projekte nicht überschreiben.
3. Bei Startproblemen Entpacken, Speicherplatz, Quarantäne der Sicherheitssoftware und Startdiagnose prüfen. Schutzfunktionen nicht deaktivieren; offizielle Downloadquelle kontrollieren. Installierte DayZ- und Workshop-Inhalte scannen. Projekte sichern, Mod testen und Berichte aufbewahren. Physische Windows-GUI-/GPU- und DayZ-Tests bleiben erforderlich.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Anleitung](USER_GUIDE_DE.md) · [Handbuch](USER_MANUAL_DE.md)

Beide Pakete enthalten die vollständigen aktualisierten RC9-Handbücher im Ordner Manuals; ein separates Handbuch-ZIP ist ebenfalls auf der Release-Seite verfügbar.


RC9 bestand je Plattform 62 native, 164 Python- und 5 PBO-Hilfstests; AppImage-UI-Tests unter X11/Wayland und die Windows-Laufzeitprüfung waren erfolgreich. Physische Desktop-/GPU- und DayZ-Tests bleiben erforderlich.


Wenn die Anwendung startet: Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Bereinigte lokale Vorschau vor dem Teilen prüfen. Andernfalls Terminal-/Startfehler und vorhandene Sitzungsprotokolle sichern; sehr frühe Startfehler werden möglicherweise nicht erfasst.

## RC9 — Vorschau, Wiederherstellung und Arbeitsbereich

- In **Collection Wizard → Collections → Collection tools → Preview** ein gespeichertes Objekt auswählen. **Retry** wiederholt fehlgeschlagene Vorschauen. Größe und Blickwinkel werden gespeichert; beim Einklappen oder Wechsel werden unnötige Prozesse beendet. Das Linux AppImage enthält nun die Offscreen-Laufzeit.
- **Menu → Recover autosaved project…** öffnet eine separate lokale Wiederherstellungskopie. Etwa alle 90 Sekunden werden geeignete gespeicherte Modulstände und bestätigte Wizard-Metadaten gesichert. Originaldateien bleiben unverändert; ungespeicherte Studio-Entwürfe werden nicht automatisch übernommen. Danach **Save As** verwenden. Automatische Sicherung ist in Settings umschaltbar.
- Im Sammlungsbaum **Undo collection change** / **Redo collection change** per Rechtsklick (Strg+Z, systemübliches Wiederholen). Geänderte oder fehlende Snapshots verhindern unsichere Wiederherstellung.
- In der Asset Library **All assets**, **Favourites** oder **Recently used** wählen; Stern oder Kontextmenü verwalten Favoriten und kopieren den Asset-Namen.
- **Workspace → Remember current workspace layout** speichert das normale Layout. Häufige Dialoge merken sich Größe und Position. **Menu → Keyboard shortcuts…** zeigt Tastenkürzel.
- **Settings → Resource usage…** zeigt logische CPUs, verfügbaren RAM und Cache-Budget/-Nutzung. **Clear temporary preview caches** löscht nur temporäre Vorschau-/Analysedaten, keine Projekte oder Exporte.
- Die Exportübersicht zeigt die tatsächliche PBO-Anzahl und Gesamtgröße in MiB. Decal- und Export-Engines bleiben unverändert.

