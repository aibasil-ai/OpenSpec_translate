## 為什麼
專案根目錄目前會收到 OpenSpec 代理指令的完整複本，與位於 `openspec/AGENTS.md` 的內容重複。當團隊編輯其中一份但未更新另一份時，文件內容會產生偏差，導致新手輔助工具看到相互矛盾的指引。

## 變更內容
- 在執行 `openspec init` 及後續更新時，持續在 `openspec/AGENTS.md` 產生完整範本。
- 將根目錄下的檔案（視工具選擇為 `AGENTS.md` 或 `CLAUDE.md`）替換成簡短的說明，指出專案使用 OpenSpec 且直接指向 `openspec/AGENTS.md`。
- 新增專用的範本 stub，使初始化和更新流程都重複使用相同的簡易指示內容。
- 更新 CLI 測試及文件，反映新的根目錄訊息，並確保 OpenSpec 標記區塊仍維護未來更新的保護。

## 影響範圍
- 受影響的規格：`cli-init`、`cli-update`
- 受影響的程式碼：`src/core/init.ts`、`src/core/update.ts`、`src/core/templates/agents-template.ts`
- 更新提及根目錄 `AGENTS.md` 內容的資源／說明文件，改指向新的範本 stub 訊息。