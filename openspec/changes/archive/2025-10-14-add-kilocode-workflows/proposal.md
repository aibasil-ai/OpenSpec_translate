## 為什麼
- Kilo Code 執行「斜線指令（slash commands）」是透過從 `.kilocode/workflows/`（或全域的 `~/.kilocode/workflows/`）載入 markdown 工作流程，當使用者輸入 `/workflow-name.md` 時執行，使專案本地的工作流程檔案成為我們已為其他工具提供的斜線指令檔案的對應物。  
  ([Workflows | Kilo Code 文件](https://kilocode.ai/docs/features/slash-commands/workflows))
- 這些工作流程是純 markdown，包含逐步指令，可以呼叫內建工具和 MCP 整合，因此重用 OpenSpec 共享的 proposal/apply/archive 內容段，能保持助理間行為一致，無需重新創作內容。
- OpenSpec 已能在 `init`/`update` 時偵測已設定的工具並更新標記包裹的檔案；將同一機制延伸至 `.kilocode/workflows/openspec-*.md`，確保 Kilo Code 能與唯一真實資料來源保持同步。

## 變更內容
- 在 `openspec init` 的工具選擇器中新增 Kilo Code，具備「已設定」的偵測功能，並包含延伸模式的相關連接，讓團隊能刷新 Kilo Code 資源。
- 實作 `KiloCodeSlashCommandConfigurator`，建立 `.kilocode/workflows/openspec-{proposal,apply,archive}.md`，確保工作流程目錄存在，並以 OpenSpec 標記包裹共享內容（不需要 front matter）。
- 教會 `openspec update` 僅刷新已存在的 Kilo Code 工作流程，使用共享斜線指令範本。
- 更新文件、發行說明與整合測試，以涵蓋新工作流程支援，與 Claude、Cursor、OpenCode 及 Windsurf 一同說明。

## 影響範圍
- 規格：`cli-init`、`cli-update`
- 程式碼：`src/core/config.ts`、`src/core/configurators/(registry|slash/*)`、`src/core/templates/slash-command-templates.ts`、CLI 工具摘要相關連接
- 測試：init/update 工作流程覆蓋、`.kilocode/workflows/` 中標記保留的回歸測試
- 文件：README / CHANGELOG 更新，宣傳 Kilo Code 工作流程支援