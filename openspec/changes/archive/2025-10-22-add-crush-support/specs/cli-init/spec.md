## 修改後的需求
### 需求：斜線指令配置
初始化指令必須使用共用範本，為支援的編輯器產生斜線指令檔案。

#### 情境：為 Claude Code 產生斜線指令
- **當**使用者在初始化時選擇 Claude Code
- **則**建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 及 `.claude/commands/openspec/archive.md`
- **且**每個檔案皆以共用範本填充，確保指令文字與其他工具相符
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 CodeBuddy Code 產生斜線指令
- **當**使用者在初始化時選擇 CodeBuddy Code
- **則**建立 `.codebuddy/commands/openspec/proposal.md`、`.codebuddy/commands/openspec/apply.md` 及 `.codebuddy/commands/openspec/archive.md`
- **且**每個檔案皆以共用範本填充，確保指令文字與其他工具相符
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Cline 產生斜線指令
- **當**使用者在初始化時選擇 Cline
- **則**建立 `.clinerules/openspec-proposal.md`、`.clinerules/openspec-apply.md` 及 `.clinerules/openspec-archive.md`
- **且**每個檔案皆以共用範本填充，確保指令文字與其他工具相符
- **且**包含 Cline 專屬的 Markdown 標題 frontmatter
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Crush 產生斜線指令
- **當**使用者在初始化時選擇 Crush
- **則**建立 `.crush/commands/openspec/proposal.md`、`.crush/commands/openspec/apply.md` 及 `.crush/commands/openspec/archive.md`
- **且**每個檔案皆以共用範本填充，確保指令文字與其他工具相符
- **且**包含 Crush 專屬的 frontmatter，標明 OpenSpec 類別與標籤
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Cursor 產生斜線指令
- **當**使用者在初始化時選擇 Cursor
- **則**建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 及 `.cursor/commands/openspec-archive.md`
- **且**每個檔案皆以共用範本填充，確保指令文字與其他工具相符
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 OpenCode 產生斜線指令
- **當**使用者在初始化時選擇 OpenCode
- **則**建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 及 `.opencode/commands/openspec-archive.md`
- **且**每個檔案皆以共用範本填充，確保指令文字與其他工具相符
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Windsurf 產生斜線指令
- **當**使用者在初始化時選擇 Windsurf
- **則**建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 及 `.windsurf/workflows/openspec-archive.md`
- **且**每個檔案皆以共用範本填充（並包裹在 OpenSpec 標記中），確保工作流程文字與其他工具相符
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Kilo Code 產生斜線指令
- **當**使用者在初始化時選擇 Kilo Code
- **則**建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 及 `.kilocode/workflows/openspec-archive.md`
- **且**每個檔案皆以共用範本填充（並包裹在 OpenSpec 標記中），確保工作流程文字與其他工具相符
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Codex 產生斜線指令
- **當**使用者在初始化時選擇 Codex
- **則**建立全域提示檔案於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md` 及 `~/.codex/prompts/openspec-archive.md`（若設定 `$CODEX_HOME` 則置於 `$CODEX_HOME/prompts`）
- **且**每個檔案皆以共用範本填充，且將第一個編號佔位符（`$1`）對應至主要使用者輸入（例如變更識別碼或問題文字）
- **且**將產生內容包裹在 OpenSpec 標記中，以便 `openspec update` 在不改動自訂說明下更新提示

#### 情境：為 GitHub Copilot 產生斜線指令
- **當**使用者在初始化時選擇 GitHub Copilot
- **則**建立 `.github/prompts/openspec-proposal.prompt.md`、`.github/prompts/openspec-apply.prompt.md` 及 `.github/prompts/openspec-archive.prompt.md`
- **且**每個檔案包含 YAML frontmatter，且具備摘要該工作流程階段的 `description` 欄位
- **且**包含 `$ARGUMENTS` 佔位符以接收使用者輸入
- **且**以 OpenSpec 標記包裹共用範本內容，以便 `openspec update` 更新內容
- **且**每個範本包含對應 OpenSpec 工作流程階段的指示