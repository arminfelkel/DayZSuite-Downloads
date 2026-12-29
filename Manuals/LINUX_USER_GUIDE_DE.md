# DayZ Suite — Linux-Installation

**1.0.0 RC9 · 29. Dezember 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256)

AppImage in einen beschreibbaren Ordner herunterladen. Im Dateimanager unter Eigenschaften → Berechtigungen die Ausführung als Programm zulassen und im Desktopmodus doppelklicken. Kompilierung und Wine sind nicht erforderlich. Der Starter bevorzugt einen aktiven Wayland-Compositor, nutzt XCB/XWayland als Ausweichlösung bei verfügbarem DISPLAY und respektiert explizites QT_QPA_PLATFORM. Bei Startproblemen im Terminal ausführen; `QT_QPA_PLATFORM=xcb` oder `QT_QPA_PLATFORM=wayland` kann explizit gesetzt werden. Falls FUSE fehlt, die AppImage-Extraktionsalternative verwenden. Basis ist Ubuntu 24.04; Bazzite, SteamOS und andere Distributionen sind Zielplattformen, nicht zertifiziert. Projekte sichern, nur autorisierte lokale DayZ-/Workshop-Ressourcen scannen und Exporte im Spiel testen.

```bash
sha256sum -c DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_DE.md) · [Manual](USER_MANUAL_DE.md)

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

