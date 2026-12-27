# DayZ Suite — Benutzerhandbuch

**1.0.0 RC3 (verfügbar) · RC4-Vorschau · 27. Dezember 2026**

RC3 ist der aktuelle öffentliche Windows-Download. RC4 wird noch geprüft und ist nicht veröffentlicht. Englische Menübezeichnungen erleichtern die Orientierung in jeder Sprache. Die echten Screenshots stammen zum Teil aus früheren Builds mit weiterhin relevanten Bedienelementen; neue RC4-Funktionen werden im Text erläutert.

## 1. Installation und Start

Unter Windows das vollständige portable x64-Archiv in einen beschreibbaren Ordner entpacken und `Run-DayZSuite.cmd` starten. EXE, DLLs, Qt-Plug-ins, Python-Laufzeit und Hilfsprogramme zusammenlassen. Nicht direkt aus dem ZIP starten. Siehe [Windows-Installation](WINDOWS_USER_GUIDE_DE.md). Unter Linux/Bazzite die passende Quellversion in der eingerichteten `dayz-dev`-Distrobox kompilieren; das Windows-ZIP ist kein Linux-Build. Nur zur Bearbeitung freigegebene Spiel- und Mod-Ressourcen verwenden.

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

## 9. RC4-Vorschau — noch nicht im RC3-Download

- Save project speichert geprüfte Änderungen bei offenem Editor. **Done editing** (Werkzeugleiste/Hauptmenü aller drei Studios) speichert gültige Änderungen, gibt das Objekt frei und öffnet den Wizard. Studiowechsel, Wizard und Export übernehmen gültige Sammlungsänderungen zuvor automatisch. Unfertige Inventarformulare, unplatzierte Decals, ungelöste Quellen und Schreibfehler blockieren weiterhin. Apply/Done oder Back nutzen, Platzierung abschließen/abbrechen, Quelle prüfen. Eigenständige Fahrzeugentwürfe hinzufügen oder separat speichern.
- **G3 CombatPants:** die genaue männliche Altitude-G3-Variante öffnen, Model / texture slot → CombatPants-Farbslot statt Belt wählen. Replacement strength und Maske prüfen. RC4 gleicht verifizierte Quell-/UV-Aliasse zwischen Editor und Export ab und priorisiert CombatPants. Falls zuvor explizit 0 % gespeichert: bei gewünschtem Ersatz auf 100 % setzen, speichern, Done editing. Gürtel und Masken nicht verändern. Erneut öffnen, Report sowie Boden-/Frauen-/Männermodelle und Spiel prüfen. Gespeicherte 0 % werden nicht automatisch überschrieben.
- Verbesserte Mehrfachauswahl-Rückmeldung. RC3-Decal-Orientierung und PAA-/Exportkern bleiben erhalten. RC4: Windows 57/57 native Tests, Linux Build und 56/57 Tests; ein Kompaktbutton-Test offen. Physische GUI/GPU- und DayZ-Prüfung ausstehend; RC4 nicht veröffentlicht.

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

Mit dem passenden autorisierten Quellpaket in einer Umgebung mit C++20, CMake, Ninja, Qt 6 (Widgets, OpenGL, SVG, SQL, Concurrent), OpenCV und Python 3 aus dem entpackten Verzeichnis starten:

```bash
distrobox enter dayz-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF
cmake --build build --target DayZRetextureStudio --parallel 4
./build/DayZRetextureStudio
```

Auf kleinen Systemen Parallelität reduzieren. Das Windows-Download-Repository enthält keine Linux-Anwendung. DayZ Suite ist ein unabhängiges Community-Werkzeug, kein offizielles Produkt von Bohemia Interactive.
