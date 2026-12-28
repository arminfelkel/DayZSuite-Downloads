# DayZ Suite — Установка Windows

**1.0.0 RC6 · 28 декабря 2026 г.**

RC6 — актуальная переносимая версия Windows x64.

- [RC6 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc6)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc6/DayZSuite-1.0.0-rc6-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc6/DayZSuite-1.0.0-rc6-Windows-x64.zip.sha256)

1. Загрузите полный ZIP и контрольную сумму со страницы релиза. Сравните SHA-256 в PowerShell со строкой DayZSuite-1.0.0-rc6-Windows-x64.zip.sha256. При несовпадении загрузите снова.

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc6-Windows-x64.zip
   ```

2. Распакуйте все файлы в доступную для записи папку, например Documents\DayZSuite-RC6. Запускайте Run-DayZSuite.cmd из этой папки, а не из ZIP. Не разделяйте EXE, DLL, плагины Qt, Python и вспомогательные программы. Обычно установщик и права администратора не нужны. Не перезаписывайте проекты.
3. При сбое проверьте распаковку, свободное место, карантин защитного ПО и диагностику запуска. Не отключайте защиту; проверьте официальный источник. Просканируйте установленные DayZ и Workshop. Сделайте копии проектов, протестируйте мод и сохраняйте отчёты. Проверка GUI/GPU на физическом Windows и в DayZ ещё необходима.

![Home — DayZ Suite](screenshots/home-studios.jpg)

[Руководство](USER_GUIDE_RU.md) · [Справочник](USER_MANUAL_RU.md)

В проверенных пакетах находятся более ранние руководства; воспользуйтесь актуальной онлайн-документацией RC6 или отдельным ZIP с обновлёнными инструкциями на странице RC6.
