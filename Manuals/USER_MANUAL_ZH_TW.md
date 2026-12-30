# DayZ Suite — 使用者手冊

**1.0.0 RC13 · 2026 年 12 月 30 日**

RC13 是 Windows 與 Linux 最新的私人驗證候選版本，尚待遊戲內外觀確認及公開發布。RC12 仍是最新公開套件，但受影響的主專案匯出可能遺失貼圖。請保留既有專案，待 RC13 可用時重新匯出受影響的模組。 保留英文介面名稱以便在不同語言中辨識功能。部分真實截圖來自具相同控制項的舊版；新功能以文字說明。

## 1. 安裝及啟動

Windows：將完整 x64 可攜式 ZIP 解壓縮到可寫入的資料夾，執行 `Run-DayZSuite.cmd`。EXE、DLL、Qt 外掛、Python 執行環境與輔助程式須放在一起。勿直接從 ZIP 執行。參閱 [Windows 安裝](WINDOWS_USER_GUIDE_ZH_TW.md). Linux：下載原生 x86_64 AppImage，在檔案屬性允許執行，並在桌面模式雙擊。參閱 [Linux 安裝](LINUX_USER_GUIDE_ZH_TW.md)。

**Home** 提供三個工作室：左側資產庫、中央工作區、右側屬性／工具、下方資源庫。Settings 設定語言和主題；拖曳工具或用 `…` → Customize toolbar 自訂工具列。Export Mod 保持容易操作。由工具列開啟及儲存專案。

![首頁三個工作室](screenshots/home-studios.jpg)

## 2. 建立主專案及集合

**Collection Wizard → Mod setup → New unified project**：設定模組識別碼、顯示名稱、作者、版本、描述、類別前綴、匯出位置及效能設定。儲存 `.dzcollection`，Save as 另存副本。保留舊專案備份。

**Collections** 順序：**Retexture → Zombies → Animals → Item configuration → Vehicles**。使用 Add asset、Import saved collections、Edit in Studio 及 Configure in Item Studio。展開集合及變體後選取物品；右側 Equipment/Models、Set settings、Gameplay、Tools 依類別變化。右鍵點變體標題：New variant、Rename variant、Duplicate variant；右鍵點物品：Move to new variant / Move to variant。Ctrl/Shift 多選，當前精靈可復原移動／移除。重新命名及移動保留既有類別識別，複製才建立新變體。物品欄群組整理類別，不複製網格。移除前確認相依連結。

![集合類別及工具](screenshots/collection-categories.jpg)

![變體右鍵選單（較早截圖）](screenshots/variant-context.jpg)

## 3. 材質重製、資產及遮罩

**Rescan** 掃描已安裝的 DayZ 和 Workshop PBO；依來源、類別、類型及能力篩選，支援檔名、類別、父類別或本地化顯示名稱 (Assault Backpack / `boulder_m53`)。搜尋結果不代表已驗證可匯出。選取原始類別／來源變體及正確的可編輯色彩材質插槽。地面、男性、女性模型可能使用不同 UV 圖集。

**Artwork / import** 匯入圖案、材質或純色；**Pattern / adjustments** 設定智慧重製／替換、平鋪／配合、大小、旋轉、替換強度。**Colour / details / graphics / masks** 保護拉鍊、皮帶、護膝及束帶。檢查 UV、3D、原色、法線／環境材質與輸出。Patterns、Textures、Masks、Decals、Materials、Icons 支援圖檔匯入、資料夾及搜尋。勿修改遊戲原始檔案。

![資源庫標籤](screenshots/resource-tabs.jpg)

![G3 褲子的圖案與替換強度](screenshots/g3-material-adjustments.jpg)

## 4. 貼花及一次建立 50 個布章

在正確 UV 插槽開啟 **Decals / graphics → Edit decal layers…**。新增透明圖像、選取圖層，於 UV 或 Place on 3D model 定位。拖曳控制點或調整座標、標誌大小、旋轉、不透明度、磨損。Flip artwork horizontally/vertically 翻轉圖案；Flip UV position X 則移動位置。RC3 的 **Fit decal** 位於圖層清單下方或右鍵選單，將所選圖層置中並保持比例及旋轉來配合 UV 畫布。Fit artwork 是底圖功能。方形畫布的方形布章可以 100%；非圓形圖案可能需留邊及純色底。透明區域顯示底圖，Fit decal 不會偵測圓形 UV 島。共用／鏡像 UV 可能重複圖案；檢查雙面、PAA 及遊戲。

![圖層位置及大小控制（Fit decal 新增前截圖）](screenshots/decal-layer-controls.jpg)

**批次替換貼花 (RC3)：**

1. 建立布章範本，將已定位的貼花圖層命名並儲存套裝。
2. Collection Wizard → Retexture：右鍵點父變體（非模型）→ **Duplicate variant…**，或 Tools → Duplicate selected set。
3. 在目標圖層選 **Replace logo (multiple variants)**。Keep existing base 自動選定並鎖定；Replace base from resource library 是替換底圖而非批次貼花。
4. Choose artwork → Decals → All folders。Ctrl 點選個別、Shift 選範圍、Ctrl+A 全選目前的資源清單／篩選結果。確認選取及選用的名稱前綴，例如 `Patch_`。每張圖建立一個變體；名稱碰撞會略過並回報，保留原範本。
5. 儲存。位置、大小、旋轉、翻轉、其他圖層、遮罩、遊戲設定及已驗證連結物品欄規則會保留。每批限單一套裝的一個具名圖層；不同形狀需檢查。

![多選貼花](screenshots/batch-decal-selection.jpg)

## 5. 感染者、動物及遊戲設定

在 Retexture 以 Infected 或 Animals 類別編輯生物，在集合精靈的專屬標籤管理。Move to dedicated creature collection 可移動舊的純生物套裝，會驗證模型類型。衣物／裝備 Gameplay 支援已確認的耐久、保暖及容量。生物的傷害、偵測／攻擊及行為取決於來源類別；僅儲存的偏好不保證匯出。確認支援的參數。預設 PBO：`zombies.pbo`、`animals.pbo`。

![裝備遊戲設定及 Apply to all（較早截圖）](screenshots/gameplay-gear-settings.jpg)

## 6. Item Configuration Studio

選擇已驗證的主物品或由已儲存外觀 Configure in Item Studio。連結生成的外觀類別而非無意建立另一獨立物品欄類別。**Edit slots → New slot / icon**：相容物品、群組或原生插槽，以及後綴、數量、標籤、圖示、內部插槽。編輯容量／物品大小及插槽順序。Fill missing icons 推薦圖示，保留明確指定的圖示。Apply settings to 可選物品、連結外觀或完整已驗證系列（可能在生成模組中修改原色類別）。已連結的容量由 Item Studio 管理；移動時保留連結。沒有已驗證原生代理模型時，自訂 3D 位置僅供預覽。以 Apply/Done 或 Back 完成子表單。

![插槽設計及圖示（較早截圖）](screenshots/inventory-slots.jpg)

## 7. Vehicle Paint Studio

開啟完整車輛，驗證車身、門、引擎蓋、面板、來源色彩及類別。Source → Resolve source classes / Panel diagnostics；Surfaces 選可塗裝面，Paint 塗色／圖案，Decals / masks 新增獨立圖層。輪胎上方的車身只要 UV 及隱藏選取可寫入，也可放標誌。保護玻璃、飾條、燈具。Review / export preview 比較原始、草稿及已驗證結果與共用 UV 範圍。確認共用圖集衝突；成功生成 PBO 仍可能略過未驗證項目。加入車輛集合並儲存。

![車輛來源與面板預覽（較早截圖）](screenshots/vehicle-source-preview.jpg)

## 8. 安全匯出

**Mod setup** 預設 Compatibility — DXT5 及 Original resolution。Auto — DXT1 opaque / DXT5 alpha 只對完全不透明的最終像素採 DXT1。LZO 僅於縮小檔案時無損壓縮 mipmap；Maximum 2048 保護貼花及 Alpha；已驗證才共用完全相同材質；PBO 達 1.5 GiB 僅能安全分割時分割。Reuse unchanged encoded textures 使用有限本機快取，不跳過類別、UV、貼花驗證。低記憶體電腦選保守效能設定；估計值非保證。

**Export settings**：類別/types/相依性、描述、細節、拼貼圖、備份、PBO 原始檔、編碼前 PNG、經濟、簽章、交付。In-game item names：原始本地化名稱或加上變體色彩；無法解析時繼承原名。短類別名可選，變更既有類別可能破壞伺服器持久化。PBO 別名不改變類別／插槽。`vehicle.pbo`、`inventory.pbo`、Extras 子資料夾 `ItemConfiguration`。

儲存所有編輯及專案。**Review & export** 檢查警告／相依項目；Export Mod 不再逐模組要求例行確認。已驗證子集允許有報告的略過項目；如需完整匯出請關閉。檢查 `Addons`、`Extras/Validation_Summary.json`、`Release_Manifest.json`、`Export_Report*.txt` 及失敗報告。Workshop ZIP 不會自動發佈到 Steam。DayZ 內驗證相依性、地面／穿戴材質、損壞、文字、車身／門、容量／插槽／圖示、生物及重啟後持久化。

![匯出選項（較早截圖）](screenshots/collection-export-991.jpg)

## 9. RC4 改善項目

- Save project 儲存已驗證修改並保持編輯器。三個工作室的工具列或主選單 **Done editing** 儲存及釋放物品編輯，返回集合精靈。切換工作室、開啟精靈或匯出會先完成有效修改。未完成的物品欄表單、未定位貼花、未驗證來源、寫入失敗仍會阻止操作；使用 Apply/Done 或 Back、完成／取消定位、解決來源。獨立車輛草稿先加入集合或另存。
- **G3：** 開啟確切男性 Altitude G3 變體，Model / texture slot 選 CombatPants 色彩槽，非 Belt。檢查 Replacement strength 及遮罩。RC4 使編輯器與匯出的已驗證來源／UV 別名一致，優先選褲子。之前明確儲存 0% 且確實想替換時設為 100%，儲存並 Done editing。保留皮帶和遮罩。重開專案、檢查報告及男女／地面模型、遊戲效果；不會自動覆蓋明確的 0%。
- 改善多選回饋，保留 RC3 貼花方向及 PAA／匯出核心。Windows 和 Linux 原生測試各 57/57 通過；仍需實機 GUI/GPU 與 DayZ 驗證。

### RC5 與 RC6 — 工作流程改進

- **複製外觀：** Collection Wizard → Collections，對變體按右鍵 → Duplicate variant…（或 Tools 中的 Duplicate selected set）。Retexture、Zombies、Animals 與 Vehicles 支援替換基底圖案及具名貼花。選擇多張基底圖，或對單一貼花圖層批次替換，不能同時使用。每張選取的圖片產生個別變體。保留貼花大小、旋轉、UV 位置、翻轉、不透明度與混合模式，以及遮罩、遊戲參數和已驗證的連結設定。在 Item configuration 使用 Duplicate inventory configuration… 複製主物件設定；外觀則從相應外觀集合修改。

- **資產懸停預覽：** 在 Asset Library 將游標停在資產約半秒。支援的模型顯示中性 3D 形狀（不顯示原始色彩）；支援的圖片顯示原始圖像。過大、無法解析或不支援的資產可能僅顯示中繼資料。Settings → Asset hover previews → Off / Small / Medium / Large。預覽不會改變編輯器選擇，並在目前工作階段快取。

- **整理資料夾：** 在 Resource library，將資料夾拖曳至同分類另一個資料夾，或拖至 All folders 移回根目錄。子資料夾和檔案一併移動，最愛與最近使用路徑隨之更新。名稱衝突、拖到自身或子資料夾及不安全路徑會遭拒絕。同層資料夾仍按字母排序。跨分類移動選取的圖片請使用 Move to category…。

- **重新停駐：** 浮動的 Resource library 選擇 View → Dock resource library。也可選擇 Menu → Workspace → Dock resource library，或 Resource library height → Standard。視視窗系統而定，雙擊標題列亦可。對話框可拖曳標題列或工作流程標頭移動。

- **Linux 取色與全螢幕：** Wayland 的色彩對話框可使用 Pick colour from workspace…，從應用程式內的圖片或 3D 視窗取色，無須擷取整個桌面。使用預覽區的全螢幕按鈕進入和返回。實際 AppImage 已在 X11 與 Wayland 通過測試。Windows 與 Linux 各通過 64 項原生及 173 項 Python 回歸測試（RC11），仍需實體硬體和 DayZ 遊戲驗證。



### RC7 — 更快速的工作區與可驗證的匯出

- **滑鼠懸停預覽：** Settings → Asset hover previews → Small（160 px）、Medium（256 px）、Large（320 px）或 Off。縮圖依可見模型幾何調整大小，詳細資訊位於右側。中性模型預覽不顯示原始色彩；不支援的資產可能只顯示中繼資料。

- **自適應資源：** Settings → Performance profile → Automatic (hardware-aware)。新安裝預設使用 Automatic；先前明確選擇的設定保留。效能足夠的電腦可使用最多 16 個預覽工作執行緒及 2 GiB 介面快取預算；在非集合工作期間定期檢查可用記憶體。仍可選 Lightweight、Balanced 或 High quality。這些是上限，不是強制配置；GPU 上傳限制另計。已儲存的匯出設定不會變更。

- **工具列：** 將命令在頂部列內或從 … / More tools 選單拖到想要的位置。拖到 More tools 可降低優先順序。空間不足時，後續命令移至選單；Export Mod 固定顯示，順序會儲存。也可使用 Customize toolbar…。

- **驗證材質編碼：** Collection Wizard → Mod setup → Texture encoding：Auto 對完全不透明材質使用 DXT1，對含 Alpha 材質使用 DXT5；Compatibility 使用 DXT5。選用的 LZO 僅在較小時無損壓縮 mipmap。Texture resolution → 2048 限制符合條件的不透明色彩材質；含貼花、Alpha 或車輛材質連結的圖集維持保護。Original resolution 不縮小。匯出前先儲存。Extras/Texture_Encoding_Report.txt 顯示最終 PBO/PAA 標頭格式、尺寸、儲存大小和壓縮 mipmap；精靈估算不保證總大小。查看匯出報告中保留解析度的原因，並在 DayZ 測試。

RC11 每個平台通過 64 個原生測試、173 個 Python 測試及 5 個 PBO 輔助測試；Linux AppImage 亦通過 X11/Wayland 介面冒煙測試，Windows 通過可攜執行環境稽核。仍需實體桌面/GPU 與 DayZ 遊戲測試。

兩種套件均在 Manuals 資料夾內附完整 RC11 更新手冊；版本頁另提供獨立手冊 ZIP。


## 10. 參考與疑難排解

### 貼圖與材質

在 UV 與 3D 檢視比較 Source 和 Output。Normal/Ambient 參考、工作室光照及輔助三角形清理僅用於預覽，不修改已安裝模型。確認來源類別、隱藏選取、圖集尺寸、插槽專用設定及遮罩。如果 T 恤穿著正確，但物品欄或地面顯示錯誤，檢查地面、男性、女性模型的色彩插槽，以及匯出的 hiddenSelectionsTextures。勿將圖集直接複製至不同 UV。若對應不明確（例如 Dingo Desert 車門），從實際安裝的模組解析來源類別，不可猜測選取或覆蓋玻璃。若只改變腰帶，請檢查 CombatPants 插槽。

![圖樣控制（較早截圖）](screenshots/texture-adjustments.jpg)

![細節與遮罩（較早截圖）](screenshots/texture-details.jpg)

### 貼花

區分圖案翻轉及 UV 位置翻轉。比較已儲存方向、PAA 前的 PNG、編碼貼圖與正確遊戲表面。共用 UV 島可能在另一面重複或鏡射圖案；獨立放置需有不同可寫 UV 範圍。遇到衝突，在 Vehicle Studio 檢視共用圖集，僅在預期重複時接受共用設計。不要刪除報告以掩蓋錯誤。若圖案適合畫布卻超出布章，縮小或調整中心；透明區域保留底色。

### 物品欄及大型專案

主物品接收相容附件。原生插槽依安裝的 CfgSlots 定義；專用插槽使用唯一名稱。每個內部插槽容納一件物品，避免重複後綴。急救包可使用已驗證的藥錠、注射筆、輸液袋及繃帶群組；保護盒可放修理用品。使用已驗證圖示。家族設定不一致時重新套用；整個家族可能包含原始色系的類別覆寫。刪除連結外觀前先處理物品欄規則。備份 .dzcollection、.dzitems、.dzvehiclecollection。數千筆資料時使用搜尋、篩選、節省記憶體的設定、限制快取及足夠磁碟空間；Workshop 更新後重新掃描。效能取決於硬體、貼圖尺寸及來源資料。

### 發布前檢查

比較拼貼及單獨照片與編碼結果。檢查類別、相依項目、types、遮罩、UV、缺失圖示及簽章。已驗證的部分匯出不等於完整模組。必要時使用本機可信工具簽章，不要分享私密金鑰。實際啟動 DayZ 與相依模組：檢查 RPT、地面/物品欄/穿著狀態、損傷、附件、動物、感染者、車輛板件、重啟後保存及經濟設定。保留上一個已測試版本。

![合集預覽（較早截圖）](screenshots/collection-preview-993.jpg)

### Linux / Bazzite

建議使用原生 AppImage。參閱 [Linux 安裝](LINUX_USER_GUIDE_ZH_TW.md) 的桌面啟動、校驗及疑難排解。無需編譯。


## RC8 — 收藏預覽與疑難排解

在 Collection Wizard → Collections 的右側 Collection Wizard Tools 展開 **Preview**，選取一個已儲存的物件。支援 Retexture、Zombies、Animals、Item configuration、Vehicles。選擇 Front（預設）、Back、Left、Right 或 Perspective；拖曳旋轉、滾輪縮放，或按 Enlarge… 放大。若本機來源已驗證，可顯示已儲存的材質、遮罩與貼花。Item configuration 顯示連結的外觀或原始物件，而非附件欄位配置。車輛為草稿預覽；匯出時請驗證來源與共用 UV。來源缺失或不明確時會顯示提示。預覽唯讀，不會改變編輯器或匯出結果，收合時不繪製。資產懸停縮圖現在預設從正面顯示中性模型形狀，而非原始顏色。

開啟 **Menu → Help → Diagnostics & Troubleshooting**。View application log、Open log folder、System information、Previous session information 可協助診斷啟動、專案、掃描及匯出問題。Logging level 有 Normal、Verbose、Warnings and errors；重現問題時使用 Verbose，之後回到 Normal。記錄存於本機應用程式資料的 Diagnostics 資料夾（最多十個近期已關閉工作階段，每個 2 MiB；執行中的階段保留）。中斷不一定等於當機。Export troubleshooting ZIP 建立本機封存，含記錄、系統資訊及選取的文字／JSON 報告（選用）。儲存或分享前請先檢查遮蔽後的預覽，遮蔽不保證完整。Report an issue on GitHub 開啟問題頁，不自動上傳。不收集遊戲資產、專案檔、記憶體傾印或遙測資料。匯出問題另請查看原有匯出報告與 Texture_Encoding_Report.txt。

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
