# DayZ Suite — Linux 安裝

**1.0.0 RC4 · 2026 年 12 月 28 日**

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256)

將 AppImage 下載至可寫入的資料夾。在檔案管理員開啟屬性 → 權限，允許以程式執行，並在桌面模式雙擊。無需編譯或 Wine。若有 DISPLAY，啟動器會選擇 XCB/XWayland，否則選 Wayland。如果啟動失敗，可從終端機執行以取得診斷資訊，或明確設定 `QT_QPA_PLATFORM=xcb`／`QT_QPA_PLATFORM=wayland`。若 FUSE 無法運作，嘗試 AppImage 解壓替代方式。以 Ubuntu 24.04 為基準；Bazzite、SteamOS 與其他發行版為目標平台，尚未認證。請備份專案，只掃描有權使用的本機 DayZ／Workshop 資產，並在遊戲中測試匯出。

```bash
sha256sum -c DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc4-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_ZH_TW.md) · [Manual](USER_MANUAL_ZH_TW.md)

