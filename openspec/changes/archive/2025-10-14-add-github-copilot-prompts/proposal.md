## 為什麼
- GitHub Copilot 支援透過 `.github/prompts/<name>.prompt.md` 的 markdown 檔案來建立自訂斜線命令。每個檔案包含帶有 `description` 標籤的 YAML frontmatter，並使用 `$ARGUMENTS` 捕捉使用者輸入。此格式允許團隊直接在 Copilot 聊天介面暴露精心策劃的工作流程。
- 團隊已經依賴 OpenSpec 來管理 Claude Code、Cursor、OpenCode、Codex、Kilo Code 和 Windsurf 的斜線命令配置。不包含 GitHub Copilot，將迫使開發者手動維護 `.github/prompts/` 中的 OpenSpec prompts，導致內容偏離並破壞 OpenSpec 「單一真實來源」的承諾。
- GitHub Copilot 從儲存庫的 `.github/prompts/` 目錄中發現提示，方便版本控制並跨團隊共享。透過 `openspec init` 和 `openspec update` 自動生成及刷新，消除了手動同步，並保持 OpenSpec 指令在所有 AI 助理之間的一致性。

## 變更項目
- 將 GitHub Copilot 新增到 `openspec init` 的工具選擇器中，並加入類似其他編輯器的「已配置」偵測機制，實作會將受管理的 Markdown prompt 檔案寫入 `.github/prompts/`，附帶 OpenSpec 標記區塊。
- 產生三個 GitHub Copilot prompt 檔案 — `openspec-proposal.prompt.md`、`openspec-apply.prompt.md` 與 `openspec-archive.prompt.md` — 內容反映共享的斜線命令範本，同時符合 Copilot 的 frontmatter 及 `$ARGUMENTS` 佔位符慣例。
- 文件新增 GitHub Copilot 以儲存庫為基礎的發現方式，以及 OpenSpec 將 prompts 寫入 `.github/prompts/` 並使用管理區塊說明。
- 教導 `openspec update` 在儲存庫的 `.github/prompts/` 目錄中就地刷新已存在的 GitHub Copilot prompts（僅限已存在時）。
- 文件更新支援 GitHub Copilot 的斜線命令整合說明，並加入測試覆蓋，驗證 `.github/prompts/` 檔案的初始化與更新行為。

## 影響範圍
- 規格：`cli-init`、`cli-update`
- 程式碼：新檔案 `src/core/configurators/slash/github-copilot.ts`，修改 `src/core/configurators/slash/registry.ts`、`src/core/templates/slash-command-templates.ts`，CLI 工具摘要及文件
- 測試：整合測試覆蓋 GitHub Copilot prompt 腳手架及刷新邏輯
- 文件：README 與 CHANGELOG 項目，宣告支援 GitHub Copilot 斜線命令

## 現行規格參考
- `specs/cli-init/spec.md`
  - 涵蓋初始化使用者體驗、目錄腳手架、AI 工具配置及 Claude Code、Cursor、OpenCode、Codex、Kilo Code 和 Windsurf 斜線命令支援的需求。
  - 於 `changes/.../specs/cli-init/spec.md` 的 `## MODIFIED` 差異部分，將複製完整「斜線命令配置」需求（標題、說明及所有場景），並追加新的 GitHub Copilot 場景，確保歸檔保留所有先前場景。
- `specs/cli-update/spec.md`
  - 定義更新前置條件、模板刷新行為及現有工具斜線命令刷新邏輯。
  - 對應差異會保留完整「斜線命令更新」需求，並新增 GitHub Copilot 刷新場景，確保歸檔流程取代區塊時不遺失先前場景或「缺少斜線命令檔案」保護措施。