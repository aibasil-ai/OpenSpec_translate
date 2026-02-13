## 實作任務

- [x] 建立 `src/core/configurators/slash/github-copilot.ts`，實作繼承自 `SlashCommandConfigurator` 的子類
  - 實作 `getRelativePath()` 回傳 `.github/prompts/openspec-{proposal,apply,archive}.prompt.md`
  - 實作 `getFrontmatter()` 產生含有 `description` 欄位及 `$ARGUMENTS` 佔位符的 YAML frontmatter
  - 實作 `generateAll()`，建立 `.github/prompts/` 目錄並寫入三個 Prompt 檔案，包含 frontmatter、標記區塊及共用範本內容
  - 實作 `updateExisting()`，只更新標記區塊之間的管理區域，保留 frontmatter
  - 設定 `toolId = "github-copilot"` 並將 `isAvailable = true`

- [x] 在 `src/core/configurators/slash/registry.ts` 中註冊 GitHub Copilot configurator
  - 匯入 `GitHubCopilotSlashCommandConfigurator`
  - 將其加入 `SLASH_COMMAND_CONFIGURATORS` 陣列
  - 更新工具選擇器顯示名稱為 "GitHub Copilot"

- [x] 更新 `src/core/init.ts`，將 GitHub Copilot 加入 AI 工具選擇提示中
  - 將 GitHub Copilot 加入可選工具清單，並依是否存在 `.github/prompts/openspec-*.prompt.md` 檔案檢測狀態
  - 若有 prompt 檔案則顯示 "(already configured)"

- [x] 更新 `src/core/update.ts`，在存在 GitHub Copilot prompt 檔案時刷新內容
  - 當 `.github/prompts/` 內有 OpenSpec prompt 檔案時，呼叫 GitHub Copilot configurator 的 `updateExisting()`

- [x] 撰寫 GitHub Copilot slash command 生成的整合測試
  - 測試 `generateAll()` 會建立三個結構正確（含 frontmatter、標記區塊、內容本體）的 prompt 檔案
  - 測試 `updateExisting()` 保留 frontmatter，且僅更新管理區塊
  - 測試更新時，若缺少 prompt 檔案不會自動建立

- [x] 更新文件說明
  - 在 README 的 slash-command 支援清單中加入 GitHub Copilot
  - 註明 `.github/prompts/` 為發現位置
  - 新增 CHANGELOG 項目，記錄 GitHub Copilot 支援事項