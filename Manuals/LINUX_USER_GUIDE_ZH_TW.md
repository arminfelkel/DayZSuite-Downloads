# DayZ Suite — Linux 安裝

**1.0.0 RC8 · 2026 年 12 月 29 日**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256)

將 AppImage 下載至可寫入的資料夾。在檔案管理員開啟屬性 → 權限，允許以程式執行，並在桌面模式雙擊。無需編譯或 Wine。啟動器優先使用實際運作的 Wayland 合成器；若有 DISPLAY 則以 XCB/XWayland 作為後備，並遵循明確設定的 QT_QPA_PLATFORM。如果啟動失敗，可從終端機執行以取得診斷資訊，或明確設定 `QT_QPA_PLATFORM=xcb`／`QT_QPA_PLATFORM=wayland`。若 FUSE 無法運作，嘗試 AppImage 解壓替代方式。以 Ubuntu 24.04 為基準；Bazzite、SteamOS 與其他發行版為目標平台，尚未認證。請備份專案，只掃描有權使用的本機 DayZ／Workshop 資產，並在遊戲中測試匯出。

```bash
sha256sum -c DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc8-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_ZH_TW.md) · [Manual](USER_MANUAL_ZH_TW.md)

兩種套件均在 Manuals 資料夾內附完整 RC8 更新手冊；版本頁另提供獨立手冊 ZIP。


RC8 每個平台通過 61 個原生測試、164 個 Python 測試及 5 個 PBO 輔助測試；Linux AppImage 亦通過 X11/Wayland 介面冒煙測試，Windows 通過可攜執行環境稽核。仍需實體桌面/GPU 與 DayZ 遊戲測試。


若應用程式可啟動，使用 Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP。分享前檢查本機遮蔽預覽。若無法啟動，保存終端機／啟動器錯誤及可用的前次工作階段記錄；極早期的啟動錯誤可能無法記錄。
