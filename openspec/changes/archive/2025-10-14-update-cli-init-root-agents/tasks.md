## 1. 實作
- [x] 1.1 重構 `openspec init`，使其無論初次執行或延伸模式皆透過共用輔助邏輯產生根目錄的 `AGENTS.md` 範本。
- [x] 1.2 重新設計 AI 工具選擇嚮導，將「原生支援」與「其他工具」分組顯示，並使該範本成為必選項。
- [x] 1.3 更新 CLI 訊息、範本與設定器，以保持新流程在 init 和 update 指令間同步。
- [x] 1.4 更新單元測試與整合測試，以涵蓋無條件產生的範本及重新分組的提示佈局。
- [x] 1.5 更新文件、README 範例及變更日誌中提及原先採取選擇加入 `AGENTS.md` 經驗的內容。

## 2. 驗證
- [x] 2.1 針對 CLI init/update 測試套件執行 `pnpm test`。
- [x] 2.2 執行 `openspec validate update-cli-init-root-agents --strict`。
- [x] 2.3 執行手動冒煙測試：在臨時目錄執行 `openspec init`，確認範本與分組提示，並以延伸模式再次執行。