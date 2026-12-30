# DayZ Suite — Instalación en Linux

**1.0.0 RC13 · 30 de diciembre de 2026**

RC13 es la versión candidata más reciente validada en privado para Windows y Linux; está pendiente la comprobación visual en el juego y la publicación. RC12 sigue siendo el último paquete público, pero las exportaciones principales afectadas pueden mostrar texturas ausentes. Conserve los proyectos y vuelva a exportar los mods afectados con RC13 cuando esté disponible.

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage.sha256)

Descarga la AppImage en una carpeta con permiso de escritura. En el gestor de archivos, abre Propiedades → Permisos, permite ejecutar como programa y haz doble clic en el modo escritorio. No necesitas compilar ni usar Wine. El lanzador prefiere un compositor Wayland activo, recurre a XCB/XWayland si DISPLAY está disponible y respeta el valor explícito de QT_QPA_PLATFORM. Si falla, ejecútalo en terminal para obtener diagnósticos; prueba `QT_QPA_PLATFORM=xcb` o `QT_QPA_PLATFORM=wayland`. Si FUSE no funciona, usa la alternativa de extracción. Base: Ubuntu 24.04. Bazzite, SteamOS y otras distribuciones son objetivos, no plataformas certificadas. Haz copias de seguridad, escanea solo recursos locales DayZ/Workshop autorizados y prueba las exportaciones en DayZ.

```bash
sha256sum -c DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_ES.md) · [Manual](USER_MANUAL_ES.md)

Los paquetes privados de prueba de RC13 incluyen las instrucciones de reparación. Los paquetes públicos de RC12 y su ZIP de manuales son históricos; las guías en línea describen RC13. Hasta la publicación de RC13, los enlaces y comandos de ejemplo utilizan los nombres públicos de RC12. Para probar RC13 en privado, utilice sus nombres reales.


RC13 superó 64 pruebas nativas, 179 de Python y 5 del auxiliar PBO por plataforma, además de las pruebas de interfaz del AppImage en X11/Wayland y la auditoría del entorno portátil Windows. Se requieren pruebas con escritorio/GPU reales y en DayZ.


Si la aplicación inicia, abre Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Revisa la vista local censurada antes de compartirla. Si no inicia, conserva el error de terminal/lanzador y el registro anterior disponible; los fallos muy tempranos pueden no registrarse.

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
