# Bingo Bingo 即時版：GitHub Pages + Cloudflare Worker（無 Render）

## 架構與功能
- GitHub Pages：靜態網頁，直接提供近 10 期 10×8 號碼卡片、熱門冷門、候選 20 號碼、橫列直行分布。
- Cloudflare Worker：前端 API Proxy，查詢台彩官方 BingoResult API，處理跨網域請求。
- 網頁載入立即更新，每 60 秒自動查詢；按「立即更新」即刻發請求。
- 驗證期別與 20 個不重複的 1–80 號碼；失敗顯示錯誤，瀏覽器保留上次成功快取。

## 1. 建 GitHub Pages
1. GitHub 建立 Public repository，例如 `bingo-bingo-live`。
2. 解壓 ZIP，將根目錄所有檔案上傳至 repository 根目錄，確認 `index.html` 不要被包在第二層資料夾。
3. Repository → Settings → Pages。
4. Source 選 `Deploy from a branch`，Branch 選 `main`，Folder 選 `/(root)`，按 Save。
5. 等待部署完成，網站網址為 `https://你的帳號.github.io/bingo-bingo-live/`。

官方 Pages 說明：https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## 2. 建 Cloudflare Worker API
1. 登入 https://dash.cloudflare.com/
2. Workers & Pages → Create → Worker → Deploy（介面文字可能略有不同）。
3. 建立 Worker 後選 Edit code。
4. 將本專案 `worker/index.js` 全部貼入，Save and Deploy。
5. Worker 提供 `https://你的worker.你的子網域.workers.dev`，API 完整路徑加上 `/api/bingo`。
6. 用瀏覽器打開 Worker API URL，成功時應回傳 JSON，含 `ok:true` 和 `draws`。

Cloudflare Fetch 文件：https://developers.cloudflare.com/workers/runtime-apis/fetch/

## 3. 把 Worker URL 接到 GitHub 網頁
1. Repository 打開 `index.html`，按 Edit。
2. 找到 `const WORKER_URL='https://YOUR-WORKER-NAME.YOUR-SUBDOMAIN.workers.dev/api/bingo';`
3. 改成你的實際 Worker URL，例如 `https://my-api.username.workers.dev/api/bingo`。
4. Commit changes，等待 Pages 部署。
5. 開啟 Pages 網址，按「立即更新」確認。

## 4. 重要限制
Worker 能改善前端 CORS 並集中查詢，但不能繞過台彩對 Cloudflare IP 的封鎖。若官方 API 回 403、改版或當日回傳不足 10 期，頁面會報錯且保留上次成功資料；不能保證官方永遠允許請求。需以台彩官方結果頁核對新期號與號碼。
台彩官方結果頁：https://apislb.taiwanlottery.com/lotto/result/bingo_bingo/

統計與候選號碼僅供歷史資料分析，不保證提高中獎機率。
