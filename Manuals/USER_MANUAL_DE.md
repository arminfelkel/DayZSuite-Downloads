# DayZ Suite — Benutzerhandbuch

**1.0.0 RC13 · 30. Dezember 2026**

RC13 ist der neueste privat validierte Kandidat für Windows und Linux. Die visuelle Prüfung im Spiel und die öffentliche Freigabe stehen noch aus. RC12 ist das letzte öffentlich verfügbare Paket; bei betroffenen Master-Exporten können Texturen fehlen. Bestehende Projekte behalten und betroffene Mods mit RC13 erneut exportieren, sobald es verfügbar ist. Englische Menübezeichnungen erleichtern die Orientierung. Echte Screenshots stammen teilweise aus früheren Builds mit weiterhin relevanten Elementen; neue Funktionen werden im Text erklärt.

## 1. Installation und Start

Unter Windows das vollständige portable x64-Archiv in einen beschreibbaren Ordner entpacken und `Run-DayZSuite.cmd` starten. EXE, DLLs, Qt-Plug-ins, Python-Laufzeit und Hilfsprogramme zusammenlassen. Nicht direkt aus dem ZIP starten. Siehe [Windows-Installation](WINDOWS_USER_GUIDE_DE.md). Unter Linux das native x86_64-AppImage herunterladen, in den Dateieigenschaften die Ausführung erlauben und im Desktopmodus doppelklicken. Siehe [Linux-Installation](LINUX_USER_GUIDE_DE.md).

**Home** bietet drei Studios mit gemeinsamer Asset Library links, Arbeitsbereich in der Mitte, Eigenschaften rechts und Resource Library unten. Sprache und Design unter Settings ändern. Befehle ziehen oder über `…` → Customize toolbar anordnen. Export Mod bleibt gut erreichbar. Projekte über die Werkzeugleiste öffnen und speichern.

![Startseite mit drei Studios](screenshots/home-studios.jpg)

## 2. Master-Projekt erstellen

**Collection Wizard → Mod setup → New unified project**: Mod-Kennung, Anzeigename, Autor, Version, Beschreibung, Klassenpräfix, Exportziel und Leistungsprofil festlegen. `.dzcollection` speichern; Save as erzeugt eine separate Kopie. Alte Projekte zunächst sichern.

Unter **Collections**: **Retexture → Zombies → Animals → Item configuration → Vehicles**. Add asset, Import saved collections, Edit in Studio und Configure in Item Studio nutzen. Sammlung und Variante aufklappen, um ein Objekt auszuwählen. Rechts stehen kontextabhängig Equipment/Models, Set settings, Gameplay und Tools. Rechtsklick auf den Variantenkopf: New variant, Rename variant, Duplicate variant; auf ein Objekt: Move to new variant / Move to variant. Strg/Umschalt ermöglicht Mehrfachauswahl, Verschieben/Entfernen lässt sich im aktuellen Assistenten rückgängig machen. Umbenennen/Verschieben erhält bestehende Klassenidentitäten; Duplizieren erzeugt neue Varianten. Inventargruppen organisieren vorhandene Klassen, ohne Geometrie zu kopieren. Abhängigkeiten vor dem Löschen prüfen.

![Kategorien und Sammlungswerkzeuge](screenshots/collection-categories.jpg)

![Kontextmenü einer Variante – ältere Aufnahme](screenshots/variant-context.jpg)

## 3. Retexture: Assets, Materialien und Masken

**Rescan** erfasst installierte DayZ-/Workshop-PBOs; Quelle, Kategorie, Typ und Fähigkeit filtern. Dateiname, Klasse, Elternklasse oder Anzeigename suchen (Assault Backpack / `boulder_m53`). Ein Suchtreffer ist keine Exportgarantie. Originalklasse/Quellvariante und den richtigen bearbeitbaren Farbtextur-Slot wählen. Boden-, Männer- und Frauenmodelle können unterschiedliche UV-Atlanten haben.

**Artwork / import** für Muster, Textur oder Vollfarbe; **Pattern / adjustments** für Smart Retexture/Vollersatz, Kacheln/Einpassen, Größe, Drehung und Ersatzstärke. **Colour / details / graphics / masks** schützt Reißverschlüsse, Gürtel, Knieschoner und Gurte. UV-/3D-Ansicht, Originalfarbe, Normal-/Ambient-Map und Ausgabe prüfen. Patterns, Textures, Masks, Decals, Materials und Icons in der Ressourcenbibliothek nach Ordnern organisieren, importieren und suchen. Keine funktionalen Texturen oder installierten Spieldateien überschreiben.

![Ressourcenbibliothek](screenshots/resource-tabs.jpg)

![Muster und Ersatzstärke an G3-Hosen](screenshots/g3-material-adjustments.jpg)

## 4. Decals und 50 Patches in einem Durchgang

**Decals / graphics → Edit decal layers…** des richtigen UV-Slots öffnen. Transparente Grafik hinzufügen; Ebene auswählen und in UV oder über Place on 3D model platzieren. Anfasser, UV-Koordinaten, Logo-Größe, Drehung, Deckkraft und Verwitterung einstellen. Flip artwork horizontally/vertically spiegelt die Grafik; Flip UV position X ändert die Position. In RC3 zentriert **Fit decal** unter der Ebenenliste bzw. im Kontextmenü die Ebene und passt sie unter Erhalt von Seitenverhältnis und Drehung an die UV-Leinwand an. Fit artwork ist dagegen für die Basisgrafik. Ein quadratischer Patch kann bei 100 % passen; nicht runde Logos benötigen ggf. mehr Rand bzw. eine einfarbige Basis. Transparenz lässt den Hintergrund sichtbar. Fit decal erkennt keine kreisförmige UV-Insel. Gemeinsame/gespiegelte UVs können Motive wiederholen. Beide Seiten, PAA-Ausgabe und Spiel prüfen.

![Position, Größe und Drehung – Aufnahme vor Fit decal](screenshots/decal-layer-controls.jpg)

**Stapelersetzung (RC3):**

1. Einen Patch mit einer korrekt platzierten, benannten Decal-Ebene erstellen und als Set speichern.
2. Collection Wizard → Retexture: Rechtsklick auf den Variantenkopf (nicht Modell) → **Duplicate variant…**, alternativ Tools → Duplicate selected set.
3. Für die benannte Ebene **Replace logo (multiple variants)** wählen. Keep existing base wird automatisch gesetzt; Replace base from resource library (multiple variants) ersetzt hingegen das Basismaterial.
4. Choose artwork → Decals → All folders. Strg-Klick, Umschalt-Klick oder Strg+A für die aktive Galerie/Filterung. Bilder bestätigen, optional Präfix `Patch_` wählen. Pro Bild entsteht eine Variante; Kollisionen werden übersprungen und gemeldet. Das Quellset bleibt erhalten.
5. Projekt speichern. UV-Position, Größe, Drehung, Spiegelung, übrige Ebenen, Masken, Gameplay und geprüfte verknüpfte Inventarregeln bleiben erhalten. Eine Ebene eines Vorlagensets je Stapel; abweichende Formen vor Export prüfen.

![Mehrere ausgewählte Decals](screenshots/batch-decal-selection.jpg)

## 5. Zombies, Tiere und Gameplay

Infizierte und Tiere im Retexture Studio mit passender Asset-Kategorie bearbeiten, im Wizard separat verwalten. Ältere reine Kreaturen-Sets per Move to dedicated creature collection verschieben; der Modelltyp wird verifiziert. Gameplay für Kleidung/Ausrüstung bietet geprüfte Haltbarkeit, Isolation und Cargo. Kreaturen nutzen quellbezogene Schadens-, Erkennungs-/Angriffs- und Verhaltenswerte; nur gespeicherte Präferenzen sind nicht automatisch exportierbar. Quellklasse und unterstützte Parameter prüfen. Standard-PBOs: `zombies.pbo`, `animals.pbo`.

![Gameplay für Ausrüstung – Einzelwerte und Apply to all (ältere Aufnahme)](screenshots/gameplay-gear-settings.jpg)

## 6. Item Configuration Studio

Geprüftes Host-Objekt auswählen oder gespeicherte Retexture über Configure in Item Studio verknüpfen. Keine zweite Inventarklasse erzeugen, außer absichtlich. **Edit slots → New slot / icon**: kompatibles Objekt, Gruppe oder nativen Slot, Suffix, Anzahl, Beschriftung, Icon und internen Slot wählen. Cargo-/Objektgröße bearbeiten; Slots umsortieren, ändern oder entfernen. Fill missing icons schlägt vorhandene Symbole vor und erhält explizite Icons. Apply settings to: einzelnes Objekt, verknüpfte Retextures oder gesamte geprüfte Familie; letzteres kann Originalfarbklassen im erzeugten Mod patchen. Verknüpftes Item Studio ist für Inventargrößen maßgeblich; Links beim Verschieben erhalten. Eigene 3D-Positionen sind nur Vorschau, soweit keine geprüften nativen Proxys existieren. Unterdialog mit Apply/Done oder Back abschließen.

![Inventar-Slots, Cargo, Familienoptionen und fehlende Icons (ältere Aufnahme)](screenshots/inventory-slots.jpg)

## 7. Vehicle Paint Studio

Komplettes Fahrzeug öffnen, Chassis, Türen, Motorhaube, andere Panels, Quellfarbe und Klassen verifizieren. Source → Resolve source classes und Panel diagnostics, Surfaces für lackierbare Flächen, Paint für Farbe/Muster, Decals / masks für unabhängige Ebenen. Auch der Rahmen oberhalb eines Rades kann ein Logo tragen, wenn UV und Hidden Selection beschreibbar sind. Glas, Zierleisten und Licht schützen. Review / export preview zeigt Original, Entwurf, verifizierte Ausgabe und Shared UV coverage. Konflikte im gemeinsamen Atlas bewusst lösen; Wiederholungen sind möglich. Ein PBO beweist nicht, dass alle Änderungen enthalten sind. Fahrzeug zur Sammlung hinzufügen und speichern.

![Fahrzeugquelle und Panel-Vorschau (ältere Aufnahme)](screenshots/vehicle-source-preview.jpg)

## 8. Sicher exportieren

In **Mod setup** sind Compatibility — DXT5 und Original resolution die Standardwahl. Auto — DXT1 opaque / DXT5 alpha nutzt DXT1 nur bei vollständig deckenden Pixeln. LZO komprimiert Mipmaps verlustfrei, wenn kleiner; Maximum 2048 schützt Decals/Alpha; identische Texturen nur nach Prüfung gemeinsam nutzen; PBOs ab 1,5 GiB nur sicher aufteilen. Der begrenzte Cache Reuse unchanged encoded textures spart Encoding, ohne Klassen-/UV-/Decal-Prüfung zu umgehen. Bei wenig RAM konservatives Leistungsprofil wählen; Schätzungen sind keine Garantien.

**Export settings**: Klassen/Types/Abhängigkeiten, Beschreibung, Details, Collagen, Backup, entpackte PBO-Quellen, PNGs, Economy, Signatur und Auslieferung. In-game item names: Originalname oder Original + Variantenfarbe, bei ungelöster Übersetzung Original erben. Kurze Klassen optional; Änderungen bestehender Klassen gefährden Serverpersistenz. Stabile Präfixe und IDs verwenden; PBO-Aliasse ändern keine Klassen/Slots. Standard `vehicle.pbo`, `inventory.pbo`, Extras-Ordner `ItemConfiguration`.

Alle Änderungen und Projekt speichern. **Review & export**: Warnungen und Abhängigkeiten prüfen, Export Mod ohne routinemäßige Modulbestätigung. Verified subsets erlauben dokumentierte Auslassungen; für Vollständigkeit deaktivieren. Addons, `Extras/Validation_Summary.json`, `Release_Manifest.json`, `Export_Report*.txt` und Fehlerberichte kontrollieren. Workshop-ZIP enthält Laufzeitdateien, lädt nicht zu Steam hoch. Mit Abhängigkeiten in DayZ Boden-/Tragemodelle, Schadenszustände, lesbare Schrift, Fahrzeuge, Cargo/Slots/Icons, Kreaturen und Neustartpersistenz testen.

![Exportoptionen (ältere Aufnahme)](screenshots/collection-export-991.jpg)

## 9. Neuerungen in RC4

- Save project speichert geprüfte Änderungen bei offenem Editor. **Done editing** (Werkzeugleiste/Hauptmenü aller drei Studios) speichert gültige Änderungen, gibt das Objekt frei und öffnet den Wizard. Studiowechsel, Wizard und Export übernehmen gültige Sammlungsänderungen zuvor automatisch. Unfertige Inventarformulare, unplatzierte Decals, ungelöste Quellen und Schreibfehler blockieren weiterhin. Apply/Done oder Back nutzen, Platzierung abschließen/abbrechen, Quelle prüfen. Eigenständige Fahrzeugentwürfe hinzufügen oder separat speichern.
- **G3 CombatPants:** die genaue männliche Altitude-G3-Variante öffnen, Model / texture slot → CombatPants-Farbslot statt Belt wählen. Replacement strength und Maske prüfen. RC4 gleicht verifizierte Quell-/UV-Aliasse zwischen Editor und Export ab und priorisiert CombatPants. Falls zuvor explizit 0 % gespeichert: bei gewünschtem Ersatz auf 100 % setzen, speichern, Done editing. Gürtel und Masken nicht verändern. Erneut öffnen, Report sowie Boden-/Frauen-/Männermodelle und Spiel prüfen. Gespeicherte 0 % werden nicht automatisch überschrieben.
- Verbesserte Mehrfachauswahl; Decal-Orientierung und PAA-/Exportkern aus RC3 bleiben erhalten. Native Tests: Windows und Linux jeweils 57/57. Physische GUI/GPU- und DayZ-Prüfung ausstehend.

### RC5 und RC6 – neue Arbeitsabläufe

- **Erscheinungsvarianten duplizieren:** Collection Wizard → Collections, Rechtsklick auf die Variante → Duplicate variant… (oder Duplicate selected set unter Tools). Retexture, Zombies, Animals und Vehicles unterstützen den Austausch des Basismusters und benannter Decals. Mehrere Basisbilder ODER eine Decal-Ebene als Stapel wählen, nicht beides. Pro Bild entsteht eine Variante. Größe, Drehung, UV-Position, Spiegelung, Deckkraft und Mischmodus der Decals sowie Masken, Gameplay und geprüfte verknüpfte Konfiguration bleiben erhalten. In Item configuration den Host über Duplicate inventory configuration… duplizieren; das Aussehen in der jeweiligen Erscheinungssammlung ändern.

- **Objektvorschau:** Maus etwa eine halbe Sekunde über einem Objekt der Asset Library halten. Unterstützte Modelle erscheinen als neutrale 3D-Form (ohne Originalfarben), Bilder als Originalgrafik. Bei großen, unbekannten oder nicht unterstützten Objekten werden ggf. nur Metadaten gezeigt. Settings → Asset hover previews → Off / Small / Medium / Large. Die Vorschau verändert die Editorauswahl nicht und wird sitzungsweise zwischengespeichert.

- **Ordner organisieren:** In der Resource library einen Ordner auf einen anderen Ordner derselben Kategorie oder auf All folders ziehen, um ihn auf die oberste Ebene zu verschieben. Unterordner und Dateien werden mitverschoben; Favoriten und zuletzt verwendete Pfade folgen. Namenskonflikte, Verschieben in sich selbst oder eigene Unterordner sowie unsichere Pfade werden abgewiesen. Gleichrangige Ordner bleiben alphabetisch sortiert. Für ausgewählte Bilder in anderen Kategorien Move to category… verwenden.

- **Andocken:** In der schwebenden Resource library View → Dock resource library wählen. Alternativ Menu → Workspace → Dock resource library oder Resource library height → Standard. Je nach Fenstersystem funktioniert auch ein Doppelklick auf die Titelleiste. Dialoge an Titelleiste oder Workflow-Kopf verschieben.

- **Linux-Farbauswahl und Vollbild:** Unter Wayland mit Pick colour from workspace… im Farbdialog eine sichtbare App-Grafik oder 3D-Vorschau abtasten, statt den gesamten Desktop zu erfassen. Vollbild über die Viewport-Funktion ein- und ausschalten. Beide Abläufe wurden im tatsächlichen AppImage unter X11 und Wayland geprüft. Je 64 native und 173 Python-Regressionstests (RC11) unter Windows und Linux bestanden; Prüfungen auf realer Hardware und in DayZ bleiben erforderlich.



### RC7 — schnellere Arbeitsfläche und überprüfbarer Export

- **Vorschau beim Darüberfahren:** Settings → Asset hover previews → Small (160 px), Medium (256 px), Large (320 px) oder Off. Das Vorschaubild wird an die sichtbare Modellgeometrie angepasst; rechts stehen die Details. Die neutrale Modellvorschau zeigt keine Originalfarben. Bei nicht unterstützten Assets erscheinen möglicherweise nur Metadaten.

- **Adaptive Ressourcen:** Settings → Performance profile → Automatic (hardware-aware). Neue Installationen verwenden Automatic; vorhandene explizite Profile bleiben erhalten. Leistungsfähige Rechner können bis zu 16 Vorschau-Threads und ein UI-Cache-Budget von 2 GiB nutzen. Der verfügbare Speicher wird außerhalb von Sammlungsaufgaben regelmäßig geprüft. Lightweight, Balanced und High quality bleiben auswählbar. Dies sind Obergrenzen, keine erzwungenen Speicherbelegungen; GPU-Limits sind separat. Gespeicherte Exporteinstellungen bleiben unverändert.

- **Symbolleiste:** Befehle innerhalb der oberen Leiste oder aus … / More tools an die gewünschte Position ziehen. Auf More tools ablegen, um die Priorität zu senken. Nachfolgende Befehle wandern bei Platzmangel ins Menü; Export Mod bleibt angeheftet und die Reihenfolge gespeichert. Alternativ Customize toolbar… verwenden.

- **Texturcodierung prüfen:** Collection Wizard → Mod setup → Texture encoding: Auto wählt DXT1 für vollständig deckende Texturen und DXT5 für Alpha, Compatibility verwendet DXT5. Optionales LZO komprimiert Mipmaps nur bei geringerer Größe verlustfrei. Texture resolution → 2048 begrenzt geeignete deckende Farbtexturen; Decals, Alpha und materialgebundene Fahrzeugatlanten bleiben geschützt. Original resolution verkleinert nicht. Vor Export speichern. Extras/Texture_Encoding_Report.txt zeigt Formate, Abmessungen, gespeicherte Größen und komprimierte Mipmaps der endgültigen PBO/PAA-Dateien. Die Schätzung im Assistenten ist kein garantierter Gesamtwert. Gründe für beibehaltene Auflösungen im Exportbericht prüfen; Decals erhalten und im Spiel testen.

RC11 bestand je Plattform 64 native, 173 Python- und 5 PBO-Hilfstests; AppImage-UI-Tests unter X11/Wayland und die Windows-Laufzeitprüfung waren erfolgreich. Physische Desktop-/GPU- und DayZ-Tests bleiben erforderlich.

Beide Pakete enthalten die vollständigen aktualisierten RC11-Handbücher im Ordner Manuals; ein separates Handbuch-ZIP ist ebenfalls auf der Release-Seite verfügbar.


## 10. Referenz und Fehlerbehebung

### Texturen und Materialien

Vergleiche Source und Output in UV- und 3D-Ansicht. Normal-/Ambient-Referenzen, Studiolicht und die Entfernung von Hilfsdreiecken dienen der Vorschau; sie verändern das installierte Modell nicht. Prüfe Quellklasse, Hidden Selection, Atlasgröße, slotspezifisches Preset und Maske. Ist ein T-Shirt getragen korrekt, im Inventar oder am Boden aber falsch, vergleiche Ground-, Male- und Female-Farbslots sowie die exportierten hiddenSelectionsTextures. Übertrage keinen Atlas blind auf eine andere UV-Anordnung. Bei mehrdeutiger Zuordnung (z. B. Dingo-Tür Desert) Quellklassen aus dem installierten Mod auflösen; nicht raten oder Glas ersetzen. Wenn nur der Gürtel geändert ist, den CombatPants-Slot statt nur des aktiven Schiebereglers prüfen.

![Musterregler – ältere Aufnahme](screenshots/texture-adjustments.jpg)

![Detail- und Maskenregler – ältere Aufnahme](screenshots/texture-details.jpg)

### Decals

Bei spiegelverkehrtem Text zwischen Bildspiegelung und UV-Positionsspiegelung unterscheiden. Gespeicherte Ausrichtung, PNG vor PAA, kodierte Textur und die richtige Spielfläche vergleichen. Gemeinsame UV-Inseln können Grafiken auf anderen Flächen spiegeln oder wiederholen. Unabhängige Platzierung benötigt eigene beschreibbare UV-Flächen. Bei Konflikten den gemeinsamen Atlas im Vehicle Studio prüfen; nur eine bewusst gewünschte gemeinsame Darstellung akzeptieren. Exportfehler nicht durch Löschen von Berichten verbergen. Passt ein Decal auf die Leinwand, aber nicht auf den Patch, Größe oder Mittelpunkt anpassen; transparente Stellen lassen die Grundfarbe sichtbar.

### Inventar und große Projekte

Ein Host nimmt kompatible Gegenstände auf. Native Slots sind installierte CfgSlots; ein eigener Slot erhält einen eindeutigen Namen. Pro internem Slot ist ein Gegenstand möglich. Keine doppelten Suffixe. Für Erste-Hilfe-Taschen z. B. geprüfte Gruppen für Tabletten, Pens, Infusionen und Verbände verwenden; für Schutzkoffer Reparaturmaterial. Verifizierte Icon-Referenzen wählen. Bei abweichenden Familienmitgliedern die gewünschten Familieneinstellungen erneut anwenden. Die gesamte Familie kann Originalfarben im erzeugten Mod überschreiben. Vor Entfernen einer verlinkten Darstellung die Inventarregel auflösen. Originaldateien beim Import von .dzcollection, .dzitems und .dzvehiclecollection sichern. Bei Tausenden Einträgen Suche/Filter, sparsames Speicherprofil, begrenzten Cache und Laufwerk mit freiem Platz nutzen. Nach Workshop-Updates neu scannen. Leistung hängt von Hardware, Texturgrößen und Quelldaten ab.

### Freigabeprüfung

Collage und Einzelfotos mit dem kodierten Ergebnis vergleichen. Klassennamen, Abhängigkeiten, Anzahl der Types, Masken, UV-Ausrichtung, fehlende Icons und Signaturstatus überprüfen. Ein verifiziertes Teilergebnis ist kein vollständiger Mod. Bei Bedarf lokal mit vertrauenswürdigen Werkzeugen signieren; private Schlüssel niemals teilen. Mit allen Abhängigkeiten starten, RPT prüfen, Gegenstände am Boden/im Inventar/getragen, Schaden, Slots, Tiere, Infizierte, Fahrzeugteile, Neustart-Persistenz und Economy testen. Letzte getestete Version sichern.

![Kollektion prüfen – ältere Aufnahme](screenshots/collection-preview-993.jpg)

### Linux / Bazzite

Das native AppImage ist der empfohlene Linux-Download. Siehe [Linux-Installation](LINUX_USER_GUIDE_DE.md) für Desktopstart, Prüfsumme und Fehlerdiagnose. Eine Kompilierung ist nicht erforderlich.


## RC8 — Sammlungs-Vorschau und Fehlerdiagnose

Im Collection Wizard → Collections rechts unter Collection Wizard Tools **Preview** aufklappen und ein gespeichertes Objekt wählen. Dies funktioniert in Retexture, Zombies, Animals, Item configuration und Vehicles. Front (Standard), Back, Left, Right oder Perspective wählen; mit der Maus drehen, per Rad zoomen oder Enlarge… öffnen. Gespeicherte Texturen, Masken und Decals werden bei eindeutig verfügbaren lokalen Quelldaten angezeigt. Item configuration zeigt die verknüpfte Gestaltung oder das Originalobjekt, nicht die Steckplatz-Anordnung. Fahrzeuge zeigen eine Entwurfsvorschau; Quellauswahl und gemeinsame UVs beim Export prüfen. Bei fehlenden oder mehrdeutigen Quelldaten erscheint ein Hinweis. Die Vorschau ist schreibgeschützt, ändert weder Editor noch Export und rendert nicht im eingeklappten Zustand. Hover-Miniaturen zeigen die neutrale Modellform nun frontal, nicht in Originalfarben.

**Menu → Help → Diagnostics & Troubleshooting** öffnen. View application log, Open log folder, System information und Previous session information helfen bei Start-, Projekt-, Scan- und Exportproblemen. Unter Logging level stehen Normal, Verbose und Warnings and errors bereit; zur Reproduktion Verbose wählen, danach Normal. Die Protokolle liegen lokal im App-Datenordner Diagnostics (bis zu zehn abgeschlossene Sitzungen, je 2 MiB; laufende Sitzungen bleiben erhalten). Eine unterbrochene Sitzung ist nicht zwingend ein Absturz. Export troubleshooting ZIP erstellt lokal ein Archiv mit Protokollen, Systeminformationen und optional ausgewählten Text-/JSON-Berichten. Die bereinigte Vorschau vor Speichern oder Teilen prüfen; die Bereinigung ist nicht garantiert vollständig. Report an issue on GitHub öffnet die Fehlerseite, lädt nichts automatisch hoch. Keine Spiel- oder Projektdateien, Speicherabbilder oder Telemetrie. Bei Exportfehlern zusätzlich den vorhandenen Exportbericht und Texture_Encoding_Report.txt prüfen.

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
