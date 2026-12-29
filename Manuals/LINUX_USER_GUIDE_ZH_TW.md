# DayZ Suite — Linux 安裝

**1.0.0 RC9 · 2026 年 12 月 29 日**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc9/DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256)

將 AppImage 下載至可寫入的資料夾。在檔案管理員開啟屬性 → 權限，允許以程式執行，並在桌面模式雙擊。無需編譯或 Wine。啟動器優先使用實際運作的 Wayland 合成器；若有 DISPLAY 則以 XCB/XWayland 作為後備，並遵循明確設定的 QT_QPA_PLATFORM。如果啟動失敗，可從終端機執行以取得診斷資訊，或明確設定 `QT_QPA_PLATFORM=xcb`／`QT_QPA_PLATFORM=wayland`。若 FUSE 無法運作，嘗試 AppImage 解壓替代方式。以 Ubuntu 24.04 為基準；Bazzite、SteamOS 與其他發行版為目標平台，尚未認證。請備份專案，只掃描有權使用的本機 DayZ／Workshop 資產，並在遊戲中測試匯出。

```bash
sha256sum -c DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc9-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_ZH_TW.md) · [Manual](USER_MANUAL_ZH_TW.md)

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

