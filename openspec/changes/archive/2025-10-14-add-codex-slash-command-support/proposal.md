## 為什麼
- Codex（前稱 Codeium Chat 的 VS Code 擴充套件）透過讀取 `~/.codex/prompts/` 的 Markdown 提示檔來公開「斜線指令」。每個檔案名稱即成為使用者可執行的 `/command`，並以 YAML 前置欄位提供描述資訊（`description`、`argument-hint`）及 `$ARGUMENTS` 捕捉使用者輸入。Kevin Kern （「Codex 問題分析師」）分享的工作流程截圖顯示 OpenSpec 應朝該格式對齊，以便團隊能直接從聊天命令面板呼叫精選工作流程。
- 團隊已仰賴 OpenSpec 管理 Claude、Cursor、OpenCode、Kilo Code 與 Windsurf 的斜線指令表面積。若不支援 Codex，團隊必須手動複製/貼上 OpenSpec 的警戒規則到 `~/.codex/prompts/*.md`，容易發生漂移並破壞 CLI 所承諾的「單一真理來源」。
- Codex 指令檔存放於使用者家目錄外部，因此提供一支自動生成器，既能搭設提示檔又能透過 `openspec update` 保持更新，能消除易出錯的人工作業，並且保持 OpenSpec 指示於多助理間同步。

## 變更內容
- 在 `openspec init` 工具選擇器中加入 Codex，沿用其他編輯器「已配置」的檢測機制，並實作可將管理的 Markdown 提示直接寫入 Codex 全域目錄（`~/.codex/prompts` 或 `$CODEX_HOME/prompts`），附加 OpenSpec 標記區塊。
- 產出三個 Codex 提示檔案——`openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`，內容呼應既有斜線指令模板，使用 YAML 前置欄位（包含 `description` 與 `argument-hint` 欄位）及 `$ARGUMENTS` 作為單字串捕捉所有參數（符合 GitHub Copilot 模式與官方 Codex 規範）。
- 文件說明 Codex 僅全域偵測，OpenSpec 直接寫入 `~/.codex/prompts`（或 `$CODEX_HOME/prompts`）。
- `openspec update` 現學會原地更新已存在的 Codex 提示檔（僅限於已存在），包含更新前置欄位與內容。
- 文件中加入 Codex 支援說明及其他斜線指令整合，並且新增回歸測試以透過 `CODEX_HOME` 模擬測試全域提示目錄的初始化與更新行為。

## 影響範圍
- 規格：`cli-init`、`cli-update`
- 程式碼：`src/core/config.ts`、`src/core/configurators/slash/*`、`src/core/templates/slash-command-templates.ts`、CLI 工具摘要、文件
- 測試：Codex 提示搭建與更新邏輯的整合測試覆蓋
- 文件：README 與 CHANGELOG 條目補充 Codex 斜線指令支援

## 現行規格參考
- `specs/cli-init/spec.md`
  - 需求涵蓋初始化使用者體驗、目錄搭建、AI 工具配置及現有 Claude Code、Cursor 與 OpenCode 斜線指令支援。
  - `changes/.../specs/cli-init/spec.md` 中的 `## MODIFIED` 差異段複製完整的「斜線指令設定」需求（標題、說明與所有情境），再追加 Codex 新情境，確保歸檔完整保留歷史情境。
- `specs/cli-update/spec.md`
  - 需求定義更新前置條件、模板刷新行為及 Claude Code、Cursor 與 OpenCode 斜線指令刷新邏輯。
  - 對應差異保留完整「斜線指令更新」需求內容，並加入 Codex 刷新情境，確保存檔流程更新區塊時不遺失既有情境與「缺少斜線指令檔」警戒規則。