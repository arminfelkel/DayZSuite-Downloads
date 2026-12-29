# DayZ Suite — Установка Linux

**1.0.0 RC9 · 29 декабря 2026 г.**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256)

Загрузите AppImage в папку с правом записи. В файловом менеджере откройте свойства → разрешения, разрешите запуск как программы и дважды щёлкните файл в режиме рабочего стола. Компиляция и Wine не нужны. Программа запуска предпочитает действующий композитор Wayland, использует XCB/XWayland при наличии DISPLAY как запасной вариант и учитывает явный QT_QPA_PLATFORM. При сбое запустите из терминала для диагностики; можно явно задать `QT_QPA_PLATFORM=xcb` или `QT_QPA_PLATFORM=wayland`. При проблемах с FUSE используйте извлечение AppImage. База — Ubuntu 24.04; Bazzite, SteamOS и другие дистрибутивы — целевые, но не сертифицированные платформы. Создавайте резервные копии, сканируйте только разрешённые локальные ресурсы DayZ/Workshop, проверяйте экспорт в игре.

```bash
sha256sum -c DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_RU.md) · [Manual](USER_MANUAL_RU.md)

Оба пакета содержат полные обновлённые руководства RC9 в папке Manuals; отдельный ZIP также доступен на странице релиза.


RC9 прошёл 62 нативных, 164 Python-теста и 5 тестов PBO-помощника на каждой платформе; тесты AppImage под X11/Wayland и аудит переносимой среды Windows пройдены. Необходима проверка на реальном GPU/рабочем столе и в DayZ.


Если приложение запускается, откройте Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP. Проверьте локальный очищенный предпросмотр перед отправкой. Иначе сохраните ошибку терминала/лаунчера и доступный предыдущий журнал; самые ранние ошибки могут не попасть в журнал.

## RC9 — Предпросмотр, восстановление и рабочая область

- В **Collection Wizard → Collections → Collection tools → Preview** выберите сохранённый объект. **Retry** повторяет попытку. Размер и ракурс запоминаются; сворачивание и смена объекта отменяют устаревшие задачи. AppImage теперь содержит платформу offscreen.
- **Menu → Recover autosaved project…** открывает отдельную локальную копию. Примерно каждые 90 секунд сохраняются допустимые сохранённые версии модулей и подтверждённые метаданные мастера. Исходные файлы не перезаписываются; незавершённые черновики не сохраняются автоматически. После восстановления используйте **Save As**. Автосохранение настраивается в Settings.
- В дереве коллекции контекстное меню **Undo collection change** / **Redo collection change** (Ctrl+Z и системная команда повтора). Изменённый или отсутствующий снимок блокирует небезопасное восстановление.
- В Asset Library фильтры **All assets**, **Favourites**, **Recently used**; звезда или контекстное меню добавляют/удаляют избранное и копируют имя.
- **Workspace → Remember current workspace layout** запоминает расположение. Основные диалоги запоминают размер и позицию. **Menu → Keyboard shortcuts…** показывает сочетания клавиш.
- **Settings → Resource usage…** показывает логические процессоры, свободную RAM и использование кэша. **Clear temporary preview caches** удаляет лишь временные данные предпросмотра/анализа, не проекты и экспорт.
- Итог экспорта показывает фактическое количество PBO и общий размер в МиБ. Механизмы декалей и экспорта не изменены.

