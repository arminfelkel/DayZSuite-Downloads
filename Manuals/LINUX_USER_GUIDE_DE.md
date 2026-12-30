# DayZ Suite — Linux-Installation

**1.0.0 RC13 · 30. Dezember 2026**

RC13 ist der neueste privat validierte Kandidat für Windows und Linux. Die visuelle Prüfung im Spiel und die öffentliche Freigabe stehen noch aus. RC12 ist das letzte öffentlich verfügbare Paket; bei betroffenen Master-Exporten können Texturen fehlen. Bestehende Projekte behalten und betroffene Mods mit RC13 erneut exportieren, sobald es verfügbar ist.

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage.sha256)

AppImage in einen beschreibbaren Ordner herunterladen. Im Dateimanager unter Eigenschaften → Berechtigungen die Ausführung als Programm zulassen und im Desktopmodus doppelklicken. Kompilierung und Wine sind nicht erforderlich. Der Starter bevorzugt einen aktiven Wayland-Compositor, nutzt XCB/XWayland als Ausweichlösung bei verfügbarem DISPLAY und respektiert explizites QT_QPA_PLATFORM. Bei Startproblemen im Terminal ausführen; `QT_QPA_PLATFORM=xcb` oder `QT_QPA_PLATFORM=wayland` kann explizit gesetzt werden. Falls FUSE fehlt, die AppImage-Extraktionsalternative verwenden. Basis ist Ubuntu 24.04; Bazzite, SteamOS und andere Distributionen sind Zielplattformen, nicht zertifiziert. Projekte sichern, nur autorisierte lokale DayZ-/Workshop-Ressourcen scannen und Exporte im Spiel testen.

```bash
sha256sum -c DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_DE.md) · [Manual](USER_MANUAL_DE.md)

Die privaten RC13-Testpakete enthalten Reparaturhinweise. Die öffentlichen RC12-Pakete samt Handbuch-ZIP bleiben historisch; die Online-Anleitungen beschreiben RC13. Bis zur Veröffentlichung von RC13 verwenden Downloadlinks und Beispielbefehle öffentliche RC12-Dateinamen. Für den privaten RC13-Test die tatsächlichen Dateinamen verwenden.


RC13 bestand je Plattform 64 native, 179 Python- und 5 PBO-Hilfstests; AppImage-UI-Tests unter X11/Wayland und die Windows-Laufzeitprüfung waren erfolgreich. Physische Desktop-/GPU- und DayZ-Tests bleiben erforderlich.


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

## RC13 — Fehlende Farben und Decals nach dem Export

RC13 korrigiert die nativen Textur- und Materialpfade in den finalen Master-PBOs, auch bei gemeinsam genutzten und aufgeteilten Texturen. Gespeicherte Designs, Klassennamen, interne Addon-IDs und Decal-Positionen bleiben erhalten. Projekt sichern, öffnen, speichern und in einen leeren Ordner exportieren. Neue PBOs bei Bedarf signieren und alle alten Mod-Dateien auf Server und Client ersetzen. Neu gespawnte Gegenstände im Inventar, getragen und in der Spielwelt prüfen. Bei fehlenden Texturen die finale PBO und das Client-RPT bereitstellen.
