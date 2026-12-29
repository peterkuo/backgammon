# 專案交接 — Backgammon (`backgammon`)

## 目標與使用情境
- 全裝置靜態 PWA（桌機左側 100% 純棋盤滿版、右側收齊所有控制列，對齊象棋母版；手機單欄直式 0px 溢出）。
- 版本：`v006`（MIT License，已建倉並啟用 GitHub Pages）。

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

## 審查意見修繕紀錄（`v003`，2026-12-26）
- **修繕依據**：`docs/REVIEW.md`（原評分 79）Top 3 升級與關鍵 Bug 修補：
  1. **P2P `noMoves` 斷步同步漏洞**：`finishCommitTurn()` 改以明確 `opts.fromRemote` 判斷是否發送 `turn-commit`，修復無合法步自動跳過回合時漏傳封包導致雙邊卡死；線上模式點 `#newGameBtn` 時同步安全斷房並切回單人模式；線上認輸按鈕加入 3 秒二次點擊防誤觸確認（R099）。
  2. **研究模式「猜這步」閉環**：開啟 `#studyGuessBtn` 時隱藏 `#studyNote` 正解，改以互動骰盤讓玩家於棋盤走完該手（支援多骰直達與撤回單步），自動比對題庫正解並顯示與正解之 Equity 差距；答錯保留重試狀態、答對推進下一步。
  3. **單人 AI 悔棋與多骰一鍵直達＋快捷鍵**：AI 模式點 `Undo` 直接退回人類可操作回合避免卡在 AI 凍結態；`engine.js` 新增 `getCompoundTargets()` 支援單子 2–4 顆骰複合路徑高亮與一鍵直達；新增 `Space`（擲骰／確認）、`Z` / `Ctrl+Z`（撤回單步／悔棋）、`Esc`（取消選子）、`← / →`（打譜上下步）快捷鍵。
  4. **介面減法與視覺止抖**：固定棋盤 1–24 點號依底部視角（`flipped`）不再隨換手閃跳並補上極淡行進箭頭；`#evalSpeedSelect` 移入 `#evalPanel` 標題列內（開啟評估才顯示）；`#quickShareBtn` 精簡為純分享／QR／戰報視窗（終局戰報附手數、吃子數與 SHA-256 驗證通過標記），專業 `XGID / GNUBG / 匯入` 收進 `<details>` 進階折疊區（由 `Modes → 存／讀棋譜` 開啟時自動展開）。
- **離線單檔與自動化驗收**：已以 `node tools/offline.mjs` 重建 `offline.html`（`v003`）；`tools/verify.mjs` 8/8 PASS、`tests/audit-all.mjs` 5/5 PASS、`stability-lint.mjs backgammon` 0 error / 0 warn、`stability-smoke.mjs backgammon` 5/5 gates PASS。

## 滿版大棋盤與介面修繕紀錄（`v004`，2026-12-26）
- **核心升級**：
  1. **桌機單屏滿版大棋盤＋手機撐滿寬度**：`style.css` 桌機（`≥901px`）改用 `height: 100dvh; overflow: hidden;`、放寬 `.layout` 至 `max-width: 1800px`，`.board-wrap` 採 `container-type: size` 搭配 `min(100cqw, calc(100cqh * var(--board-ratio)))` 讓棋盤依視窗高寬自動撐至最大且免捲動一屏完整；右欄 `.move-log` 自動填滿剩餘高度、操作列貼底對齊；手機（`≤900px`）收斂左右留白撐滿螢幕寬度。
  2. **動態收窄無效左框**：未啟用加倍骰時自動收窄左側空槽（`viewBox="0 0 706 560"`，開啟加倍骰時展開為 `760×560`），把寬度還給 24 格棋盤與棋子。
  3. **行進方向、`OFF` 標示與上一步移動高亮**：中央 Bar 上下補強清晰方向箭頭（`←` / `→`），右側收子槽空時標示 `OFF`；新增最近一手（或檢視歷史手）起訖點淡金高亮，無須心算 `25 - n` 即可直覺對應電腦走步。
  4. **全域 `[hidden]` 防覆蓋**：補齊 `[hidden] { display: none !important; }`（對齊 `R105`），防止 `inline-flex` 等樣式覆蓋隱藏狀態。
- **跨專案同步與規範提案**：
  - 已透過 `audit.mjs submit` 正式登記共通規範提案 **`R107`**（event `2787`），建議於 `TWO-PLAYER-GAME-SPEC.md` 明文強調棋盤應盡量滿版放大、單屏完整呈現以保護視力。
  - 已透過本機對話通知姊妹版 `backgammon-master`（conversation `50c0e41f-f37b-42a6-acd4-e24933680b62`）同步上述滿版修繕並排查其截圖中頂部語言選單遺失問題。
- **驗證結果**：已重建 `offline.html`（`v004`）；`tools/verify.mjs` 8/8 PASS、`tests/audit-all.mjs` 5/5 PASS、`stability-lint.mjs backgammon` 0 error / 0 warn、`stability-smoke.mjs backgammon` 5/5 gates PASS。

## Wave 1 金絲雀先鋒對齊紀錄（`v006`，2026-12-27）
- **對齊依據**：棋類 `v2` 憲法、`R163` 護眼校準色盤與最新共通規範（`R105`/`R110`/`R115`/`R157`/`R161`）。
- **核心升級**：
  1. **手機直向 390×844 5 層 Flex 重構（徹底修復 293px 疊蓋棋盤）**：修復 `.board-stage { flex: 1 1 0; }` 在手機直向塌陷成 `0px` 導致 `#turnControls`（48px）、`#moveLog`（90px）與 `#playBar`（139px）疊蓋棋盤之嚴重破版，改為 `.board-stage { flex: 0 0 auto; }`、`#moveLog { flex: 1 1 auto; min-height: 0; }`、`#playBar { flex: 0 0 auto; margin-top: auto; }` 6 欄緊湊單排 `48px` 高；並將 `<select id="language">` 收進「？」偏好設定（消除 `stability-lint` 警告、頂列從 `78px` 雙行收斂至 `44px` 單行），預設 AI 模式隱藏 `#modeBadge`。
  2. **R163 護眼背景與功能區同步配色**：於「？」偏好設定（保留既有木質棋盤主題 `#themeSelect`）新增預設暖米白＋5 組護眼高對比色票與自訂 `<input type="color">`（WCAG 相對亮度自動推導 `--surface`/`--surface-2`/`--ink`/`--muted`/`--line`/`--accent`/`--danger`/提示條），深色模式棋盤微降亮度 `0.93` 保清晰度，持久化至 `backgammon.bgTheme`／`backgammon.bgCustom`（18 語系 212 keys 完整）。
  3. **細長勝率條、猜招 v2、賽後覆盤與拖曳手感**：新增 `#evalBar`（桌機左緣 `10px` 垂直／手機上緣 `4px` 水平，零版面跳動）與 `?` 勝率依據說明；猜招支援 **±3% 勝率好手同認**與 `#shareChallengeBtn`（`?study=<id>&challenge=1` 不破梗直進猜招）；終局手動觸發「覆盤找 3 大失誤」（迷你 SVG 勝率曲線＋點擊跳步）並寫入 `backgammon.mistakes`（`#studyDialog` 新增 `Mistakes` 分頁）；`#boardSvg` 補齊 Pointer 拖曳雙模式（觸控上偏 `30px`、放大 `1.15x`）；進行中點 `#newGameBtn` 加入 3 秒二次確認防誤觸（R099）。
  4. **金絲雀跨案提案**：已免詢問送出 **`R164`**（`id=2960`）、**`R165`**（`id=2961`）、**`R171`**（`id=2967`）。
- **已驗收項目（`v006`）**：
  - `node tools/offline.mjs`：重建 `offline.html`（`v006`）PASS。
  - `node --test tools/verify.mjs`：**8/8 PASS**（18 語系 212 keys）。
  - `node --test tests/audit-all.mjs`：**5/5 PASS**（2,000 局差分、不變量對稱、AI 回歸、12/12 隔離突變 KILLED、SHA-256 對抗與觀戰隔離）。
  - `stability-lint.mjs backgammon`：**0 error(s), 0 warn(s)**。
  - `stability-smoke.mjs backgammon`：**8/8 gates PASS**。
  - 無頭 Edge CDP E2E（含 R115 `Browser.setDownloadBehavior: deny`）：0 error；桌機 `1280×800` `#evalBar` 顯示且 `boardShift=0px`、R163 深茶木與自訂 `#112233` 實機生效（`dialog` 同步深色、`--ink: #f2f0eb`）、QR `<svg>` 渲染可見、`#language` 不在 `<header>`、`#otherApps` 在 `?`；手機 `390×844`（預設 / `de` / `ar` RTL）0 溢位、頂列 `44px`、狀態→棋盤間距 `5px`、棋盤與 `#playBar`/`#turnControls`/`#moveLog` **0px 重疊**、底部按鈕 `48px`、開評估 `0px` 位移；`file://` `offline.html` 6 色票正常載入。
- **下游同步提醒**：本輪異動 UI 與 18 語系（未改 `engine.js` / `ai.js` / `pvp.js`），請協調者後續安排 `../backgammon-master` 單向同步。

## 象棋母版對齊：左欄 100% 純棋盤滿版重構（`v005`，2026-12-27）
- **核心升級**：徹底對齊 `xiangqi` 桌機雙欄架構——桌機（`≥901px`）左側 **100% 只放棋盤**（從視窗頂部撐到最底，徹底移除棋盤上方的頂部列／狀態列與下方的擲骰列），所有控制項（`.topbar`、`.status-bar`、`#pvpConsentBanner`、`#turnControls`、`#evalPanel`、`#moveLog`、`#playBar`、`#setupBar`、`#studyBar`）統一收入右側固定寬度欄（`clamp(304px, 24vw, 360px)`）；手機直向（`≤900px`）透過 `.side-col { display: contents; }` 與 `order` 維持「頂部列 → 狀態列 → 滿寬棋盤 → 拇指區擲骰 → 棋譜 → 操作列」黃金單手順序。
- **規範與跨專案同步**：已將共通規範提案 **`R107`** 升級至 `rev 2`，明文納入「桌機左側 100% 純棋盤、所有控制項收右欄（對齊象棋母版）」；已同步通知 `backgammon-master` 依 `v005` 架構一併調整。
- **驗證結果**：已重建 `offline.html`（`v005`）；`tools/verify.mjs` 8/8 PASS、`stability-lint.mjs backgammon` 0 error / 0 warn、`stability-smoke.mjs backgammon` 5/5 gates PASS。

## v007 回歸檢查

L6 將重新進場的等待代價納入估值，同深度比較候選走法。保留原本 21 種擲骰、配對對局、強制收子及延遲門檻。

## v008 回歸檢查

修復快速評估與復盤的走法排序。顯示的候選均以相同深度計分，按對手等級調整後的期望值排序。快速及深度模式分別精算最多 6 與 12 個候選，保留最多 6 筆推薦。L6 自動走棋維持原有 4 個候選與 21 種擲骰。

## v009 回歸檢查

切桌時撤銷單人 AI，防止舊局干預新局。R252 檢查局面與控制權，保留正常單人回合。
