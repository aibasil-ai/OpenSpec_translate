## 1. CLI 連線
- [x] 1.1 在 `openspec init` 中加入可選的 AI 工具 Kilo Code，包括「已配置」偵測及成功摘要。
- [x] 1.2 與其他斜線指令工具一起註冊 `KiloCodeSlashCommandConfigurator`。

## 2. 工作流程生成
- [x] 2.1 實作配置器，使其（如有需要）建立 `.kilocode/workflows/`，並寫入帶有 OpenSpec 標記的 `openspec-{proposal,apply,archive}.md`。
- [x] 2.2 重複使用無前置說明的共用斜線指令內容；確認結果檔案保持純 Markdown，無額外元資料。

## 3. 更新支援
- [x] 3.1 確保 `openspec update` 會更新現有的 Kilo Code 工作流程，但跳過不存在的工作流程。
- [x] 3.2 新增回歸測試以確認標記內容在更新時是取代而非重複。

## 4. 文件
- [x] 4.1 更新 README / 文件，註明支援 Kilo Code 工作流程及其路徑（`.kilocode/workflows/`）。
- [x] 4.2 若適用，於 CHANGELOG 或發行說明中提及該整合。