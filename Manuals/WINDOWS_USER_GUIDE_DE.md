# DayZ Suite — Windows-Installation

**1.0.0 RC12 · 29. Dezember 2026**

RC12 ist die aktuelle portable Windows-x64-Version.

- [RC12 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc12)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip.sha256)

1. Komplettes ZIP und Prüfsumme von der Release-Seite laden. In PowerShell SHA-256 mit der Zeile in DayZSuite-1.0.0-rc12-Windows-x64.zip.sha256 vergleichen. Bei Abweichung erneut laden.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc12-Windows-x64.zip
   ```

2. Alle Dateien in einen beschreibbaren Ordner entpacken, z. B. Documents\DayZSuite-RC12. Dort Run-DayZSuite.cmd starten, nicht im ZIP. EXE, DLLs, Qt-Plugins, Python und Hilfsprogramme zusammenlassen. Normalerweise sind weder Installer noch Administratorrechte nötig. Bestehende Projekte nicht überschreiben.
3. Bei Startproblemen Entpacken, Speicherplatz, Quarantäne der Sicherheitssoftware und Startdiagnose prüfen. Schutzfunktionen nicht deaktivieren; offizielle Downloadquelle kontrollieren. Installierte DayZ- und Workshop-Inhalte scannen. Projekte sichern, Mod testen und Berichte aufbewahren. Physische Windows-GUI-/GPU- und DayZ-Tests bleiben erforderlich.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Anleitung](USER_GUIDE_DE.md) · [Handbuch](USER_MANUAL_DE.md)

Beide Pakete enthalten die vollständigen aktualisierten RC12-Handbücher im Ordner Manuals; ein separates Handbuch-ZIP ist ebenfalls auf der Release-Seite verfügbar.


RC12 bestand je Plattform 64 native, 178 Python- und 5 PBO-Hilfstests; AppImage-UI-Tests unter X11/Wayland und die Windows-Laufzeitprüfung waren erfolgreich. Physische Desktop-/GPU- und DayZ-Tests bleiben erforderlich.


Wenn die Anwendung startet: Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Bereinigte lokale Vorschau vor dem Teilen prüfen. Andernfalls Terminal-/Startfehler und vorhandene Sitzungsprotokolle sichern; sehr frühe Startfehler werden möglicherweise nicht erfasst.

## RC9 — Vorschau, Wiederherstellung und Arbeitsbereich

- In **Collection Wizard → Collections → Collection tools → Preview** ein gespeichertes Objekt auswählen. **Retry** wiederholt fehlgeschlagene Vorschauen. Größe und Blickwinkel werden gespeichert; beim Einklappen oder Wechsel werden unnötige Prozesse beendet. Das Linux AppImage enthält nun die Offscreen-Laufzeit.
- **Menu → Recover autosaved project…** öffnet eine separate lokale Wiederherstellungskopie. Etwa alle 90 Sekunden werden geeignete gespeicherte Modulstände und bestätigte Wizard-Metadaten gesichert. Originaldateien bleiben unverändert; ungespeicherte Studio-Entwürfe werden nicht automatisch übernommen. Danach **Save As** verwenden. Automatische Sicherung ist in Settings umschaltbar.
- Im Sammlungsbaum **Undo collection change** / **Redo collection change** per Rechtsklick (Strg+Z, systemübliches Wiederholen). Geänderte oder fehlende Snapshots verhindern unsichere Wiederherstellung.
- In der Asset Library **All assets**, **Favourites** oder **Recently used** wählen; Stern oder Kontextmenü verwalten Favoriten und kopieren den Asset-Namen.
- **Workspace → Remember current workspace layout** speichert das normale Layout. Häufige Dialoge merken sich Größe und Position. **Menu → Keyboard shortcuts…** zeigt Tastenkürzel.
- **Settings → Resource usage…** zeigt logische CPUs, verfügbaren RAM und Cache-Budget/-Nutzung. **Clear temporary preview caches** löscht nur temporäre Vorschau-/Analysedaten, keine Projekte oder Exporte.
- Die Exportübersicht zeigt die tatsächliche PBO-Anzahl und Gesamtgröße in MiB. Decal- und Export-Engines bleiben unverändert.

## RC10–RC11 — Inventar, präzise Farbauswahl und Speicherplatz

- **Inventarverknüpfungen:** Der Master-Export korrigiert einen veralteten verknüpften Klassennamen nur bei genau einer gepackten Erscheinungsvariante mit passender Kollektion, Variante, Installationsquelle, Basisklasse und Modellfamilie. Fehlende oder mehrdeutige Treffer blockieren den Export. Familieneinstellungen gelten auch für künftig verifizierte Varianten.
- **Slot-Reihenfolge:** Im Item Studio **Proposed inventory** wählen. Einen Slot auf einen anderen ziehen oder **Move slot up / Move slot down** benutzen. Auch der Slot Designer bietet Verschieben. Das Originalinventar ist schreibgeschützt. Projekt speichern; für verknüpfte Varianten **Apply all inventory settings to family** verwenden. Slots, kompatible Gegenstände, Icons und Maße bleiben erhalten. Die Reihenfolge wird in der Export-Konfiguration gespeichert; Anzeige in DayZ auf einem Testserver prüfen.
- **Farbauswahl:** Im Arbeitsbereich-Picker **3D preview** (wenn vorhanden) oder **Workspace / Current dialog** wählen. Mit Mausrad oder +/− bis 1600 % zoomen, mit rechter/mittlerer Maustaste ziehen, **Fit preview** setzt die Ansicht zurück. Klick liest den ursprünglichen gerenderten Pixel; Farbfeld und HEX-Wert folgen dem Zeiger. Esc bricht ab. Texturpixel werden nicht verändert.
- **Speicherplatz:** Unter Collection Wizard → Mod setup **Optimize texture storage (protect decals)** wählen: Auto DXT1/DXT5, verlustfreie LZO-Kompression, maximal 2048 für geeignete deckende Farbtexturen und gemeinsame Nutzung byteidentischer Texturen. Bestehende Projekte werden nicht automatisch umgestellt. Sichtbare Decals, Alpha und materialgebundene Fahrzeugatlanten behalten ihre Auflösung; Cache-Wiederverwendung spart nur Exportzeit. PBO-Aufteilung ändert die Struktur, nicht die Kompression. Speichern und in einen neuen Ordner exportieren. Die Beispielgröße ist keine Vorhersage der PBO-Größe. **Extras/Texture_Encoding_Report.txt** zeigt Einstellungen, tatsächliche Formate, Maße, komprimierte Mipmaps und Bytes. Original und optimierten Export desselben Projekts vergleichen.
- Vor dem Upgrade sichern. Ältere Builds verstehen die neue Slot-Reihenfolge eventuell nicht. Decal-Komposition, Orientierung, Masken und Kodierungsschutz bleiben unverändert.

## RC12 — Automatische PBO-Dateinamen

Retexture, Zombies und Animals: Der Sammlungsname bestimmt den PBO-Dateinamen (RC_SpecialItems_Gear → rc_specialitems_gear.pbo). Unter Export settings kann Rename PBO den Namen überschreiben; Reset filename stellt die Automatik wieder her. inventory.pbo und vehicle.pbo bleiben Standard. Der Master-Export vergibt eindeutige interne Addon-Identitäten anhand der Master- und Modul-ID. Öffentliche Klassennamen, Slot-IDs und Texturbytes bleiben erhalten; interne Abhängigkeiten und Ressourcenpfade werden angepasst. Altes Projekt öffnen, speichern, in einen neuen Ordner exportieren, neue PBOs signieren und alte PBOs auf Server und Client ersetzen. Master-ID beibehalten; externe Abhängigkeiten auf alte Addon-Namen aktualisieren.
