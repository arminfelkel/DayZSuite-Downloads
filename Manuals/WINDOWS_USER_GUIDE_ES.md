# DayZ Suite — Instalación en Windows

**1.0.0 RC7 · 28 de diciembre de 2026**

RC7 es la versión portátil x64 actual de Windows.

- [RC7 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc7)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256)

1. Descarga el ZIP completo y la suma de comprobación de la página de la versión. Compara SHA-256 en PowerShell con DayZSuite-1.0.0-rc7-Windows-x64.zip.sha256. Si no coincide, vuelve a descargarlo.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc7-Windows-x64.zip
   ```

2. Extrae todos los archivos en una carpeta con permisos de escritura, p. ej. Documents\DayZSuite-RC7. Ejecuta allí Run-DayZSuite.cmd, no dentro del ZIP. Mantén juntos el EXE, DLL, complementos Qt, Python y herramientas auxiliares. Normalmente no requiere instalador ni privilegios de administrador. No sobrescribas proyectos existentes.
3. Si no arranca, comprueba extracción, espacio, cuarentena de seguridad y diagnóstico de inicio. No desactives las protecciones; confirma la fuente oficial. Escanea DayZ y Workshop locales. Haz copias, prueba el mod y conserva informes. Aún es necesaria la verificación en Windows físico (GUI/GPU) y DayZ.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Guía](USER_GUIDE_ES.md) · [Manual](USER_MANUAL_ES.md)

Los binarios comprobados incluyen manuales anteriores; consulta las guías RC7 en línea o descarga el ZIP de documentación actualizado por separado en la versión RC7.


RC7 superó 59 pruebas nativas, 164 de Python y 5 del auxiliar PBO por plataforma, además de las pruebas de interfaz del AppImage en X11/Wayland y la auditoría del entorno portátil Windows. Se requieren pruebas con escritorio/GPU reales y en DayZ.
