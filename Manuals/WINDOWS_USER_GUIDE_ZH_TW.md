# DayZ Suite — Windows 安裝

**1.0.0 RC9 · 2026 年 12 月 29 日**

RC9 為目前的 Windows x64 可攜式版本。

- [RC9 — Windows x64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc9)
- [ZIP](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256)

1. 從版本頁下載完整 ZIP 與校驗碼。在 PowerShell 比較 SHA-256 與 DayZSuite-1.0.0-rc9-Windows-x64.zip.sha256 內的值。不一致時重新下載。

   ```powershell
   Get-FileHash -Algorithm SHA256 .\DayZSuite-1.0.0-rc9-Windows-x64.zip
   ```

2. 將所有檔案解壓到可寫入的資料夾，例如 Documents\DayZSuite-RC9。在該資料夾啟動 Run-DayZSuite.cmd，不要在 ZIP 內直接執行。EXE、DLL、Qt 外掛、Python 及輔助工具必須放在一起。通常不需要安裝程式或系統管理員權限。勿覆蓋既有專案。
3. 若無法啟動，檢查解壓縮、空間、安全軟體隔離及啟動診斷。勿停用安全保護，並確認官方下載來源。掃描本機 DayZ 及 Workshop 內容。備份專案、測試模組並保留報告。仍需要實體 Windows GUI/GPU 與 DayZ 測試。

![Home — DayZ Suite](screenshots/home-studios.jpg)

[指南](USER_GUIDE_ZH_TW.md) · [手冊](USER_MANUAL_ZH_TW.md)

兩種套件均在 Manuals 資料夾內附完整 RC9 更新手冊；版本頁另提供獨立手冊 ZIP。


RC9 每個平台通過 62 個原生測試、164 個 Python 測試及 5 個 PBO 輔助測試；Linux AppImage 亦通過 X11/Wayland 介面冒煙測試，Windows 通過可攜執行環境稽核。仍需實體桌面/GPU 與 DayZ 遊戲測試。


若應用程式可啟動，使用 Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP。分享前檢查本機遮蔽預覽。若無法啟動，保存終端機／啟動器錯誤及可用的前次工作階段記錄；極早期的啟動錯誤可能無法記錄。

## RC9 — 預覽、復原與工作區

- 在 **Collection Wizard → Collections → Collection tools → Preview** 選取已儲存項目。**Retry** 可重新載入；記住預覽大小與角度。收合或切換項目會取消過時的工作。Linux AppImage 現已包含 offscreen 執行環境。
- **Menu → Recover autosaved project…** 開啟獨立本機復原副本。約每 90 秒儲存符合條件的已儲存模組版本與已確認精靈設定。不覆寫原始專案，也不會自動提交未儲存草稿。復原後使用 **Save As**。可在 Settings 切換自動復原。
- 收藏樹右鍵 **Undo collection change** / **Redo collection change**（Ctrl+Z 與系統標準重做）。若快照已變更或缺失則禁止不安全復原。
- Asset Library 可選 **All assets**、**Favourites** 或 **Recently used**；星號或右鍵選單管理收藏及複製資產名稱。
- **Workspace → Remember current workspace layout** 記住工作區配置；常用對話框記住大小及位置。**Menu → Keyboard shortcuts…** 顯示快速鍵。
- **Settings → Resource usage…** 顯示邏輯 CPU、可用記憶體及快取使用量。**Clear temporary preview caches** 僅清除暫存預覽/分析資料，不影響專案或匯出。
- 匯出摘要顯示實際 PBO 數量及總 MiB。貼花合成與匯出引擎保持不變。

