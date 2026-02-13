## 為什麼
Google 正在推出 Antigravity，一種源自 Windsurf 的 IDE，可以從 `.agent/workflows/*.md` 偵測工作流程。現在 OpenSpec 只能為 Windsurf 目錄生成斜線指令（slash commands），因此 Antigravity 使用者無法直接在 IDE 中執行 proposal、apply、archive 等流程。

## 變更項目
- 在 `openspec init` 中新增 Antigravity 作為可選的原生工具，讓它建立 `.agent/workflows/openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`，這些檔案的 YAML 前置資料（frontmatter）只包含一個 `description` 欄位，並擁有 OpenSpec 管理的標準內容主體。
- 確保 `openspec update` 會更新 `.agent/workflows/` 中既有 Antigravity 工作流程檔案的內容主體，但不會建立遺失的檔案，行為與 Windsurf 相同。
- 共享 e2e/template 測試覆蓋，確認產生器能正確寫入目錄、檔名大小寫及前置資料格式，以讓 Antigravity 正確偵測工作流程。

## 影響範圍
- 受影響的規格：`specs/cli-init`、`specs/cli-update`
- 預期變動的程式碼：CLI 的 init/update 工具註冊、斜線指令範本、相關測試