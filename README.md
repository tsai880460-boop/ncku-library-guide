# 成圖探索｜原外觀 GitHub Pages 版

本版以使用者提供的原始 HTML 程式碼為唯一基準，保留原版三組 CSS、配色、書架及書脊、活動信封、布局、字體設定及既有知識庫與功能。

## 快速試用
將 `index.html` 解壓縮後直接以 Chrome 或 Edge 開啟，輸入問題並按「送出」或 Enter。

## GitHub Pages 部署

1. 登入 GitHub，建立或開啟要使用的 repository。
2. 在 repository 根目錄上傳 `index.html`（若已存在，請替換原檔並 commit）。README.md 可選擇上傳。
3. 進入 repository 的 Settings → Pages。
4. Build and deployment 的 Source 選 Deploy from a branch。
5. Branch 選 main，資料夾選 / (root)，按 Save。
6. 等待部署完成後，由 Pages 顯示的網址開啟網站，例如 https://YOUR-USERNAME.github.io/ncku-library-guide/。
7. 重新整理並測試問答：輸入「德國書房在哪？」→ 按送出，再問「那裡要預約嗎？」→ 按 Enter。

本版不依賴原編輯平台的 SDK，也不需安裝 Node.js、npm 或額外伺服器。原始 Google Fonts 網路連結保留，以維持原有字體；離線時由瀏覽器使用備用字體。官方網址與環景功能仍需網路。

## 修改與驗證

- 移除原編輯平台的 bootstrap 與四個 /_sdk/ 外部腳本。
- 用直接 click、keydown 事件處理送出，避免表單提交造成限制；處理中文輸入法 composition 狀態、空白輸入及連按 Enter。
- 特色區域視窗按鈕改為直接關閉，保留原本 CSS 對話框樣式。
- 原始三組 CSS、知識資料、既有應答功能和書架的 28 個書脊程式均保留。
- JavaScript 事件模擬已驗證送出、追問、清除、IME、16 個原有問答及樓層／活動／特色／路線渲染邏輯。
- 未進行真實瀏覽器畫面驗收及 GitHub 實際部署測試。
- 本版維持原有知識庫式問答，未串接付費生成式 AI。活動資料依原始程式碼的查核日期，請定期更新。

