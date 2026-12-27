# DayZ Suite — Manual de usuario

**1.0.0 RC3 (disponible) · Avance de RC4 · 27 de diciembre de 2026**

RC3 es la descarga pública de Windows; RC4 aún está en validación. Se conservan las etiquetas inglesas de los controles para identificarlos en cualquier idioma. Las capturas son reales, algunas de versiones anteriores; las novedades exclusivas de RC4 se describen en texto.

## 1. Instalación e inicio

En Windows, extraiga el ZIP portátil x64 completo en una carpeta con permiso de escritura y ejecute `Run-DayZSuite.cmd`. Mantenga juntos EXE, DLL, complementos Qt, Python y herramientas auxiliares. No ejecute desde dentro del ZIP. Consulte [instalación de Windows](WINDOWS_USER_GUIDE_ES.md). En Linux/Bazzite compile las fuentes correspondientes en su distrobox `dayz-dev`; el ZIP de Windows no es una compilación Linux. Use solo recursos autorizados.

**Home** presenta tres estudios con biblioteca de activos a la izquierda, espacio central, propiedades a la derecha y biblioteca de recursos abajo. En Settings cambie idioma y tema; arrastre comandos o use `…` → Customize toolbar. Export Mod permanece accesible. Abra y guarde proyectos desde la barra.

![Inicio con tres estudios](screenshots/home-studios.jpg)

## 2. Proyecto maestro y colecciones

**Collection Wizard → Mod setup → New unified project**: indique identificador, nombre visible, autor, versión, descripción, prefijo de clase, destino y perfil de rendimiento. Guarde `.dzcollection`; Save as permite crear una copia. Conserve una copia de proyectos anteriores.

En **Collections**: **Retexture → Zombies → Animals → Item configuration → Vehicles**. Use Add asset, Import saved collections, Edit in Studio y Configure in Item Studio. Expanda colección y variante para seleccionar el objeto. A la derecha: Equipment/Models, Set settings, Gameplay y Tools según la categoría. Clic derecho en el encabezado de variante: New variant, Rename variant, Duplicate variant; en un objeto: Move to new variant / Move to variant. Ctrl/Mayús selecciona varios; deshaga movimientos/eliminaciones en el asistente actual. Renombrar/mover conserva identidades; duplicar crea variantes nuevas. Los grupos de inventario organizan clases, no duplican mallas. Revise dependencias antes de eliminar.

![Categorías y herramientas](screenshots/collection-categories.jpg)

![Menú contextual de variante, captura anterior](screenshots/variant-context.jpg)

## 3. Retextura, materiales y máscaras

**Rescan** indexa PBO de DayZ y Workshop instalados. Filtre fuente, categoría, tipo y capacidad; busque archivo, clase, clase padre o nombre localizado (Assault Backpack / `boulder_m53`). Un resultado no garantiza exportación. Seleccione la clase/variante original y la ranura de color editable exacta. Los modelos de suelo, hombre y mujer pueden tener atlas distintos.

**Artwork / import** importa patrón, textura o color; **Pattern / adjustments** controla retextura inteligente, sustitución, mosaico/ajuste, escala, rotación e intensidad. **Colour / details / graphics / masks** protege cremalleras, cinturones, rodilleras y correas. Revise UV, 3D, color original, mapas normal/ambiental y resultado. Patterns, Textures, Masks, Decals, Materials e Icons permiten importar, ordenar en carpetas y buscar. No altere los originales instalados.

![Biblioteca de recursos](screenshots/resource-tabs.jpg)

![Patrón e intensidad de sustitución en G3](screenshots/g3-material-adjustments.jpg)

## 4. Calcomanías y 50 parches en lote

Abra **Decals / graphics → Edit decal layers…** en la ranura UV correcta. Añada imagen transparente, seleccione capa, ubíquela en UV o Place on 3D model; ajuste asas, coordenadas, tamaño, rotación, opacidad y desgaste. Flip artwork horizontally/vertically invierte la imagen; Flip UV position X desplaza la posición. **Fit decal** en RC3, debajo de capas o menú contextual, centra y ajusta al lienzo conservando proporción y rotación. Fit artwork cambia el arte de base. Un parche cuadrado sobre lienzo cuadrado puede ocupar 100 %; un logotipo no circular necesita margen y quizá color base uniforme. La transparencia revela la base; Fit decal no detecta la isla UV circular. UV compartidas pueden repetir/reflejar arte. Revise ambos lados, PAA y juego.

![Controles de capa, captura anterior a Fit decal](screenshots/decal-layer-controls.jpg)

**Reemplazo masivo (RC3):**

1. Cree y guarde un parche plantilla con una capa nombrada y bien situada.
2. Collection Wizard → Retexture: clic derecho en la variante padre (no modelo) → **Duplicate variant…** o Tools → Duplicate selected set.
3. En la capa elija **Replace logo (multiple variants)**. Keep existing base se fija automáticamente; Replace base from resource library cambia la base, no múltiples calcomanías.
4. Choose artwork → Decals → All folders. Ctrl-clic, Mayús-clic o Ctrl+A en la galería/filtro actual. Confirme imágenes y prefijo opcional `Patch_`. Una imagen crea una variante. Se omiten y notifican nombres en conflicto; la plantilla no cambia.
5. Guarde. Se mantienen posición, tamaño, rotación, inversiones, otras capas, máscaras, jugabilidad y reglas de inventario vinculadas verificadas. Solo una capa nombrada de una plantilla por lote. Revise formas diferentes.

![Selección múltiple de calcomanías](screenshots/batch-decal-selection.jpg)

## 5. Zombis, animales y jugabilidad

Edite criaturas en Retexture con categoría Infected o Animals, pero gestione en su sección propia del asistente. Move to dedicated creature collection mueve conjuntos antiguos solo tras verificar tipo de modelo. Gameplay de ropa/equipo permite durabilidad, aislamiento y carga admitidos. Criaturas tienen parámetros de daño, detección/ataque y comportamiento derivados de la clase; preferencias solo guardadas no se exportan necesariamente. Compruebe clase y valores compatibles. PBO predeterminados: `zombies.pbo`, `animals.pbo`.

![Valores de equipo y Apply to all, captura anterior](screenshots/gameplay-gear-settings.jpg)

## 6. Item Configuration Studio

Seleccione anfitrión verificado o vincule apariencia guardada con Configure in Item Studio, sin crear otra clase de inventario salvo intención expresa. **Edit slots → New slot / icon**: artículo, grupo o ranura nativa, sufijo, número, etiqueta, icono y ranura interna. Edite dimensiones de carga/objeto y reordene/modifique slots. Fill missing icons propone referencias y conserva iconos explícitos. Apply settings to: objeto, retexturas vinculadas o familia verificada completa (puede modificar clases originales en el mod generado). Item Studio controla cargo vinculado; conserve vínculos. Posiciones 3D personalizadas son solo vista previa sin proxy nativo verificado. Termine el formulario con Apply/Done o Back.

![Diseñador de ranuras e iconos, captura anterior](screenshots/inventory-slots.jpg)

## 7. Vehicle Paint Studio

Abra vehículo completo y verifique chasis, puertas, capó, paneles, color y clases. Source → Resolve source classes / Panel diagnostics; Surfaces para selección pintable, Paint para color, Decals / masks para capas. El chasis sobre una rueda admite logos si UV y selección oculta son editables. Proteja cristal, luces y molduras. Review / export preview compara original, borrador y resultado verificado con cobertura UV compartida. Resuelva conflictos conscientemente; un PBO correcto puede omitir capas no verificadas. Añada a colección y guarde.

![Vehículo y paneles, captura anterior](screenshots/vehicle-source-preview.jpg)

## 8. Exportación segura

En **Mod setup**, Compatibility — DXT5 y Original resolution son valores iniciales; Auto — DXT1 opaque / DXT5 alpha usa DXT1 solo en píxeles completamente opacos. LZO comprime sin pérdida si reduce tamaño; Maximum 2048 protege decals y alfa; comparta texturas idénticas solo cuando verificadas; división PBO de 1,5 GiB solo segura. Reuse unchanged encoded textures usa caché limitada sin omitir validación de clases, UV o decals. Perfil conservador si poca RAM; estimaciones orientativas.

**Export settings**: clases/types/dependencias, descripción, detalles, collages, copia de seguridad, fuentes PBO, PNG previo, economía, firma y entrega. In-game item names: nombre original localizado o más color de variante; claves sin resolver heredan original. Clases cortas opcionales; cambiar IDs existentes afecta persistencia. Alias PBO no cambian clases/slots. `vehicle.pbo`, `inventory.pbo`, carpeta extra `ItemConfiguration`.

Guarde ediciones y proyecto. En **Review & export** revise avisos y dependencias; Export Mod sin confirmaciones rutinarias por módulo. Subconjuntos verificados permiten omisiones documentadas; desactive para exigir todo. Revise `Addons`, `Extras/Validation_Summary.json`, `Release_Manifest.json`, `Export_Report*.txt` y errores. ZIP Workshop no publica a Steam. Pruebe dependencias, modelos suelo/vestidos, daño, texto, vehículos, inventario, iconos, criaturas y persistencia en DayZ.

![Opciones de exportación, captura anterior](screenshots/collection-export-991.jpg)

## 9. Avance RC4 — no incluido en RC3

- Save project guarda cambios válidos y mantiene el editor. **Done editing**, barra o menú principal de los tres estudios, guarda/libera el objeto y abre el asistente. Cambiar estudio, abrir asistente o exportar confirma ediciones válidas antes de liberar. Formularios incompletos, decals sin ubicación, fuentes ambiguas y fallos de escritura bloquean; use Apply/Done o Back, finalice/cancele colocación, resuelva fuente. Añada diseño de vehículo independiente a colección o guárdelo aparte.
- **G3:** abra variante masculina Altitude, Model / texture slot → color CombatPants, no Belt. Compruebe máscara y Replacement strength. RC4 iguala alias UV/fuente verificados con exportación y prioriza pantalón. Si 0 % estaba guardado y desea reemplazo, ajuste 100 %, guarde, Done editing. No cambie cinturón ni máscaras. Reabra; verifique informe, modelos hombre/mujer/suelo y juego. No se sobrescribe un 0 % explícito.
- Retroalimentación de multiselección mejorada; orientación de RC3 y motor PAA/exportación sin cambios. Windows 57/57 pruebas nativas; Linux compilado, 56/57, queda una prueba de botón compacto. Faltan pruebas físicas GUI/GPU y DayZ. RC4 no publicado.

## 10. Referencia y solución de problemas

### Texturas y materiales

Compara Source y Output en las vistas UV y 3D. Las referencias Normal/Ambient, la iluminación y la limpieza de triángulos auxiliares solo afectan a la vista previa; no cambian el modelo instalado. Comprueba clase original, selección oculta, tamaño del atlas, ajustes de ranura y máscara. Si una camiseta se ve bien puesta pero no en el inventario o suelo, compara las ranuras de color de los modelos de suelo, masculino y femenino y los hiddenSelectionsTextures exportados. No copies atlas entre UV distintos sin verificar. Si la asignación es ambigua (p. ej., Dingo Desert), resuelve las clases del mod instalado; no supongas una selección ni sustituyas cristal. Si solo cambia el cinturón, revisa la ranura CombatPants.

![Controles de patrón, captura anterior](screenshots/texture-adjustments.jpg)

![Controles de detalle y máscaras, captura anterior](screenshots/texture-details.jpg)

### Calcomanías

Distingue invertir el dibujo de invertir su posición UV. Compara orientación guardada, PNG previo al PAA, textura codificada y superficie real del juego. Una isla UV compartida puede repetir o reflejar el dibujo; requiere UV distintos para colocación independiente. Ante conflictos, revisa el atlas compartido en Vehicle Studio; acepta un diseño común solo si deseas la repetición. No ocultes errores eliminando informes. Si el dibujo cabe en el lienzo pero no en el parche, reduce tamaño o ajusta centro; la transparencia deja visible el fondo.

### Inventario y proyectos grandes

El anfitrión recibe objetos compatibles. Una ranura nativa procede de CfgSlots; una dedicada recibe un nombre único. Cada ranura interna acepta un objeto; evita sufijos duplicados. Para botiquines, usa grupos verificados de pastillas, inyectores, bolsas IV y vendas; para cajas, útiles de reparación. Usa iconos verificados. Si difieren miembros de la familia, vuelve a aplicar los ajustes deseados; toda la familia puede incluir los colores originales en el mod generado. Resuelve la regla de inventario antes de eliminar una apariencia vinculada. Conserva copias de .dzcollection, .dzitems y .dzvehiclecollection. Con miles de entradas usa filtros, perfil de memoria conservador, caché limitada y espacio libre; vuelve a escanear tras actualizar Workshop. El rendimiento depende del equipo, texturas y datos.

### Comprobación de lanzamiento

Contrasta collage y fotos con la salida codificada. Revisa clases, dependencias, tipos, máscaras, UV, iconos ausentes y estado de firma. Un subconjunto verificado no es un mod completo. Firma localmente con herramientas fiables si hace falta, sin compartir claves privadas. Prueba DayZ con dependencias, registros RPT, objetos en suelo/inventario/puestos, daños, accesorios, animales, infectados, paneles de vehículos, persistencia al reiniciar y economía. Conserva la última versión probada.

![Revisión de colección, captura anterior](screenshots/collection-preview-993.jpg)

### Linux / Bazzite

Con el paquete de código fuente autorizado correspondiente, configura C++20, CMake, Ninja, Qt 6 (Widgets, OpenGL, SVG, SQL, Concurrent), OpenCV y Python 3. Desde su directorio extraído:

```bash
distrobox enter dayz-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF
cmake --build build --target DayZRetextureStudio --parallel 4
./build/DayZRetextureStudio
```

Reduce el paralelismo en equipos pequeños. El repositorio de Windows no proporciona un ejecutable Linux. DayZ Suite es una herramienta comunitaria independiente, no oficial de Bohemia Interactive.
