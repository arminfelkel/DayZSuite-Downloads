# DayZ Suite — Instalación en Windows

**1.0.0 RC9 · 29 de diciembre de 2026**

RC9 es la versión portátil x64 actual de Windows.

- [RC9 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc9)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256)

1. Descarga el ZIP completo y la suma de comprobación de la página de la versión. Compara SHA-256 en PowerShell con DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256. Si no coincide, vuelve a descargarlo.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc9-Windows-x64.zip
   ```

2. Extrae todos los archivos en una carpeta con permisos de escritura, p. ej. Documents\DayZSuite-RC9. Ejecuta allí Run-DayZSuite.cmd, no dentro del ZIP. Mantén juntos el EXE, DLL, complementos Qt, Python y herramientas auxiliares. Normalmente no requiere instalador ni privilegios de administrador. No sobrescribas proyectos existentes.
3. Si no arranca, comprueba extracción, espacio, cuarentena de seguridad y diagnóstico de inicio. No desactives las protecciones; confirma la fuente oficial. Escanea DayZ y Workshop locales. Haz copias, prueba el mod y conserva informes. Aún es necesaria la verificación en Windows físico (GUI/GPU) y DayZ.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guía](USER_GUIDE_ES.md) · [Manual](USER_MANUAL_ES.md)

Ambos paquetes incluyen los manuales RC9 completos en la carpeta Manuals; también hay un ZIP de manuales separado en la página de la versión.


RC9 superó 62 pruebas nativas, 164 de Python y 5 del auxiliar PBO por plataforma, además de las pruebas de interfaz del AppImage en X11/Wayland y la auditoría del entorno portátil Windows. Se requieren pruebas con escritorio/GPU reales y en DayZ.


Si la aplicación inicia, abre Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Revisa la vista local censurada antes de compartirla. Si no inicia, conserva el error de terminal/lanzador y el registro anterior disponible; los fallos muy tempranos pueden no registrarse.

## RC9 — Vista previa, recuperación y espacio de trabajo

- En **Collection Wizard → Collections → Collection tools → Preview**, selecciona un objeto guardado. **Retry** repite la vista previa. Se recuerdan el tamaño y el ángulo; al plegar o cambiar de objeto se cancelan procesos obsoletos. AppImage incluye ahora el entorno offscreen.
- **Menu → Recover autosaved project…** abre una copia local separada. Aproximadamente cada 90 segundos se guardan las revisiones de módulos y los metadatos confirmados del asistente elegibles. No se sobrescribe el original ni se guardan borradores sin confirmar; usa **Save As** tras recuperar. La recuperación automática es configurable en Settings.
- En el árbol, menú contextual **Undo collection change** / **Redo collection change** (Ctrl+Z y rehacer estándar). Las revisiones ausentes o modificadas bloquean una restauración insegura.
- En Asset Library, **All assets**, **Favourites**, **Recently used** permiten filtrar; usa la estrella o el menú contextual para favoritos y copiar el nombre.
- **Workspace → Remember current workspace layout** recuerda la disposición; los cuadros frecuentes recuerdan tamaño y posición. **Menu → Keyboard shortcuts…** muestra los atajos.
- **Settings → Resource usage…** informa de CPU lógicas, RAM disponible y caché. **Clear temporary preview caches** borra solo datos temporales de vista previa/análisis, no proyectos ni exportaciones.
- El resumen de exportación muestra el número real de PBO y su tamaño total en MiB. La composición de calcomanías y exportación no cambian.

