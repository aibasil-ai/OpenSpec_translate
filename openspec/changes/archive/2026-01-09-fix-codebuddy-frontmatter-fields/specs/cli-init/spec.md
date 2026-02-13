## MODIFIED 需求

### 需求：斜線指令配置

init 指令須使用共用範本為支援的編輯器產生斜線指令檔案。

#### 情境：為 Antigravity 產生斜線指令
- **當** 使用者在初始化時選擇 Antigravity
- **則** 建立 `.agent/workflows/openspec-proposal.md`、`.agent/workflows/openspec-apply.md` 及 `.agent/workflows/openspec-archive.md`
- **並** 確保每個檔案以僅含有 `description: <階段摘要>` 欄位的 YAML 首部開頭，接著是包在管理標記內的共用 OpenSpec 工作流程指示
- **並** 工作流程主體填入相同的提案／套用／封存說明，使 Antigravity 行為類似 Windsurf，且指向 `.agent/workflows/` 目錄

#### 情境：為 Claude Code 產生斜線指令
- **當** 使用者在初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 及 `.claude/commands/openspec/archive.md`
- **並** 從共用範本填寫每個檔案，使指令文字與其他工具一致
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 CodeBuddy Code 產生斜線指令
- **當** 使用者在初始化時選擇 CodeBuddy Code
- **則** 建立 `.codebuddy/commands/openspec/proposal.md`、`.codebuddy/commands/openspec/apply.md` 及 `.codebuddy/commands/openspec/archive.md`
- **並** 從包含 CodeBuddy 相容 YAML 首部（含 `description` 及 `argument-hint` 欄位）的共用範本填寫每個檔案
- **並** 使用中括號格式的 `argument-hint` 參數（例如 `[change-id]`）
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 Cline 產生斜線指令
- **當** 使用者在初始化時選擇 Cline
- **則** 建立 `.clinerules/workflows/openspec-proposal.md`、`.clinerules/workflows/openspec-apply.md` 及 `.clinerules/workflows/openspec-archive.md`
- **並** 從共用範本填寫每個檔案，使指令文字與其他工具一致
- **並** 加入 Cline 特定的 Markdown 標題首部
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 Crush 產生斜線指令
- **當** 使用者在初始化時選擇 Crush
- **則** 建立 `.crush/commands/openspec/proposal.md`、`.crush/commands/openspec/apply.md` 及 `.crush/commands/openspec/archive.md`
- **並** 從共用範本填寫每個檔案，使指令文字與其他工具一致
- **並** 包含 Crush 特定的首部，帶有 OpenSpec 分類及標籤
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 Cursor 產生斜線指令
- **當** 使用者在初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 及 `.cursor/commands/openspec-archive.md`
- **並** 從共用範本填寫每個檔案，使指令文字與其他工具一致
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 Factory Droid 產生斜線指令
- **當** 使用者在初始化時選擇 Factory Droid
- **則** 建立 `.factory/commands/openspec-proposal.md`、`.factory/commands/openspec-apply.md` 及 `.factory/commands/openspec-archive.md`
- **並** 從包含 Factory 相容 YAML 首部（含 `description` 及 `argument-hint` 欄位）的共用範本填寫每個檔案
- **並** 範本主體包含 `$ARGUMENTS` 佔位符，以便 droid 接收任何使用者輸入
- **並** 將產生內容包裹在 OpenSpec 管理標記內，使 `openspec update` 可以安全刷新指令

#### 情境：為 OpenCode 產生斜線指令
- **當** 使用者在初始化時選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 及 `.opencode/commands/openspec-archive.md`
- **並** 從共用範本填寫每個檔案，使指令文字與其他工具一致
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 Windsurf 產生斜線指令
- **當** 使用者在初始化時選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 及 `.windsurf/workflows/openspec-archive.md`
- **並** 從共用範本（包裹於 OpenSpec 標記中）填寫每個檔案，使工作流程文字與其他工具一致
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 Kilo Code 產生斜線指令
- **當** 使用者在初始化時選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 及 `.kilocode/workflows/openspec-archive.md`
- **並** 從共用範本（包裹於 OpenSpec 標記中）填寫每個檔案，使工作流程文字與其他工具一致
- **並** 每個範本包含該階段的 OpenSpec 工作流程指示

#### 情境：為 Codex 產生斜線指令
- **當** 使用者在初始化時選擇 Codex
- **則** 建立全球提示檔於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md` 及 `~/.codex/prompts/openspec-archive.md` （若有設定 `$CODEX_HOME`，則位於該路徑下 `prompts` 目錄）
- **並** 從共用範本填寫每個檔案，使第一個有編號的佔位符 (`$1`) 對應至主要使用者輸入（如變更識別碼或問題文字）
- **並** 將產生內容包裹在 OpenSpec 標記內，使 `openspec update` 能在不觸及周圍自訂說明的情況下刷新提示檔