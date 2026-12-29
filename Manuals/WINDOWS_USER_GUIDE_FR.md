# DayZ Suite — Installation Windows

**1.0.0 RC9 · 29 décembre 2026**

RC9 est la version portable Windows x64 actuelle.

- [RC9 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc9)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256)

1. Téléchargez le ZIP complet et la somme de contrôle depuis la page de version. Comparez SHA-256 dans PowerShell avec DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256. En cas de différence, retéléchargez.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc9-Windows-x64.zip
   ```

2. Extrayez tous les fichiers dans un dossier accessible en écriture, par exemple Documents\DayZSuite-RC9. Lancez Run-DayZSuite.cmd dans ce dossier, pas dans le ZIP. Conservez EXE, DLL, plugins Qt, Python et utilitaires ensemble. Ni installateur ni droits administrateur ne sont normalement nécessaires. N’écrasez pas vos projets.
3. En cas d’échec, vérifiez extraction, espace libre, quarantaine de sécurité et diagnostic de lancement. Ne désactivez pas les protections ; confirmez la provenance officielle. Analysez les contenus DayZ et Workshop installés. Sauvegardez vos projets, testez le mod et gardez les rapports. La validation GUI/GPU sur Windows physique et dans DayZ reste nécessaire.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manuel](USER_MANUAL_FR.md)

Les deux paquets incluent les manuels RC9 complets dans Manuals ; un ZIP séparé est aussi disponible sur la page de version.


RC9 a réussi 62 tests natifs, 164 Python et 5 de l’assistant PBO par plateforme, les tests d’interface AppImage sous X11/Wayland et l’audit de l’environnement Windows portable. Les essais sur bureau/GPU réel et dans DayZ restent nécessaires.


Si l’application démarre, utilisez Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Vérifiez l’aperçu local expurgé avant partage. Sinon, conservez l’erreur du terminal/lanceur et le journal précédent disponible ; les échecs très précoces peuvent ne pas être enregistrés.

## RC9 — Aperçu, récupération et espace de travail

- Dans **Collection Wizard → Collections → Collection tools → Preview**, sélectionnez un objet enregistré. **Retry** relance un aperçu échoué. Taille et angle sont mémorisés ; replier ou changer d’objet annule les tâches obsolètes. L’AppImage inclut désormais le moteur offscreen.
- **Menu → Recover autosaved project…** ouvre une copie locale distincte. Environ toutes les 90 secondes, les révisions de modules enregistrées et métadonnées confirmées du wizard admissibles sont sauvegardées. L’original n’est pas écrasé et les brouillons non enregistrés ne sont pas validés automatiquement. Utilisez **Save As** après récupération. L’option se règle dans Settings.
- Dans l’arbre, clic droit **Undo collection change** / **Redo collection change** (Ctrl+Z et raccourci standard de rétablissement). Les révisions modifiées ou manquantes bloquent une restauration risquée.
- Dans Asset Library, **All assets**, **Favourites**, **Recently used** filtrent les éléments. Étoile/menu contextuel pour les favoris et la copie du nom.
- **Workspace → Remember current workspace layout** mémorise la disposition. Les dialogues courants mémorisent taille et position. **Menu → Keyboard shortcuts…** affiche les raccourcis.
- **Settings → Resource usage…** affiche CPU logiques, RAM disponible et utilisation du cache. **Clear temporary preview caches** efface uniquement les données temporaires d’aperçu/analyse, pas les projets ni exports.
- Le résumé d’export affiche le nombre réel de PBO et leur taille totale en Mio. Les moteurs de décalcomanie et d’export restent inchangés.

