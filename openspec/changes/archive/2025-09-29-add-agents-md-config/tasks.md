# 實作任務

## 1. 擴展 Init 工作流程
- [x] 1.1 在 `openspec init` 工具選擇提示中新增「AGENTS.md 標準」選項，遵循現有的 UI 慣例。
- [x] 1.2 當選擇此選項時，使用 OpenSpec 標記生成或刷新根目錄下的 `AGENTS.md` 檔案，內容來源為標準範本。

## 2. 強化 Update 指令
- [x] 2.1 確保 `openspec update` 會從最新範本寫入根目錄的 `AGENTS.md`（若無則建立），並且與 `openspec/AGENTS.md` 一同更新。
- [x] 2.2 更新成功訊息與日誌，區分建立與刷新 AGENTS 標準檔案的狀況。

## 3. 共用範本處理
- [x] 3.1 如有必要，重構範本工具，使兩個指令能重複使用相同內容而不重複撰寫。
- [x] 3.2 撰寫自動化測試，涵蓋含有及不含 `AGENTS.md` 的專案之 init / update 流程，確保標記正確運作。

## 4. 文件說明
- [x] 4.1 更新 CLI 規範與使用者文件，說明 AGENTS 標準支援。
- [x] 4.2 執行 `openspec validate add-agents-md-config --strict` 並記錄任何顯著行為變更。