# DayZ Suite — Установка Linux

**1.0.0 RC8 · 29 декабря 2026 г.**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256)

Загрузите AppImage в папку с правом записи. В файловом менеджере откройте свойства → разрешения, разрешите запуск как программы и дважды щёлкните файл в режиме рабочего стола. Компиляция и Wine не нужны. Программа запуска предпочитает действующий композитор Wayland, использует XCB/XWayland при наличии DISPLAY как запасной вариант и учитывает явный QT_QPA_PLATFORM. При сбое запустите из терминала для диагностики; можно явно задать `QT_QPA_PLATFORM=xcb` или `QT_QPA_PLATFORM=wayland`. При проблемах с FUSE используйте извлечение AppImage. База — Ubuntu 24.04; Bazzite, SteamOS и другие дистрибутивы — целевые, но не сертифицированные платформы. Создавайте резервные копии, сканируйте только разрешённые локальные ресурсы DayZ/Workshop, проверяйте экспорт в игре.

```bash
sha256sum -c DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_RU.md) · [Manual](USER_MANUAL_RU.md)

Оба пакета содержат полные обновлённые руководства RC8 в папке Manuals; отдельный ZIP также доступен на странице релиза.


RC8 прошёл 61 нативных, 164 Python-теста и 5 тестов PBO-помощника на каждой платформе; тесты AppImage под X11/Wayland и аудит переносимой среды Windows пройдены. Необходима проверка на реальном GPU/рабочем столе и в DayZ.


Если приложение запускается, откройте Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Проверьте локальный очищенный предпросмотр перед отправкой. Иначе сохраните ошибку терминала/лаунчера и доступный предыдущий журнал; самые ранние ошибки могут не попасть в журнал.
