# DayZ Suite — Instalación en Linux

**1.0.0 RC4 · 28 de diciembre de 2026**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256)

Descarga la AppImage en una carpeta con permiso de escritura. En el gestor de archivos, abre Propiedades → Permisos, permite ejecutar como programa y haz doble clic en el modo escritorio. No necesitas compilar ni usar Wine. El lanzador elige XCB/XWayland si DISPLAY está disponible; si no, Wayland. Si falla, ejecútalo en terminal para obtener diagnósticos; prueba `QT_QPA_PLATFORM=xcb` o `QT_QPA_PLATFORM=wayland`. Si FUSE no funciona, usa la alternativa de extracción. Base: Ubuntu 24.04. Bazzite, SteamOS y otras distribuciones son objetivos, no plataformas certificadas. Haz copias de seguridad, escanea solo recursos locales DayZ/Workshop autorizados y prueba las exportaciones en DayZ.

```bash
sha256sum -c DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_ES.md) · [Manual](USER_MANUAL_ES.md)

