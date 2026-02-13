## 為什麼
OpenSpec 目前僅在團隊於 `openspec init` 階段明確選擇「AGENTS.md standard」工具時，才會建立根目錄層級的 `AGENTS.md` 範本。跳過勾選該選項的專案則不會得到受管控的範本，導致非官方助理（如 Copilot、Codeium 等）缺乏切入點，而隨後執行的 `openspec update` 則會無聲無息地建立該檔案，卻沒有上下文。我們需要將這個範本納入初始化流程，明確工具選擇體驗，並維持更新工作流程的一致性，讓每位隊友從第一天起都能獲得正確的指引。

## 變動內容
- 更新 `openspec init`，使根目錄的 `AGENTS.md` 範本（首次執行及延伸模式）會始終被建立，並從共用工具取得範本，而非與工具選擇綁定。
- 重新設計 AI 工具選擇精靈，將選項區分為「原生支援」（Claude、Cursor、OpenCode 等）與資訊性「其他工具」區塊，說明始終啟用的 `AGENTS.md` 轉接機制。
- 調整 CLI 規範、提示訊息及成功訊息，以反映新的分類，同時保持延伸模式行為一致。
- 更新自動化測試與測試樣板，涵蓋無條件建立範本及重新設計的提示流程。
- 刷新文件和入門範例，不再描述範本為選用項目，改以新分組方式說明。
- 確保 `openspec update` 持續對齊 `openspec/AGENTS.md` 與根目錄範本，並記錄預期行為，以便不匹配設定能自動修復。

## 影響範圍
- 受影響規範：`cli-init`、`cli-update`
- 受影響程式碼：`src/core/init.ts`、`src/core/config.ts`、`src/core/configurators/agents.ts`、`src/core/templates/agents-root-stub.ts`、`src/core/update.ts`、`test/core/` 下相關測試
- 文件與資源：README、CHANGELOG，以及任何涉及選擇「AGENTS.md standard」選項的設定指南