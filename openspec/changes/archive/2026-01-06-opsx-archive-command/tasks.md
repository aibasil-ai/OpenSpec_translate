## 1. 建立 Slash 指令

- [x] 1.1 建立 `.claude/commands/opsx/archive.md`，並撰寫技能定義
- [x] 1.2 新增 YAML 頭資訊（name、description、category、tags）
- [x] 1.3 實作變更選擇邏輯（若未提供則提示選擇）
- [x] 1.4 實作使用 `openspec status --json` 檢查產物完成狀態
- [x] 1.5 實作任務完成狀態檢查（解析 tasks.md 中 `- [ ]`）
- [x] 1.6 實作 spec 同步提示（檢查 specs/ 目錄，提供 `/opsx:sync` 指令）
- [x] 1.7 實作歸檔流程（移動至 archive/YYYY-MM-DD-<name>/）
- [x] 1.8 為成功／警告案例新增輸出格式

## 2. 重新產生技能

- [x] 2.1 執行 `openspec artifact-experimental-setup` 重新產生技能
- [x] 2.2 確認技能出現在 `.claude/skills/` 目錄中

## 3. 測試

- [x] 3.1 測試 `/opsx:archive`，完整變更（所有產物、所有任務完成）
- [x] 3.2 測試 `/opsx:archive`，產物未完成（確認顯示警告）
- [x] 3.3 測試 `/opsx:archive`，任務未完成（確認顯示警告）
- [x] 3.4 測試 `/opsx:archive`，有變更規範（確認顯示同步提示）
- [x] 3.5 測試 `/opsx:archive`，未提供變更名稱（確認顯示選擇提示）