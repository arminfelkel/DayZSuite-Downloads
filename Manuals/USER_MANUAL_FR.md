# DayZ Suite — Manuel utilisateur

**1.0.0 RC3 (disponible) · Aperçu RC4 · 27 décembre 2026**

RC3 est le téléchargement Windows public actuel. RC4 est en validation, non publié. Les libellés anglais des menus facilitent le repérage dans chaque langue. Les captures sont réelles, certaines antérieures ; les nouveautés RC4 sont décrites sans fausse capture.

## 1. Installation et démarrage

Sous Windows, extrayez tout le ZIP portable x64 dans un dossier accessible en écriture et lancez `Run-DayZSuite.cmd`. Conservez EXE, DLL, plugins Qt, environnement Python et utilitaires ensemble. Ne lancez pas depuis le ZIP. Voir [installation Windows](WINDOWS_USER_GUIDE_FR.md). Sous Linux/Bazzite, compilez les sources correspondantes dans votre distrobox `dayz-dev` ; le ZIP Windows n'est pas une version Linux. N'utilisez que du contenu autorisé.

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

## 9. Aperçu RC4 — pas dans RC3

- Save project conserve l'éditeur ouvert. **Done editing** (barre ou menu des trois ateliers) enregistre/libère les changements valides et ouvre l'assistant. Changer d'atelier, ouvrir l'assistant ou exporter valide auparavant l'édition. Formulaire inachevé, logo non placé, source non résolue ou échec d'écriture bloquent ; Apply/Done ou Back, terminer/annuler placement, résoudre source. Ajouter véhicule autonome à la collection ou enregistrer séparément.
- **G3 :** ouvrez la variante masculine Altitude précise, Model / texture slot → CombatPants couleur, pas Belt. Inspectez masque et Replacement strength. RC4 aligne les alias UV/source vérifiés avec l'export et privilégie pantalon. Si 0 % enregistré et remplacement voulu, mettez 100 %, enregistrez, Done editing. Ne changez pas ceinture/masques. Rouvrez, vérifiez rapport et modèles homme/femme/sol en jeu. 0 % explicite non écrasé.
- Meilleur retour sur la sélection multiple ; orientation RC3, moteur PAA/export inchangés. Windows 57/57 tests natifs ; Linux compilé, 56/57 (un test bouton compact en échec). Tests physiques GUI/GPU et DayZ nécessaires. RC4 non publié.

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

Avec le paquet source autorisé correspondant, configurez C++20, CMake, Ninja, Qt 6 (Widgets, OpenGL, SVG, SQL, Concurrent), OpenCV et Python 3. Depuis le dossier extrait :

```bash
distrobox enter dayz-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF
cmake --build build --target DayZRetextureStudio --parallel 4
./build/DayZRetextureStudio
```

Réduisez le parallélisme sur les petites machines. Le dépôt Windows ne fournit pas d'exécutable Linux. DayZ Suite est un outil communautaire indépendant, non officiel de Bohemia Interactive.
