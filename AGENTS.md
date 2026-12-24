# Backgammon（防作弊雙陸棋，輕量 MIT 版）

- 路徑：`C:\projects\webApp\backgammon`
- 授權：MIT License（作者筆名 `TaiOne`）
- 共通規範：遵守 [webApp/AGENTS.md](../AGENTS.md)、[webapp-kit/AGENTS.md](../webapp-kit/AGENTS.md) 與 [TWO-PLAYER-GAME-SPEC.md](../webapp-kit/docs/TWO-PLAYER-GAME-SPEC.md)。
- 專案例外／決議：
  - 加倍骰（Doubling Cube）預設關閉（單局制），新局設定提供可選開關。
  - 線上 P2P 採純 JS FIPS 180-4 SHA-256 Commit-Reveal 雙方共同擲骰，並附終局可驗證紀錄；P2P 送出後可申請悔棋（須經對方同意）。
  - 評估列除依 `opponentLevel` 計算勝率 `%` 外，同步顯示標準期望值 `Equity` 與 `G / BG` 機率。

## 常用指令
```powershell
node tools/preview.mjs 4213 --lan 192.168.1.25
node tools/offline.mjs
node --test tools/verify.mjs
node --test tests/audit-all.mjs
node tools/calibrate-levels.mjs
```
