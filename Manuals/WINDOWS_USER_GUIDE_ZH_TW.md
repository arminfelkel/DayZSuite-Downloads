# DayZ Suite — Windows 安裝

**1.0.0 RC8 · 2026 年 12 月 29 日**

RC8 為目前的 Windows x64 可攜式版本。

- [RC8 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc8)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Windows-x64.zip.sha256)

1. 從版本頁下載完整 ZIP 與校驗碼。在 PowerShell 比較 SHA-256 與 DayZSuite-1.0.0-rc8-Windows-x64.zip.sha256 內的值。不一致時重新下載。

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc8-Windows-x64.zip
   ```

2. 將所有檔案解壓到可寫入的資料夾，例如 Documents\DayZSuite-RC8。在該資料夾啟動 Run-DayZSuite.cmd，不要在 ZIP 內直接執行。EXE、DLL、Qt 外掛、Python 及輔助工具必須放在一起。通常不需要安裝程式或系統管理員權限。勿覆蓋既有專案。
3. 若無法啟動，檢查解壓縮、空間、安全軟體隔離及啟動診斷。勿停用安全保護，並確認官方下載來源。掃描本機 DayZ 及 Workshop 內容。備份專案、測試模組並保留報告。仍需要實體 Windows GUI/GPU 與 DayZ 測試。

![Home — DayZ Suite](screenshots/home-studios.jpg)

[指南](USER_GUIDE_ZH_TW.md) · [手冊](USER_MANUAL_ZH_TW.md)

兩種套件均在 Manuals 資料夾內附完整 RC8 更新手冊；版本頁另提供獨立手冊 ZIP。


RC8 每個平台通過 61 個原生測試、164 個 Python 測試及 5 個 PBO 輔助測試；Linux AppImage 亦通過 X11/Wayland 介面冒煙測試，Windows 通過可攜執行環境稽核。仍需實體桌面/GPU 與 DayZ 遊戲測試。


若應用程式可啟動，使用 Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP。分享前檢查本機遮蔽預覽。若無法啟動，保存終端機／啟動器錯誤及可用的前次工作階段記錄；極早期的啟動錯誤可能無法記錄。
