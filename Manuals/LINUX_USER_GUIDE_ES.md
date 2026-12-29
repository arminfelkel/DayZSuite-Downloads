# DayZ Suite — Instalación en Linux

**1.0.0 RC8 · 29 de diciembre de 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256)

Descarga la AppImage en una carpeta con permiso de escritura. En el gestor de archivos, abre Propiedades → Permisos, permite ejecutar como programa y haz doble clic en el modo escritorio. No necesitas compilar ni usar Wine. El lanzador prefiere un compositor Wayland activo, recurre a XCB/XWayland si DISPLAY está disponible y respeta el valor explícito de QT_QPA_PLATFORM. Si falla, ejecútalo en terminal para obtener diagnósticos; prueba `QT_QPA_PLATFORM=xcb` o `QT_QPA_PLATFORM=wayland`. Si FUSE no funciona, usa la alternativa de extracción. Base: Ubuntu 24.04. Bazzite, SteamOS y otras distribuciones son objetivos, no plataformas certificadas. Haz copias de seguridad, escanea solo recursos locales DayZ/Workshop autorizados y prueba las exportaciones en DayZ.

```bash
sha256sum -c DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_ES.md) · [Manual](USER_MANUAL_ES.md)

Ambos paquetes incluyen los manuales RC8 completos en la carpeta Manuals; también hay un ZIP de manuales separado en la página de la versión.


RC8 superó 61 pruebas nativas, 164 de Python y 5 del auxiliar PBO por plataforma, además de las pruebas de interfaz del AppImage en X11/Wayland y la auditoría del entorno portátil Windows. Se requieren pruebas con escritorio/GPU reales y en DayZ.


Si la aplicación inicia, abre Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Revisa la vista local censurada antes de compartirla. Si no inicia, conserva el error de terminal/lanzador y el registro anterior disponible; los fallos muy tempranos pueden no registrarse.
