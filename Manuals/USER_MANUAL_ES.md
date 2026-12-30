# DayZ Suite — Manual de usuario

**1.0.0 RC13 · 30 de diciembre de 2026**

RC13 es la versión candidata más reciente validada en privado para Windows y Linux; está pendiente la comprobación visual en el juego y la publicación. RC12 sigue siendo el último paquete público, pero las exportaciones principales afectadas pueden mostrar texturas ausentes. Conserve los proyectos y vuelva a exportar los mods afectados con RC13 cuando esté disponible. Se conservan las etiquetas inglesas de los controles. Algunas capturas reales son de versiones anteriores con controles vigentes; las novedades se explican en texto.

## 1. Instalación e inicio

En Windows, extraiga el ZIP portátil x64 completo en una carpeta con permiso de escritura y ejecute `Run-DayZSuite.cmd`. Mantenga juntos EXE, DLL, complementos Qt, Python y herramientas auxiliares. No ejecute desde dentro del ZIP. Consulte [instalación de Windows](WINDOWS_USER_GUIDE_ES.md). En Linux, descarga la AppImage nativa x86_64, permite su ejecución en las propiedades y haz doble clic en el modo escritorio. Consulta [instalación en Linux](LINUX_USER_GUIDE_ES.md).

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

## 9. Novedades de RC4

- Save project guarda cambios válidos y mantiene el editor. **Done editing**, barra o menú principal de los tres estudios, guarda/libera el objeto y abre el asistente. Cambiar estudio, abrir asistente o exportar confirma ediciones válidas antes de liberar. Formularios incompletos, decals sin ubicación, fuentes ambiguas y fallos de escritura bloquean; use Apply/Done o Back, finalice/cancele colocación, resuelva fuente. Añada diseño de vehículo independiente a colección o guárdelo aparte.
- **G3:** abra variante masculina Altitude, Model / texture slot → color CombatPants, no Belt. Compruebe máscara y Replacement strength. RC4 iguala alias UV/fuente verificados con exportación y prioriza pantalón. Si 0 % estaba guardado y desea reemplazo, ajuste 100 %, guarde, Done editing. No cambie cinturón ni máscaras. Reabra; verifique informe, modelos hombre/mujer/suelo y juego. No se sobrescribe un 0 % explícito.
- Mejor selección múltiple. Se mantienen la orientación de calcomanías de RC3 y el motor PAA/exportación. Pruebas nativas: 57/57 tanto Windows como Linux. Faltan pruebas físicas GUI/GPU y DayZ.

### RC5 y RC6 — mejoras del flujo de trabajo

- **Duplicar apariencias:** Collection Wizard → Collections, clic derecho en una variante → Duplicate variant… (o Duplicate selected set en Tools). Retexture, Zombies, Animals y Vehicles permiten reemplazar el patrón base y calcomanías con nombre. Elige varias imágenes base O un lote para una capa de calcomanía, no ambos. Cada imagen seleccionada crea una variante. Se conservan tamaño, rotación, posición UV, volteo, opacidad y mezcla de calcomanías, máscaras, jugabilidad y configuración vinculada verificada. En Item configuration usa Duplicate inventory configuration… para el objeto anfitrión; cambia la apariencia desde su colección de apariencia.

- **Vista previa de recursos:** mantén el cursor sobre un recurso en Asset Library durante medio segundo. Los modelos compatibles muestran su forma 3D neutra, sin colores originales; las imágenes, su aspecto original. Los recursos grandes, no resueltos o no compatibles pueden mostrar solo metadatos. Settings → Asset hover previews → Off / Small / Medium / Large. La vista previa no cambia la selección del editor y se almacena en caché durante la sesión.

- **Organizar carpetas:** arrastra una carpeta de Resource library a otra de la misma categoría o a All folders para moverla a la raíz. Se trasladan subcarpetas y archivos; se actualizan favoritos y recientes. Se rechazan conflictos de nombre, destinos dentro de la propia carpeta y rutas inseguras. Las carpetas del mismo nivel siguen en orden alfabético. Para imágenes en otras categorías usa Move to category… .

- **Acoplar:** en la ventana flotante Resource library elige View → Dock resource library. Alternativamente Menu → Workspace → Dock resource library o Resource library height → Standard. También puedes hacer doble clic en la barra de título si el sistema de ventanas lo permite. Desplaza los diálogos mediante sus barras de título o encabezados.

- **Color y pantalla completa en Linux:** con Wayland usa Pick colour from workspace… en el diálogo de color para muestrear una imagen o vista 3D visible de la aplicación sin capturar todo el escritorio. Utiliza el control de pantalla completa y el de restauración. Se comprobaron en la AppImage real con X11 y Wayland. Pasaron 64 pruebas nativas y 173 de regresión Python (RC11) en cada plataforma; falta verificar equipos físicos y DayZ.



### RC7 — espacio de trabajo más rápido y exportaciones verificables

- **Vista al pasar el ratón:** Settings → Asset hover previews → Small (160 px), Medium (256 px), Large (320 px) u Off. La miniatura se ajusta a la geometría visible, con los detalles a la derecha. La vista neutra del modelo no muestra los colores originales; los recursos no compatibles pueden mostrar solo metadatos.

- **Recursos adaptativos:** Settings → Performance profile → Automatic (hardware-aware). Las instalaciones nuevas usan Automatic; se conservan los perfiles explícitos anteriores. En equipos capaces permite hasta 16 tareas de vista previa y un presupuesto de caché de interfaz de 2 GiB, revisando periódicamente la memoria disponible fuera de tareas de colección. Lightweight, Balanced y High quality siguen disponibles. Son límites, no reservas forzadas; los límites de GPU son distintos. No cambia la configuración de exportación guardada.

- **Barra de herramientas:** arrastra un comando dentro de la fila superior o desde … / More tools al lugar deseado. Suéltalo en More tools para reducir su prioridad. Los comandos posteriores pasan al menú al faltar espacio; Export Mod queda fijo y se guarda el orden. También puedes usar Customize toolbar…

- **Verificar la codificación:** Collection Wizard → Mod setup → Texture encoding: Auto usa DXT1 para texturas totalmente opacas y DXT5 para alfa; Compatibility usa DXT5. LZO opcional comprime mipmaps sin pérdidas solo cuando ocupan menos. Texture resolution → 2048 limita las texturas de color opacas elegibles; los atlas con calcomanías, alfa o materiales vinculados de vehículos quedan protegidos. Original resolution no reduce el tamaño. Guarda antes de exportar. Extras/Texture_Encoding_Report.txt muestra formatos, dimensiones, tamaños almacenados y mipmaps comprimidos de los PBO/PAA finales; la estimación no garantiza el total. Consulta el informe de exportación para saber por qué se conserva la resolución y prueba los resultados en DayZ.

RC11 superó 64 pruebas nativas, 173 de Python y 5 del auxiliar PBO por plataforma, además de las pruebas de interfaz del AppImage en X11/Wayland y la auditoría del entorno portátil Windows. Se requieren pruebas con escritorio/GPU reales y en DayZ.

Ambos paquetes incluyen los manuales RC11 completos en la carpeta Manuals; también hay un ZIP de manuales separado en la página de la versión.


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

La AppImage nativa es la descarga recomendada para Linux. Consulta [instalación en Linux](LINUX_USER_GUIDE_ES.md) para iniciar, verificar y solucionar problemas. No es necesario compilar.


## RC8 — Vista previa de colecciones y diagnóstico

En Collection Wizard → Collections, abre **Preview** en Collection Wizard Tools a la derecha y selecciona un elemento guardado. Disponible en Retexture, Zombies, Animals, Item configuration y Vehicles. Elige Front (predeterminado), Back, Left, Right o Perspective; arrastra para girar, usa la rueda para ampliar o Enlarge… para una vista mayor. Se muestran texturas, máscaras y calcomanías guardadas si las fuentes locales se verifican. Item configuration muestra la apariencia vinculada o el objeto original, no el diseño de ranuras. Los vehículos muestran un borrador: comprueba las fuentes y UV compartidas al exportar. Si faltan fuentes o son ambiguas, aparece un aviso. La vista es de solo lectura, no modifica el editor ni la exportación y no renderiza al plegarla. Las miniaturas al pasar el ratón muestran ahora la forma neutra de frente, no los colores originales.

Abre **Menu → Help → Diagnostics & Troubleshooting**. View application log, Open log folder, System information y Previous session information ayudan a investigar problemas de inicio, proyecto, escaneo y exportación. Logging level ofrece Normal, Verbose y Warnings and errors; usa Verbose para reproducir el fallo y vuelve a Normal. Los registros son locales, en Diagnostics dentro de los datos de la aplicación (hasta diez sesiones cerradas recientes, 2 MiB cada una; se conservan las activas). Una sesión interrumpida no implica necesariamente un fallo. Export troubleshooting ZIP crea un archivo local con registros, información del sistema e informes de texto/JSON seleccionados opcionalmente. Revisa la vista censurada antes de guardar o compartir; la censura no es infalible. Report an issue on GitHub abre la página de incidencias sin subir nada automáticamente. No se recogen recursos del juego, proyectos, volcados de memoria ni telemetría. Para errores de exportación consulta también el informe de exportación y Texture_Encoding_Report.txt.

## RC9 — Vista previa, recuperación y espacio de trabajo

- En **Collection Wizard → Collections → Collection tools → Preview**, selecciona un objeto guardado. **Retry** repite la vista previa. Se recuerdan el tamaño y el ángulo; al plegar o cambiar de objeto se cancelan procesos obsoletos. AppImage incluye ahora el entorno offscreen.
- **Menu → Recover autosaved project…** abre una copia local separada. Aproximadamente cada 90 segundos se guardan las revisiones de módulos y los metadatos confirmados del asistente elegibles. No se sobrescribe el original ni se guardan borradores sin confirmar; usa **Save As** tras recuperar. La recuperación automática es configurable en Settings.
- En el árbol, menú contextual **Undo collection change** / **Redo collection change** (Ctrl+Z y rehacer estándar). Las revisiones ausentes o modificadas bloquean una restauración insegura.
- En Asset Library, **All assets**, **Favourites**, **Recently used** permiten filtrar; usa la estrella o el menú contextual para favoritos y copiar el nombre.
- **Workspace → Remember current workspace layout** recuerda la disposición; los cuadros frecuentes recuerdan tamaño y posición. **Menu → Keyboard shortcuts…** muestra los atajos.
- **Settings → Resource usage…** informa de CPU lógicas, RAM disponible y caché. **Clear temporary preview caches** borra solo datos temporales de vista previa/análisis, no proyectos ni exportaciones.
- El resumen de exportación muestra el número real de PBO y su tamaño total en MiB. La composición de calcomanías y exportación no cambian.

## RC10–RC11 — Inventario, selector de color y almacenamiento

- **Enlaces de inventario:** La exportación maestra corrige un nombre de clase vinculado obsoleto solo si coincide con una única apariencia empaquetada por colección, variante, origen instalado, clase base y familia de modelos. Las coincidencias ausentes o ambiguas bloquean la exportación. Los ajustes familiares se aplican a nuevas apariencias verificadas.
- **Orden de ranuras:** En Item Studio, elige **Proposed inventory** y arrastra una ranura sobre otra, o usa **Move slot up / Move slot down**. El diseñador de ranuras también permite moverlas. El inventario original es de solo lectura. Guarda el proyecto; usa **Apply all inventory settings to family** para variantes vinculadas. Se conservan las ranuras, compatibilidad, iconos y dimensiones. El orden se escribe en la configuración exportada; comprueba su visualización en DayZ en un servidor de pruebas.
- **Selector de color:** Elige **3D preview** si está disponible, o **Workspace / Current dialog**. Usa la rueda o +/− para ampliar hasta el 1600 %, arrastra con el botón derecho o central para desplazar, **Fit preview** para restablecer, y haz clic para muestrear el píxel renderizado original. La muestra y el valor HEX siguen al cursor. Esc cancela. No se modifican los píxeles de la textura.
- **Almacenamiento:** En Collection Wizard → Mod setup, pulsa **Optimize texture storage (protect decals)** para seleccionar Auto DXT1/DXT5, LZO sin pérdida, máximo 2048 para texturas de color opacas aptas y compartir texturas idénticas byte a byte. No cambia automáticamente los proyectos existentes. Los decals visibles, alfa y atlas de vehículo vinculados a materiales conservan su resolución; la caché solo reduce el tiempo de exportación. Dividir PBO cambia la estructura, no la compresión. Guarda y exporta a otra carpeta. El tamaño ilustrativo no predice el PBO final. **Extras/Texture_Encoding_Report.txt** muestra los ajustes, formatos, dimensiones, mipmaps comprimidos y bytes reales. Compara dos exportaciones del mismo proyecto.
- Haz una copia de seguridad antes de actualizar. Las versiones antiguas quizá no reconozcan el nuevo orden. Se conservan la composición de decals, orientación, máscaras y protecciones de codificación.

## RC12 — Nombres PBO automáticos

Retexture, Zombies y Animals: el nombre de la colección determina el archivo PBO (RC_SpecialItems_Gear → rc_specialitems_gear.pbo). En Export settings, Rename PBO permite sustituirlo y Reset filename restablece el nombre automático. Los valores predeterminados inventory.pbo y vehicle.pbo se mantienen. La exportación principal genera identidades internas únicas según los identificadores del mod y módulo. Conserva las clases públicas, los slots y los bytes de las texturas; actualiza dependencias y rutas internas. Abra y guarde el proyecto, exporte a una carpeta nueva, firme los PBO y reemplace los antiguos en servidor y cliente. Mantenga el identificador principal y actualice las dependencias externas antiguas.

## RC13 — Colores y calcomanías ausentes después de exportar

RC13 restaura los separadores de ruta nativos de texturas y materiales en los PBO finales, incluso con texturas compartidas o divididas. Los diseños guardados, clases, identificadores internos y posiciones de calcomanías no cambian. Haga una copia de seguridad, abra y guarde el proyecto, exporte a una carpeta vacía, firme los PBO si es necesario y sustituya todos los archivos antiguos en el servidor y cliente. Genere un objeto nuevo y compruebe su apariencia en inventario, equipado y en el mundo. Si faltan texturas, facilite el PBO final y el RPT del cliente.
