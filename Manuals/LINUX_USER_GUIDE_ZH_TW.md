# DayZ Suite — Linux 安裝

**1.0.0 RC13 · 2026 年 12 月 30 日**

RC13 是 Windows 與 Linux 最新的私人驗證候選版本，尚待遊戲內外觀確認及公開發布。RC12 仍是最新公開套件，但受影響的主專案匯出可能遺失貼圖。請保留既有專案，待 RC13 可用時重新匯出受影響的模組。

- [AppImage x86_64](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage)
- [SHA-256](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage.sha256)

將 AppImage 下載至可寫入的資料夾。在檔案管理員開啟屬性 → 權限，允許以程式執行，並在桌面模式雙擊。無需編譯或 Wine。啟動器優先使用實際運作的 Wayland 合成器；若有 DISPLAY 則以 XCB/XWayland 作為後備，並遵循明確設定的 QT_QPA_PLATFORM。如果啟動失敗，可從終端機執行以取得診斷資訊，或明確設定 `QT_QPA_PLATFORM=xcb`／`QT_QPA_PLATFORM=wayland`。若 FUSE 無法運作，嘗試 AppImage 解壓替代方式。以 Ubuntu 24.04 為基準；Bazzite、SteamOS 與其他發行版為目標平台，尚未認證。請備份專案，只掃描有權使用的本機 DayZ／Workshop 資產，並在遊戲中測試匯出。

```bash
sha256sum -c DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage.sha256
chmod +x DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage
./DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage
# FUSE fallback
./DayZSuite-1.0.0-rc12-Linux-x86_64.AppImage --appimage-extract-and-run
```

![DayZ Suite](screenshots/home-studios.jpg)

[Guide](USER_GUIDE_ZH_TW.md) · [Manual](USER_MANUAL_ZH_TW.md)

RC13 私人測試套件包含修復指引。公開的 RC12 套件與手冊 ZIP 為歷史版本；線上指南描述 RC13。在 RC13 公開前，下載連結與範例指令使用 RC12 公開檔名。測試私人 RC13 時請使用其實際檔名。


RC13 每個平台通過 64 個原生測試、179 個 Python 測試及 5 個 PBO 輔助測試；Linux AppImage 亦通過 X11/Wayland 介面冒煙測試，Windows 通過可攜執行環境稽核。仍需實體桌面/GPU 與 DayZ 遊戲測試。


若應用程式可啟動，使用 Menu → Help → Diagnostics & Troubleshooting → Export troubleshooting ZIP。分享前檢查本機遮蔽預覽。若無法啟動，保存終端機／啟動器錯誤及可用的前次工作階段記錄；極早期的啟動錯誤可能無法記錄。

## RC9 — 預覽、復原與工作區

- 在 **Collection Wizard → Collections → Collection tools → Preview** 選取已儲存項目。**Retry** 可重新載入；記住預覽大小與角度。收合或切換項目會取消過時的工作。Linux AppImage 現已包含 offscreen 執行環境。
- **Menu → Recover autosaved project…** 開啟獨立本機復原副本。約每 90 秒儲存符合條件的已儲存模組版本與已確認精靈設定。不覆寫原始專案，也不會自動提交未儲存草稿。復原後使用 **Save As**。可在 Settings 切換自動復原。
- 收藏樹右鍵 **Undo collection change** / **Redo collection change**（Ctrl+Z 與系統標準重做）。若快照已變更或缺失則禁止不安全復原。
- Asset Library 可選 **All assets**、**Favourites** 或 **Recently used**；星號或右鍵選單管理收藏及複製資產名稱。
- **Workspace → Remember current workspace layout** 記住工作區配置；常用對話框記住大小及位置。**Menu → Keyboard shortcuts…** 顯示快速鍵。
- **Settings → Resource usage…** 顯示邏輯 CPU、可用記憶體及快取使用量。**Clear temporary preview caches** 僅清除暫存預覽/分析資料，不影響專案或匯出。
- 匯出摘要顯示實際 PBO 數量及總 MiB。貼花合成與匯出引擎保持不變。

## RC10–RC11 — 物品欄、精準取色與儲存空間

- **物品欄連結：** 主專案匯出僅在已封裝外觀與儲存的集合、變體、安裝來源、基礎類別和模型系列唯一相符時，修復過時的連結類別名稱。缺少或有歧義的連結會阻止匯出。系列設定也會套用至未來已驗證的外觀。
- **插槽排序：** 在 Item Studio 選擇 **Proposed inventory**，將插槽拖曳至另一個插槽，或選取並使用 **Move slot up / Move slot down**。Slot Designer 也可移動。原始物品欄為唯讀。儲存專案，並可透過 **Apply all inventory settings to family** 套用至連結變體。插槽、相容物品、圖示及尺寸均保留。匯出的設定檔會記錄順序；請在 DayZ 測試伺服器確認顯示方式。
- **取色工具：** 若可用，選擇 **3D preview**，或 **Workspace / Current dialog**。滾輪或 +/− 可放大至 1600%，按住滑鼠右鍵或中鍵拖曳平移，**Fit preview** 重設。點擊以取得原始繪製像素，色樣與 HEX 色碼會隨游標更新。Esc 取消。不會修改材質像素。
- **儲存空間：** 在 Collection Wizard → Mod setup 按 **Optimize texture storage (protect decals)**，選擇 Auto DXT1/DXT5、無失真 LZO、符合條件的不透明色彩材質最高 2048，以及共享位元組完全相同的材質。既有專案不會自動變更。可見貼花、Alpha 及連結材質的車輛圖集會保留原解析度；快取只加快匯出。PBO 分割改變結構而非壓縮。儲存並匯出到新資料夾。示例大小並非最終 PBO 大小預測；**Extras/Texture_Encoding_Report.txt** 提供設定、實際 PAA 格式、尺寸、壓縮 mipmap 及位元組數。請比較同一儲存專案的原始及最佳化匯出。
- 更新前備份專案。舊版可能無法識別新插槽排序。貼花合成、方向、遮罩及編碼保護維持不變。

## RC12 — 自動 PBO 檔名

Retexture、Zombies 和 Animals：集合名稱決定預設 PBO 檔名（RC_SpecialItems_Gear → rc_specialitems_gear.pbo）。在 Export settings 中，Rename PBO 可覆寫檔名，Reset filename 可恢復自動命名。inventory.pbo 和 vehicle.pbo 的預設名稱保持不變。主專案匯出會根據模組與主模組識別名稱產生唯一的內部 addon 識別名稱。公開類別、插槽 ID 與材質位元組保持不變；內部依賴及資源路徑會更新。重新開啟並儲存舊專案，匯出至新資料夾，簽署新 PBO，並在伺服器與用戶端取代舊檔案。保持主模組識別名稱不變，並更新引用舊 addon 名稱的外部依賴。

## RC13 — 修正匯出後顏色與貼花消失

RC13 恢復最終 PBO 中材質與貼圖的原生路徑分隔符號，包括共用與分割的貼圖。已儲存的設計、類別名稱、內部 addon 識別名稱及貼花位置皆保持不變。先備份專案，再開啟及儲存，匯出至空白資料夾，必要時簽署新 PBO，並在伺服器與用戶端完整取代舊檔案。生成新物品，確認背包欄位、穿戴與遊戲世界中的外觀。若仍缺少貼圖，請提供最終 PBO 與用戶端 RPT 日誌。
