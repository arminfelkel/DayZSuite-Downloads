# DayZ Suite — Manuel utilisateur

**1.0.0 RC13 · 30 décembre 2026**

RC13 est la dernière version candidate validée en privé pour Windows et Linux ; la vérification visuelle en jeu et la publication restent en attente. RC12 est le dernier paquet public, mais certaines exportations principales peuvent présenter des textures manquantes. Conservez vos projets et réexportez les mods concernés avec RC13 dès sa disponibilité. Les libellés anglais facilitent le repérage. Certaines captures réelles sont issues de versions antérieures avec les mêmes commandes ; les nouveautés sont décrites en texte.

## 1. Installation et démarrage

Sous Windows, extrayez tout le ZIP portable x64 dans un dossier accessible en écriture et lancez `Run-DayZSuite.cmd`. Conservez EXE, DLL, plugins Qt, environnement Python et utilitaires ensemble. Ne lancez pas depuis le ZIP. Voir [installation Windows](WINDOWS_USER_GUIDE_FR.md). Sous Linux, téléchargez l’AppImage native x86_64, autorisez son exécution dans les propriétés puis double-cliquez en mode bureau. Voir [installation Linux](LINUX_USER_GUIDE_FR.md).

**Home** propose trois ateliers, bibliothèque d'actifs à gauche, espace central, propriétés à droite et ressources en bas. Settings règle langue et thème ; glissez les commandes ou utilisez `…` → Customize toolbar. Export Mod reste accessible. Ouvrez/enregistrez le projet depuis la barre.

![Accueil et trois ateliers](screenshots/home-studios.jpg)

## 2. Projet maître et collections

**Collection Wizard → Mod setup → New unified project** : identifiant, nom affiché, auteur, version, description, préfixe de classe, destination et profil de performance. Enregistrez le `.dzcollection` ; Save as crée une copie. Sauvegardez les anciens projets avant conversion.

Dans **Collections** : **Retexture → Zombies → Animals → Item configuration → Vehicles**. Add asset, Import saved collections, Edit in Studio et Configure in Item Studio. Dépliez collection/variante pour sélectionner l'objet. À droite, Equipment/Models, Set settings, Gameplay et Tools selon la catégorie. Clic droit sur l'en-tête : New variant, Rename variant, Duplicate variant ; sur l'objet : Move to new variant / Move to variant. Ctrl/Maj sélectionne plusieurs lignes ; annulation des déplacements/suppressions dans l'assistant courant. Renommer/déplacer conserve les identités ; dupliquer crée de nouvelles variantes. Les groupes d'inventaire organisent des classes, pas des maillages. Vérifiez les dépendances avant suppression.

![Catégories et outils](screenshots/collection-categories.jpg)

![Menu contextuel, capture antérieure](screenshots/variant-context.jpg)

## 3. Retexture, matériaux et masques

**Rescan** indexe les PBO DayZ et Workshop installés ; filtrez source, catégorie, type et capacité. Recherchez fichier, classe, parent ou nom localisé (Assault Backpack / `boulder_m53`). Un résultat ne garantit pas l'export. Choisissez classe/variante source et emplacement couleur exact. Les modèles au sol, masculins et féminins peuvent avoir des atlas différents.

**Artwork / import** importe motif, texture ou aplat ; **Pattern / adjustments** règle retexture intelligente/remplacement, répétition/ajustement, taille, rotation et intensité. **Colour / details / graphics / masks** protège fermetures, ceintures, genouillères, sangles. Vérifiez UV/3D, couleur originale, normal/ambient et sortie. Patterns, Textures, Masks, Decals, Materials et Icons permettent import, dossiers et recherche. Ne modifiez pas les fichiers du jeu.

![Bibliothèque de ressources](screenshots/resource-tabs.jpg)

![Motif et intensité de remplacement sur G3](screenshots/g3-material-adjustments.jpg)

## 4. Décalcomanies et 50 écussons en lot

Ouvrez **Decals / graphics → Edit decal layers…** sur le bon UV. Ajoutez une image transparente, choisissez le calque, placez dans l'UV ou Place on 3D model ; ajustez poignées, coordonnées, taille, rotation, opacité et usure. Flip artwork horizontally/vertically retourne l'image ; Flip UV position X déplace la position. **Fit decal** dans RC3, sous les calques ou menu contextuel, centre et ajuste au canevas en gardant proportions et rotation. Fit artwork concerne l'image de fond. Un écusson carré peut atteindre 100 % ; un logo non circulaire nécessite une marge et éventuellement un fond uni. Transparence = fond visible ; Fit decal ne détecte pas l'îlot UV circulaire. UV partagées/miroir peuvent répéter le logo. Vérifiez les deux côtés, PAA et jeu.

![Contrôles du calque, capture avant Fit decal](screenshots/decal-layer-controls.jpg)

**Remplacement par lot (RC3) :**

1. Préparez un écusson modèle avec un calque nommé, positionné et enregistré dans le set.
2. Collection Wizard → Retexture : clic droit sur le set parent (pas le modèle) → **Duplicate variant…**, ou Tools → Duplicate selected set.
3. Pour le calque, choisissez **Replace logo (multiple variants)**. Keep existing base se verrouille automatiquement ; Replace base from resource library remplace le fond.
4. Choose artwork → Decals → All folders. Ctrl-clic, Maj-clic ou Ctrl+A dans la galerie/filtre actif. Confirmez les images, préfixe facultatif `Patch_`. Une image crée une variante ; les collisions sont ignorées et signalées. Le modèle initial est conservé.
5. Enregistrez. Position, taille, rotation, retournements, autres calques, masques, gameplay et inventaire lié vérifié sont conservés. Un calque nommé d'un set par lot ; contrôlez les formes différentes.

![Sélection multiple des décalcomanies](screenshots/batch-decal-selection.jpg)

## 5. Zombies, animaux et gameplay

Éditez les créatures dans Retexture avec catégorie Infected ou Animals ; gérez-les dans leurs onglets séparés. Move to dedicated creature collection migre les anciens ensembles composés de créatures après vérification du modèle. Gameplay vêtements/équipement règle durabilité, isolation, cargo pris en charge. Les créatures utilisent dégâts, détection/attaque et comportement issus de la classe ; préférences seulement enregistrées non garanties à l'export. Contrôlez classe et paramètres compatibles. PBO par défaut : `zombies.pbo`, `animals.pbo`.

![Réglages de gameplay, Apply to all, capture antérieure](screenshots/gameplay-gear-settings.jpg)

## 6. Item Configuration Studio

Choisissez un hôte vérifié ou Configure in Item Studio sur une apparence enregistrée. Liez la classe générée plutôt qu'une classe inventaire indépendante sauf intention. **Edit slots → New slot / icon** : objet compatible, groupe ou emplacement natif, suffixe, nombre, libellé, icône et emplacement interne. Modifiez dimensions cargo/objet et ordre des slots. Fill missing icons propose des références, conserve les icônes explicites. Apply settings to : élément, retextures liées ou famille vérifiée complète (peut patcher classes originales dans le mod). Item Studio possède les dimensions liées ; préservez les liens. Placement 3D personnalisé = aperçu sans proxy natif vérifié. Terminez par Apply/Done ou Back.

![Créateur d'emplacements et icônes, capture antérieure](screenshots/inventory-slots.jpg)

## 7. Vehicle Paint Studio

Ouvrez le véhicule complet, vérifiez châssis, portes, capot, panneaux, couleur et classes. Source → Resolve source classes / Panel diagnostics ; Surfaces sélectionne une surface peignable, Paint applique couleur/texture, Decals / masks ajoute des calques. Le châssis au-dessus d'une roue accepte un logo si UV et sélection cachée sont modifiables. Protégez vitres, garnitures et feux. Review / export preview compare original, brouillon et résultat vérifié, couverture UV partagée. Résolvez les conflits consciemment ; un PBO peut omettre des retouches non vérifiées. Ajoutez à la collection et enregistrez.

![Véhicule et panneaux, capture antérieure](screenshots/vehicle-source-preview.jpg)

## 8. Export fiable

Dans **Mod setup**, Compatibility — DXT5 et Original resolution sont les valeurs initiales. Auto — DXT1 opaque / DXT5 alpha sélectionne DXT1 si tous les pixels finaux sont opaques. LZO compresse sans perte si plus petit ; Maximum 2048 protège décalcomanies/alpha ; partage de textures identiques uniquement après vérification ; séparation PBO à 1,5 Gio seulement si sûre. Reuse unchanged encoded textures utilise un cache limité sans écarter les vérifications classe/UV/logo. Profil prudent avec peu de RAM ; estimations indicatives.

**Export settings** : classes/types/dépendances, description, détails, collages, sauvegarde, sources PBO, PNG avant encodage, économie, signature et distribution. In-game item names : nom original localisé ou + couleur ; si traduction non résolue, héritage original. Classes courtes facultatives ; changer les identités existantes risque de casser la persistance. Alias PBO sans changement de classes/slots. `vehicle.pbo`, `inventory.pbo`, dossier Extras `ItemConfiguration`.

Enregistrez les modifications et le projet. **Review & export** : vérifiez alertes/dépendances, Export Mod sans confirmations de routine par module. Sous-ensembles vérifiés autorisent omissions signalées, désactivez-les pour un export intégral. Contrôlez `Addons`, `Extras/Validation_Summary.json`, `Release_Manifest.json`, `Export_Report*.txt` et rapports d'échec. ZIP Workshop ne publie pas sur Steam. Testez dans DayZ avec dépendances, sol/porté, dégâts, texte lisible, véhicules, inventaire, icônes, créatures et persistance après redémarrage.

![Options d'export, capture antérieure](screenshots/collection-export-991.jpg)

## 9. Nouveautés RC4

- Save project conserve l'éditeur ouvert. **Done editing** (barre ou menu des trois ateliers) enregistre/libère les changements valides et ouvre l'assistant. Changer d'atelier, ouvrir l'assistant ou exporter valide auparavant l'édition. Formulaire inachevé, logo non placé, source non résolue ou échec d'écriture bloquent ; Apply/Done ou Back, terminer/annuler placement, résoudre source. Ajouter véhicule autonome à la collection ou enregistrer séparément.
- **G3 :** ouvrez la variante masculine Altitude précise, Model / texture slot → CombatPants couleur, pas Belt. Inspectez masque et Replacement strength. RC4 aligne les alias UV/source vérifiés avec l'export et privilégie pantalon. Si 0 % enregistré et remplacement voulu, mettez 100 %, enregistrez, Done editing. Ne changez pas ceinture/masques. Rouvrez, vérifiez rapport et modèles homme/femme/sol en jeu. 0 % explicite non écrasé.
- Sélection multiple améliorée ; orientation des décalcomanies RC3 et moteur PAA/export conservés. Tests natifs Windows et Linux : 57/57 chacun. Des tests physiques GUI/GPU et DayZ restent nécessaires.

### RC5 et RC6 — améliorations du flux de travail

- **Dupliquer les apparences :** Collection Wizard → Collections, clic droit sur une variante → Duplicate variant… (ou Duplicate selected set dans Tools). Retexture, Zombies, Animals et Vehicles permettent de remplacer le motif de base et les décalcomanies nommées. Choisissez plusieurs images de base OU un lot pour une seule couche de décalcomanie, pas les deux. Chaque image produit une variante. Taille, rotation, position UV, retournements, opacité, fusion, masques, gameplay et configuration liée vérifiée sont conservés. Dans Item configuration, utilisez Duplicate inventory configuration… pour l’objet hôte ; modifiez son apparence dans la collection d’apparence.

- **Aperçu des assets :** survolez une ressource dans Asset Library pendant environ une demi-seconde. Un modèle compatible présente une forme 3D neutre (sans couleurs d’origine) ; une image compatible affiche son graphisme original. Les ressources volumineuses, introuvables ou incompatibles peuvent n’afficher que les métadonnées. Settings → Asset hover previews → Off / Small / Medium / Large. L’aperçu ne modifie pas la sélection de l’éditeur, et son cache est limité à la session.

- **Organiser les dossiers :** dans Resource library, glissez un dossier sur un autre dossier de la même catégorie ou sur All folders pour le déplacer à la racine. Sous-dossiers et fichiers suivent, ainsi que favoris et chemins récents. Les collisions de noms, déplacements vers soi-même ou ses descendants et chemins non sûrs sont refusés. L’ordre alphabétique des dossiers frères reste inchangé. Pour déplacer des images entre catégories, utilisez Move to category… .

- **Ancrage :** dans la Resource library flottante, choisissez View → Dock resource library, ou Menu → Workspace → Dock resource library, ou Resource library height → Standard. Un double-clic sur la barre de titre peut aussi fonctionner selon le système de fenêtres. Déplacez les dialogues par leur barre de titre ou en-tête.

- **Couleur et plein écran Linux :** sous Wayland, utilisez Pick colour from workspace… dans le sélecteur de couleur pour prélever un pixel d’une image ou d’une vue 3D de l’application, sans capturer tout le bureau. Utilisez l’action plein écran de la vue et son retour. Ces parcours ont été vérifiés dans l’AppImage réelle sous X11 et Wayland. 64 tests natifs et 173 tests Python (RC11) ont réussi sur chaque plateforme ; validation matérielle et en jeu encore nécessaire.



### RC7 — espace de travail plus rapide et exportations vérifiables

- **Aperçu au survol :** Settings → Asset hover previews → Small (160 px), Medium (256 px), Large (320 px) ou Off. La miniature est ajustée à la géométrie visible et les détails apparaissent à droite. Le modèle neutre ne montre pas les couleurs d’origine ; les ressources non prises en charge peuvent n’afficher que les métadonnées.

- **Ressources adaptatives :** Settings → Performance profile → Automatic (hardware-aware). Les nouvelles installations utilisent Automatic ; les profils explicites existants sont conservés. Sur les machines adaptées, jusqu’à 16 tâches d’aperçu et un budget de cache UI de 2 Gio sont disponibles. La mémoire disponible est vérifiée régulièrement hors des opérations de collection. Lightweight, Balanced et High quality restent disponibles. Ce sont des limites, pas des allocations imposées ; les limites GPU sont distinctes. Les réglages d’exportation enregistrés restent inchangés.

- **Barre d’outils :** faites glisser une commande dans la rangée supérieure ou depuis … / More tools. Déposez-la sur More tools pour réduire sa priorité. Les commandes suivantes passent dans le menu si la place manque ; Export Mod reste fixe et l’ordre est mémorisé. Customize toolbar… est une autre méthode.

- **Vérifier l’encodage :** Collection Wizard → Mod setup → Texture encoding : Auto utilise DXT1 pour les textures entièrement opaques et DXT5 pour l’alpha ; Compatibility utilise DXT5. LZO facultatif compresse les mipmaps sans perte uniquement si leur taille diminue. Texture resolution → 2048 limite les textures couleur opaques éligibles ; les atlas avec décalques, alpha ou matériaux de véhicules liés restent protégés. Original resolution ne réduit pas la taille. Enregistrez avant l’exportation. Extras/Texture_Encoding_Report.txt indique les formats, dimensions, tailles stockées et mipmaps compressés des PBO/PAA finaux. L’estimation ne garantit pas la taille totale. Consultez le rapport d’exportation pour les raisons de conservation de résolution et testez dans DayZ.

RC11 a réussi 64 tests natifs, 173 Python et 5 de l’assistant PBO par plateforme, les tests d’interface AppImage sous X11/Wayland et l’audit de l’environnement Windows portable. Les essais sur bureau/GPU réel et dans DayZ restent nécessaires.

Les deux paquets incluent les manuels RC11 complets dans Manuals ; un ZIP séparé est aussi disponible sur la page de version.


## 10. Référence et dépannage

### Textures et matériaux

Comparez Source et Output dans les vues UV et 3D. Les références Normal/Ambient, l'éclairage et le nettoyage des triangles auxiliaires servent à la prévisualisation, sans modifier le modèle installé. Vérifiez la classe source, la sélection cachée, les dimensions de l'atlas, le réglage du canal et le masque. Si un T-shirt est correct porté mais pas en inventaire ou au sol, comparez les canaux de couleur des modèles au sol, masculin et féminin, ainsi que les hiddenSelectionsTextures exportées. Ne copiez pas aveuglément entre atlas UV différents. Si la correspondance est ambiguë (Dingo Desert, par exemple), résolvez les classes du mod installé sans deviner la sélection ni remplacer le verre. Si seule la ceinture change, contrôlez le canal CombatPants.

![Réglages du motif, capture antérieure](screenshots/texture-adjustments.jpg)

![Détails et masques, capture antérieure](screenshots/texture-details.jpg)

### Décalcomanies

Distinguez le retournement de l'image et celui de sa position UV. Comparez l'orientation enregistrée, le PNG avant PAA, la texture encodée et la surface en jeu. Une île UV partagée peut répéter ou refléter le dessin ; il faut une couverture UV distincte pour une pose indépendante. En cas de conflit, examinez l'atlas partagé dans Vehicle Studio ; n'acceptez un dessin commun que si la répétition est voulue. Ne masquez pas les erreurs en supprimant les rapports. Si le motif tient sur la toile mais dépasse l'écusson, réduisez sa taille ou recentrez-le ; la transparence laisse apparaître le fond.

### Inventaire et grands projets

Un hôte reçoit un objet compatible. Un emplacement natif est défini par CfgSlots ; un dédié a un nom unique. Un objet par emplacement interne ; évitez les suffixes en double. Pour les trousses, utilisez des groupes vérifiés de comprimés, stylos injecteurs, perfusions et bandages ; pour les boîtes, du matériel de réparation. Choisissez des icônes vérifiées. Réappliquez les réglages aux membres de la famille si nécessaire ; une famille entière peut inclure les couleurs originales dans le mod généré. Résolvez la règle d'inventaire avant de supprimer une apparence liée. Sauvegardez .dzcollection, .dzitems et .dzvehiclecollection. Pour des milliers d'entrées, utilisez filtres, profil mémoire prudent, cache limité et espace libre ; rescanner après une mise à jour Workshop. Les performances dépendent du matériel, des textures et des sources.

### Contrôle avant diffusion

Comparez collage et photos à la sortie encodée. Vérifiez classes, dépendances, types, masques, UV, icônes manquantes et signature. Un sous-ensemble vérifié n'est pas un mod complet. Signez localement avec des outils fiables si nécessaire, sans partager de clés privées. Testez avec les dépendances dans DayZ : RPT, objets au sol/en inventaire/portés, dégâts, accessoires, animaux, infectés, panneaux de véhicules, persistance et économie. Gardez la dernière version testée.

![Contrôle de collection, capture antérieure](screenshots/collection-preview-993.jpg)

### Linux / Bazzite

L’AppImage native est recommandée sous Linux. Voir [installation Linux](LINUX_USER_GUIDE_FR.md) pour le démarrage, le contrôle d’intégrité et le dépannage. Aucune compilation nécessaire.


## RC8 — Aperçu de collection et diagnostic

Dans Collection Wizard → Collections, dépliez **Preview** dans Collection Wizard Tools à droite et sélectionnez un objet enregistré. Disponible dans Retexture, Zombies, Animals, Item configuration et Vehicles. Choisissez Front (par défaut), Back, Left, Right ou Perspective ; faites glisser pour tourner, utilisez la molette pour zoomer ou Enlarge… pour agrandir. Les textures, masques et décalcomanies enregistrés s’affichent si les sources locales sont vérifiées. Item configuration montre l’apparence liée ou l’objet d’origine, pas les emplacements. Les véhicules affichent un brouillon : vérifiez les sources et UV partagées à l’export. Une source manquante ou ambiguë produit un message. L’aperçu est en lecture seule, ne modifie ni éditeur ni export et ne réalise aucun rendu lorsqu’il est replié. Les miniatures au survol montrent désormais la géométrie neutre de face, sans couleurs d’origine.

Ouvrez **Menu → Help → Diagnostics & Troubleshooting**. View application log, Open log folder, System information et Previous session information facilitent le diagnostic du démarrage, des projets, de l’indexation et de l’export. Logging level propose Normal, Verbose et Warnings and errors ; utilisez Verbose pour reproduire le problème, puis revenez à Normal. Les journaux sont locaux, dans Diagnostics (jusqu’à dix sessions fermées récentes, 2 Mio chacune ; les sessions actives sont conservées). Une session interrompue n’est pas forcément un plantage. Export troubleshooting ZIP crée une archive locale des journaux, du système et éventuellement des rapports texte/JSON choisis. Vérifiez l’aperçu expurgé avant d’enregistrer ou partager : le masquage n’est pas infaillible. Report an issue on GitHub ouvre la page des incidents sans téléversement automatique. Aucun fichier du jeu ou projet, vidage mémoire ni télémétrie. Pour l’export, consultez aussi le rapport existant et Texture_Encoding_Report.txt.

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
