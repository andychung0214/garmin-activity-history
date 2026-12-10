# 運動活動歷程網站 — garmin-activity-history

鍾狂的 Garmin 運動活動歷程（2016-07-10 至 2026-09-27，共 693 筆）。
公開網站：https://andychung0214.github.io/garmin-activity-history/

## 內容
- `index.html` — 單頁靜態站：首頁、精選活動、圖表（ECharts）、Leaflet 地圖、活動列表
- `data/activities.json` — 顯示的活動（Q4 規則後，FIT 完整篩選驗證為 528 筆）
- `data/stats.json` — 總數、缺口、隱藏筆數、精選活動
- `data/records.json` — 各類個人紀錄（公路車／跑步／游泳；跑步最快配速僅計 5 公里以上且配速 4:00–10:00／公里，2 筆異常配速排除並列出；游泳含泳池成績，泳池活動無 GPS 軌跡僅列成績）
- `data/tracks/*.geojson` — 每筆活動獨立軌跡檔，檔名為內部 ID（a001–a528），點選才載入；座標 6 位小數、抽稀至 ≤600 點
- `.nojekyll` — 停用 GitHub Pages 預設 Jekyll

## 資料處理（不在 repo 內）
- 來源：Garmin 整帳戶匯出 `summarizedActivities.json` ×3、原始 FIT 在 `DI-Connect-Uploaded-Files/UploadedFiles_0-_Part1.zip`（5,701 FIT＋7 GPX）
- 篩選：逐檔讀 file_id 只留 type=activity，再取 session，以開始時間（UTC＝startTimeGmt）＋距離一對一匹配摘要檔；檔名數字不可用，email 前綴已去除，原始 FIT 絕對不進 repo
- 顯示規則：隱藏無 GPS 活動，低於 1 公里也隱藏
- 地點：以 GPS 起點判定，台灣照縣市、外國按國家，真實＋虛擬都算；判定不到歸「其他」
- 缺口：2021 年 0 筆；2026 年資料只到 2026-09-27

## 部署
GitHub Pages，從 main 分支根目錄部署，Enforce HTTPS，資源用相對路徑。
本機預覽：`python3 -m http.server` 後開 `http://localhost:8000/`
