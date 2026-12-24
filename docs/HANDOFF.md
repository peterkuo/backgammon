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
- 尚未初始化 Git、未提交、未推送、未寫入 `webApps`。
- 下一步：待使用者於區網試玩確認並指示「發布」後，再依規範執行首次 Git 提交與發布流程。
