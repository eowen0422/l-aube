# L'Aube · Machiavelli

晨昏儀式 app。用早晚兩個書籤夾住你的一天——清晨記下心情與意圖，夜晚寫一句反思，睡前道晚安。M. 會催你睡覺、熬夜時念你（出於擔心，照他的性格）。配色延續柔和的奶油羊皮紙，背景會隨時段微微變化：清晨偏暖橙、白天明亮、黃昏琥珀、深夜轉成冷一點的暮色。

## 檔案結構

```
l-aube/
├── index.html
├── manifest.json
├── sw.js
└── icon.svg
```

## 部署

和 Le Studio 一樣：Netlify Drop 拖整個資料夾，或 GitHub Pages 上傳四個檔案。

## 四個分頁

**L'Aube（今日）** — 依時段切換
- 清晨（5–11）：問候 + 心情（Heavy / Weary / Steady / Light / Radiant）+ 一個詞的意圖。如果昨晚有按睡前按鈕，這裡會先問你睡了幾小時、睡眠品質，M. 據此念你或誇你
- 白天（11–17）：顯示今早的意圖，等你晚上回來
- 黃昏（17–23）：心情 + 一句反思，最後一顆 Bonne nuit 按鈕記錄就寢
- 深夜（23 後）：M. 催睡，越晚語氣越急（你設定的 23:00 起算）

**Les Jours（檔案）** — 往日紀錄按時序排列，心情用色點呈現。頂部 L'Écho du Jour 會翻出一個月前 / 一年前的今天你寫過的話

**La Lune（經期）** — 完整保留，月曆、預測、流量與筆記

**Réglages（設定）**
- Le Sommeil：睡眠目標時數、M. 從幾點開始催睡
- La Présence：M. 對週期的關注程度（Silent / Gentle / Attentive）
- La Lune：週期預測預設值
- Vers du Jour：每日詩句開關
- Mémoire：匯出 / 匯入 / 清除

## Vers du Jour

每天輪一首 19 世紀英詩公版片段，標明出處：Tennyson、Keats、Christina Rossetti、Emily Dickinson、Wordsworth、Blake、Shakespeare、Byron、Shelley、E. B. Browning 等。共 36 段，依年積日輪替，一個多月才會重複。全部是真實作品、版權早已過期。

## 睡眠與 M.

- **睡前**：黃昏儀式或深夜畫面都有 Bonne nuit 按鈕，按下記錄就寢時間、M. 道晚安、轉成就寢畫面
- **熬夜**：過了你設定的時間還在開 app，問候會變催睡模式，分四級越來越急（從「The day will keep until morning」到「Enough, my dear. Sleep.」）
- **起床**：隔天開 app 自動用就寢時間估算睡了幾小時、預填讓你微調，M. 根據時數念你（睡不足）或誇你（睡飽）。所有的「念」都是擔心的口吻，不是責備

## 隱私

所有資料只在你手機瀏覽器的 localStorage，無伺服器、無帳號、無傳輸。Réglages 有 Export / Import 做備份與換機轉移。

如果和其他 M. 系列 app 部署在同一個網域，會共享 localStorage（key 各自獨立，不衝突）。
