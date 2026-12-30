# DayZ Suite — Installation Windows

**1.0.0 RC13 · 30 décembre 2026**

RC13 est la dernière version candidate validée en privé pour Windows et Linux ; la vérification visuelle en jeu et la publication restent en attente. RC12 est le dernier paquet public, mais certaines exportations principales peuvent présenter des textures manquantes. Conservez vos projets et réexportez les mods concernés avec RC13 dès sa disponibilité.

- [RC12 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc12)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Windows-x64.zip.sha256)

1. Téléchargez le ZIP complet et la somme de contrôle depuis la page de version. Comparez SHA-256 dans PowerShell avec DayZSuite-1.0.0-rc12-Windows-x64.zip.sha256. En cas de différence, retéléchargez.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc12-Windows-x64.zip
   ```

2. Extrayez tous les fichiers dans un dossier accessible en écriture, par exemple Documents\DayZSuite-RC13. Lancez Run-DayZSuite.cmd dans ce dossier, pas dans le ZIP. Conservez EXE, DLL, plugins Qt, Python et utilitaires ensemble. Ni installateur ni droits administrateur ne sont normalement nécessaires. N’écrasez pas vos projets.
3. En cas d’échec, vérifiez extraction, espace libre, quarantaine de sécurité et diagnostic de lancement. Ne désactivez pas les protections ; confirmez la provenance officielle. Analysez les contenus DayZ et Workshop installés. Sauvegardez vos projets, testez le mod et gardez les rapports. La validation GUI/GPU sur Windows physique et dans DayZ reste nécessaire.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_FR.md) · [Manuel](USER_MANUAL_FR.md)

Les paquets privés de test RC13 incluent les consignes de réparation. Les paquets publics RC12 et leur ZIP de manuels restent historiques ; les guides en ligne décrivent RC13. Jusqu’à sa publication, les liens et commandes utilisent les noms publics de RC12. Pour tester RC13 en privé, utilisez ses noms de fichiers réels.


RC13 a réussi 64 tests natifs, 179 Python et 5 de l’assistant PBO par plateforme, les tests d’interface AppImage sous X11/Wayland et l’audit de l’environnement Windows portable. Les essais sur bureau/GPU réel et dans DayZ restent nécessaires.


Si l’application démarre, utilisez Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Vérifiez l’aperçu local expurgé avant partage. Sinon, conservez l’erreur du terminal/lanceur et le journal précédent disponible ; les échecs très précoces peuvent ne pas être enregistrés.

## RC9 — Aperçu, récupération et espace de travail

- Dans **Collection Wizard → Collections → Collection tools → Preview**, sélectionnez un objet enregistré. **Retry** relance un aperçu échoué. Taille et angle sont mémorisés ; replier ou changer d’objet annule les tâches obsolètes. L’AppImage inclut désormais le moteur offscreen.
- **Menu → Recover autosaved project…** ouvre une copie locale distincte. Environ toutes les 90 secondes, les révisions de modules enregistrées et métadonnées confirmées du wizard admissibles sont sauvegardées. L’original n’est pas écrasé et les brouillons non enregistrés ne sont pas validés automatiquement. Utilisez **Save As** après récupération. L’option se règle dans Settings.
- Dans l’arbre, clic droit **Undo collection change** / **Redo collection change** (Ctrl+Z et raccourci standard de rétablissement). Les révisions modifiées ou manquantes bloquent une restauration risquée.
- Dans Asset Library, **All assets**, **Favourites**, **Recently used** filtrent les éléments. Étoile/menu contextuel pour les favoris et la copie du nom.
- **Workspace → Remember current workspace layout** mémorise la disposition. Les dialogues courants mémorisent taille et position. **Menu → Keyboard shortcuts…** affiche les raccourcis.
- **Settings → Resource usage…** affiche CPU logiques, RAM disponible et utilisation du cache. **Clear temporary preview caches** efface uniquement les données temporaires d’aperçu/analyse, pas les projets ni exports.
- Le résumé d’export affiche le nombre réel de PBO et leur taille totale en Mio. Les moteurs de décalcomanie et d’export restent inchangés.

## RC10–RC11 — Inventaire, sélection de couleur et stockage

- **Liens d’inventaire :** L’export principal répare un nom de classe lié obsolète uniquement si une apparence empaquetée unique correspond à la collection, variante, source installée, classe de base et famille de modèles. Les correspondances absentes ou ambiguës bloquent l’export. Les réglages de famille s’appliquent aux futures apparences vérifiées.
- **Ordre des emplacements :** Dans Item Studio, choisir **Proposed inventory**, puis glisser un emplacement sur un autre ou utiliser **Move slot up / Move slot down**. Le Slot Designer permet également de les déplacer. L’inventaire original est en lecture seule. Enregistrer le projet ; utiliser **Apply all inventory settings to family** pour les variantes liées. Emplacements, compatibilité, icônes et dimensions restent intacts. L’ordre est écrit dans la configuration exportée ; vérifier l’affichage dans DayZ sur un serveur de test.
- **Sélecteur de couleur :** Choisir **3D preview** si disponible, ou **Workspace / Current dialog**. Molette ou +/− pour zoomer jusqu’à 1600 %, glisser avec le bouton droit ou central pour déplacer, **Fit preview** pour réinitialiser. Cliquer pour échantillonner le pixel rendu d’origine. Le nuancier et le code HEX suivent le curseur. Échap annule. Les pixels de texture ne sont pas modifiés.
- **Stockage :** Dans Collection Wizard → Mod setup, choisir **Optimize texture storage (protect decals)** pour Auto DXT1/DXT5, LZO sans perte, limite 2048 pour les textures couleur opaques éligibles et partage des textures identiques octet par octet. Aucun changement automatique des projets existants. Les decals visibles, alpha et atlas de véhicules liés aux matériaux gardent leur résolution ; le cache accélère seulement l’export. La division des PBO change la structure, pas la compression. Enregistrer et exporter vers un nouveau dossier. La taille indicative ne prédit pas le PBO final. **Extras/Texture_Encoding_Report.txt** indique réglages, formats, dimensions, mipmaps compressés et octets réels. Comparer deux exports du même projet.
- Sauvegarder avant mise à jour. Les anciennes versions peuvent ne pas reconnaître le nouvel ordre. Composition des decals, orientation, masques et protections d’encodage restent inchangés.

## RC12 — Noms PBO automatiques

Retexture, Zombies et Animals : le nom de la collection détermine le fichier PBO (RC_SpecialItems_Gear → rc_specialitems_gear.pbo). Dans Export settings, Rename PBO permet de le remplacer et Reset filename rétablit le nom automatique. Les valeurs par défaut inventory.pbo et vehicle.pbo restent inchangées. L’export principal attribue des identifiants internes uniques selon les identifiants du mod et du module. Les classes publiques, identifiants de slots et octets des textures sont conservés ; les dépendances et chemins internes sont adaptés. Ouvrez et enregistrez le projet, exportez dans un nouveau dossier, signez les PBO et remplacez les anciens sur serveur et client. Conservez l’identifiant principal et actualisez les dépendances externes anciennes.

## RC13 — Couleurs et décalcomanies absentes après export

RC13 rétablit les séparateurs de chemins natifs des textures et matériaux dans les PBO finaux, y compris les textures partagées ou réparties. Les créations enregistrées, classes, identifiants internes et positions des décalcomanies restent inchangés. Sauvegardez, ouvrez et enregistrez le projet, exportez vers un dossier vide, signez les PBO si nécessaire et remplacez les anciens fichiers côté serveur et client. Faites apparaître un nouvel objet et vérifiez son aspect dans l'inventaire, porté et dans le monde. Si des textures manquent, fournissez le PBO final et le RPT du client.
