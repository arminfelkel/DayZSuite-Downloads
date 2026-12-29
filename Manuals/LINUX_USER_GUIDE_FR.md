# DayZ Suite — Installation Linux

**1.0.0 RC9 · 29 décembre 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256)

Téléchargez l’AppImage dans un dossier accessible en écriture. Dans le gestionnaire de fichiers, ouvrez Propriétés → Permissions, autorisez l’exécution comme programme puis double-cliquez en mode bureau. Ni compilation ni Wine nécessaires. Le lanceur privilégie un compositeur Wayland actif, utilise XCB/XWayland en repli si DISPLAY existe et respecte le réglage explicite de QT_QPA_PLATFORM. En cas d’échec, lancez depuis un terminal pour obtenir les diagnostics ; essayez `QT_QPA_PLATFORM=xcb` ou `QT_QPA_PLATFORM=wayland`. Si FUSE ne fonctionne pas, essayez l’extraction. Base Ubuntu 24.04 ; Bazzite, SteamOS et autres distributions sont des cibles non certifiées. Sauvegardez vos projets, analysez uniquement les ressources locales DayZ/Workshop autorisées et testez les exports en jeu.

```bash
sha256sum -c DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manual](USER_MANUAL_FR.md)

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

