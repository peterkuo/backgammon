# Backgammon 專案知識庫

> 最後壓縮日期：2026-12-25
> 本檔為 `backgammon` 專案專屬知識（純標準 Markdown、隨專案 Git 保存，換任何 AI 皆可無痛接手；壓縮後 ≤ 150 行，不抄錄全域共通規範）。完整規則見 `../webapp-kit/docs/KNOWLEDGE.md`。

## ⚠️ 待裁決衝突／待確認是否過時

- （目前無待裁決衝突；遠端倉 `peterkuo/backgammon` 與 GitHub Pages 已於 2026-12-26 完成建倉上架。）

## 🎯 第一層：願景、憲法與真人原話（神聖不可動區）

> 僅在使用者明確拍板後才可增修或廢止；壓縮時不得自動刪除或改寫。任何 AI 接手前必先完整閱讀此區。

### 專案願景與「為什麼要做」
- 提供一款安靜極簡、免連網即開即玩、對標人類天花板思維與公平防作弊擲骰的 2 人雙陸棋 Web App（輕量 MIT 版）。

### 🏛️ 不可動憲法原則
- 完整對齊 [TWO-PLAYER-GAME-SPEC.md](../../webapp-kit/docs/TWO-PLAYER-GAME-SPEC.md) 強制核對清單（名局打譜、擺殘局、完整存讀棋譜、雙人電腦輔助、依 `opponentLevel` 計算勝率、互動戰況紀錄、統一操作用語與悔棋鐵律、右上角獨立分享鍵與 QR、P2P 4 碼房與觀戰、L1–L6 單調校準）。
- 加倍骰（Doubling Cube）預設關閉（單局制），新局設定提供可選開關。
- 線上 P2P 採純 JS FIPS 180-4 SHA-256 Commit-Reveal 雙方共同擲骰，並附終局可驗證紀錄；送出後可申請悔棋（須經對方同意）。
- 評估列除依 `opponentLevel` 計算勝率 `%` 外，同步顯示標準期望值 `Equity` 與 `G / BG` 機率。

### 🗣️ 真人關鍵原話摘錄（原汁原味保留，公開專案不含個資）
- 「我們提供，使用者可以不用；我們有了不提供，想要的使用者就覺得不貼心。一致的棋類體驗是重要的。」（引自二人對戰共通規範，確立全功能母版對齊原則。）

## 💡 第二層：給人看的技術真相與決策依據（消滅 AI 黑盒）

> 用白話記錄「AI 知道、但真人未必清楚」的平台限制、隱藏假設、技術取捨代價與未來升級選項。

- `2026-12-25`｜**輕量純 JS 版 vs. 特級大師版定位**｜本專案採 MIT 純 JS（`2-ply 21 骰` + 精確收子 DP，單檔離線約 `284 KB`、秒開零負擔），尚未搭載數 MB 之神經網路權重；若追求 GNU Backgammon 職業級棋力，改用姊妹版 `backgammon-master`（GPL-3.0-or-later）。
- `2026-12-25`｜**Zero CDN Drift 與 P2P 外部腳本邊界**｜單機對弈、打譜、擺殘局、QR 與 `offline.html` 皆 100% 零外部請求；唯獨使用者**主動點選線上 P2P 開房／進房**時才會動態載入 `unpkg.com/peerjs@1.5.4` 信令腳本，因此斷網仍不影響核心遊玩，但未來若要完全去外部依賴，需另行內嵌或自託管 PeerJS client。
- `2026-12-25`｜**`localStorage` 版本化與安全降級**｜存檔採 `schemaVersion: 2` 並向後相容 `v001`；所有讀寫包 `try/catch` 並驗證棋子守恆（黑白各 15 子），若讀到損毀 JSON 或無效主題會自動安全降級回標準開局與胡桃木主題，避免白屏。
- `2026-12-25`｜**`offline.html` 靜態契約與自救重載**｜`verify.mjs` 禁止 `offline.html` 出現字面 `location.reload`、`fetch(`、`serviceWorker`；錯誤逃生條改用 `location.assign(location.href)` 與內建狀態重設，兼顧瀏覽器與 `file://` 單檔安全。
- `2026-12-25`｜**本機 GitHub CI 覆蓋範圍**｜`.github/workflows/verify.yml` 納入靜態/離線檢查、6 道審計與 AI 等級校準三套必過腳本；目前未隨 repo 提交 Playwright 煙霧測試，以維持 CI 零外部瀏覽器下載失敗風險（本機每次發布另以無頭 Edge 實測）。

## ⭐ 第三層：核心決策與踩坑解法（按重要度排序）

### 關鍵決策（為何這樣做）
- `2026-12-27`｜**對齊象棋母版：桌機左欄 100% 純棋盤滿版（`v005`）**｜桌機（`≥901px`）左欄 100% 只留棋盤從視窗頂撐到底（`100dvh` ＋ `container-type: size` ＋ `min(100cqw, calc(100cqh * var(--board-ratio)))`），頂部列／狀態列／擲骰列／評估／棋譜／操作列全收右欄；手機（`≤900px`）用 `.side-col { display: contents; }` ＋ `order` 保持黃金單手拇指區順序。未啟用加倍骰時收窄左側空槽為 `viewBox="0 0 706 560"`，並加最近一手起訖點高亮與全域 `[hidden] { display: none !important; }`（已立案 `R107` rev 2 推動寫入棋類憲法）。
- `2026-12-25`｜**雙軌 R053 分享入口**｜保留右上角 `#quickShareBtn` 開啟完整分享彈窗（符合象棋母版憲法），並於彈窗頂端新增 `#shareAppBtn`、於結算時主畫面顯示高動機 `#shareResultBtn`，優先呼叫 `navigator.share`、不支援時降級複製乾淨正式網址並顯示 1.8s 不擠動版面 Toast。
- `2026-12-25`｜**防禦性 DOM 與 Design Tokens**｜全站改用 `--bg`、`--surface`、`--ink`、`--accent`、`--line`、`--radius`、`--tap-min: 44px`、`prefers-reduced-motion` 與 `createElement`/`textContent` 渲染（移除動態資料之 `innerHTML`），杜絕 XSS 與手機誤觸。

### 踩坑與解法（防重踩）
- `2026-12-25`｜**複製自 `xiangqi` 之殘留識別符**｜`site.js`、`versions.js` 與 `tools/history.mjs` 原先殘留 `xiangqiCanApplyUpdate`、`'/xiangqi/'`、`xiangqi-*.html` 與 `archive:xiangqi:`；已全數改為 `backgammon`（或讀 `SITE_CONFIG.slug`），防止發布後誤記流量與錯標封存檔名。
- `2026-12-25`｜**L5 開局 `3-1` 漏搶 5 點（Gate 3 回歸失敗）**｜`ai.js` `blotPassive` 只罰對方半盤 12 格單子，導致 `3-1` 開局平手錯選 `24/21 24/23`；補入極小全盤單子平手權重（`+0.01`）後恢復必走 `8/5 6/5` 且維持 L1–L6 階梯校準全綠。
- `2026-12-25`｜**雙骰合法步生成必用 4 層 BFS**｜DFS 搭配單調起點剪枝會在白子高→低移動與連續跨格時遺漏合法步（已由 2,000 局差分測試捕獲）；改採 4 層 BFS 依 `boardKey` 去重後 100% 精確且黑白鏡射完全對稱。
- `2026-12-25`｜**6 格 Bear-off DP 防快取抖動**｜6 格 ≤15 子狀態數達 54,264，設 40,000 上限清快取會引發反覆重算；限定雙方 ≤8 子進入精確 DP（至多 3,003 狀態，<3ms 零抖動），其餘由競速模型即時評估。
- `2026-12-25`｜**`qr.js` 全域匯出名稱**｜原 `xiangqi` 版本宣告 `const XiangqiQR`，須改為 `window.QrEncode = (() => { ... })()`，避免靜默空白 QR。

## 📥 第四層：近期討論收件區（待壓縮）

- `2026-12-27`（v006 / Wave 1 金絲雀 v2+R163）：修復 `.board-stage { flex: 1 1 0; }` 在手機直向塌陷成 `0px` 遭 `#turnControls`/`#moveLog`/`#playBar` 疊蓋 `293px` 之嚴重破版（改為 `flex: 0 0 auto`＋`#moveLog` 吃彈性剩餘高度＋`#playBar` 貼底 `48px`），並將 `#language` 收進「？」消除 `header-language-select` 警告且頂列縮為 `44px`；實作 R163 護眼背景色票＋自訂 WCAG 對比推導（保留既有木盤主題）、`#evalBar` 細長勝率條、猜招 ±3% 好手同認與 `?challenge=1`、賽後 3 大失誤覆盤＋`backgammon.mistakes`、Pointer 拖曳上偏 `30px` 及新局 3 秒確認。另投遞 `R164`/`R165`/`R171` 助後續 31 款棋類避坑。
