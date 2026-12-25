# 專案交接 — Backgammon (`backgammon`)

## 目標與使用情境
- 全裝置靜態 PWA（桌機雙欄 `1280×800`、手機單欄 `390×844`），對標 `xiangqi` 憲法 9 項清單。
- 版本：`v001`（MIT License，未提交、未發布）。

## 使用者已確認偏好與決策
- 標準 24 格規則（吃單子進 Bar、必先由 Bar 進場、雙骰 4 步、必用完最多骰／僅用一顆時必用大點、內盤全收齊始可收子、1×/2×/3× 計分）。
- 加倍骰預設關閉，於「新一局」彈窗提供可選開關。
- 線上 P2P 採純 JS FIPS 180-4 SHA-256 Commit-Reveal 共同擲骰（附「公平擲骰驗證紀錄」彈窗）；送出後可申請悔棋（須經對方同意）。
- 單人對 AI 之「◎ 評估」依 `opponentLevel` 調整預期勝率，並同步顯示標準 `Equity` 與 `G / BG` 機率。

## 檔案分工與離線單檔
- `engine.js`：規則引擎、4 層 BFS 雙骰生成、XGID / GNUBG Position ID / 文字棋譜匯入匯出、6 格單邊精確 Bear-off DP（≤8 子即時精算）。
- `ai.js`：L1–L6 校準階梯（L4–L6 100% 確定性，L6 採 2-ply 21 骰 Expectiminimax + 精確 Bear-off DP）。
- `pvp.js`：PeerJS WebRTC 4 碼房＋最多 8 人唯讀觀戰＋純 JS FIPS 180-4 SHA-256 Commit-Reveal。
- `classics.js`：14 題開局定式、戰術與殘局題庫。
- `offline.html`：約 `267 KB` 單檔離線版（`node tools/offline.mjs` 產製）。

## 本機預覽與驗證結果
- 區網預覽：`http://192.168.1.25:4213/`
- 6 道品質驗收：`tests/audit-all.mjs` 5/5 PASS（2,000 局差分、不變量與對稱、AI 回歸、12/12 隔離突變 KILLED、P2P 與 SHA-256 對抗）；`tools/verify.mjs` 8/8 PASS。
- L1–L6 校準：`tools/calibrate-levels.mjs`（50 局配對同骰）全綠燈：L2>L1 66%、L3>L2 78%、L4>L3 68%、L5>L4 78%、L6>L5 66%；L6 P95 = 14.1ms。
- 雙視窗 E2E（Edge Headless `1280×800` & `390×844`）：0 Error、0px 溢出、QR `<svg>` 180×180 實機渲染、XGID 匯入／評估／打譜／擺殘局全數過關。

## Git / 發布狀態與下一步
- **本機 Git（已完成）**：已建立獨立儲存庫、`main` 分支，首次提交 `v001`（`6afc4a35aa551736f6674bb934036dfde515193e`，已補齊 `sitemap.xml`、`history/index.json`、`tools/publish.mjs` 並通過 `verify.mjs` 8/8）。
- **本機測試清單（已完成）**：已登記 `backgammon`（「雙陸棋」）並完成 `webapp-kit/tools/catalog.mjs --refresh` 更新 `webapp-kit/webApps.html`。
- **GitHub 遠端／Pages／公開目錄 `webApps`（受限暫停，待冷卻續跑）**：因同時間多專案批次建倉觸發 GitHub `createRepository` 頻率上限（`You have created too many repositories, too quickly`），尚未建倉與推送。待冷卻後執行以下指令即可接續完成建倉、Pages 啟用與 `webApps` 同步（沿用 `v001` 不加號）：
  ```powershell
  cd C:\projects\webApp\backgammon
  gh repo create peterkuo/backgammon --public --source=. --remote=origin --push --description "Calm offline 2-player Backgammon Web App with 6-level 2-ply AI, exact Bear-off, XGID/GNUBG import, study mode, and SHA-256 Commit-Reveal fair online dice." --homepage "https://peterkuo.github.io/backgammon/"
  gh api -X POST repos/peterkuo/backgammon/pages -f build_type=legacy -f "source[branch]=main" -f "source[path]=/"
  cd C:\projects\webApp\webapp-kit; node tools/publish-app.mjs backgammon --sync
  ```

## 補推與公開上架紀錄（2026-12-26）
- **GitHub 儲存庫**：[peterkuo/backgammon](https://github.com/peterkuo/backgammon)（public，`main`）
- **正式網址 / Pages**：[https://peterkuo.github.io/backgammon/](https://peterkuo.github.io/backgammon/)（`main` / `/` 已啟用）
- **交付版本**：`v002`（程式提交 `515bb18b88b868479b044040f60a9d9ac2fad120`，純交接紀錄不升版）
- **公開目錄佇列**：已投遞進 `webapp-kit` `directory-queue`，待全批補推完成後合批同步至 `webApps`。
