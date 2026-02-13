# Delta for CLI Init

## MODIFIED Requirements
### Requirement: Slash Command Configuration
init 指令應使用共用範本為支援的編輯器產生斜線指令檔案。

#### Scenario: 為 Antigravity 產生斜線指令
- **當** 使用者於初始化時選擇 Antigravity
- **則** 建立 `.agent/workflows/openspec-proposal.md`、`.agent/workflows/openspec-apply.md` 和 `.agent/workflows/openspec-archive.md`
- **並且** 確保每個檔案以 YAML 前置資料開始，僅包含 `description: <階段摘要>` 欄位，後面接由管理標記包裹的共用 OpenSpec 工作流程說明
- **並且** 使用與其他工具相同的提案／套用／封存指引填充工作流程內容，使 Antigravity 行為類似 Windsurf，路徑指向 `.agent/workflows/` 目錄

#### Scenario: 為 Claude Code 產生斜線指令
- **當** 使用者於初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 和 `.claude/commands/openspec/archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 CodeBuddy Code 產生斜線指令
- **當** 使用者於初始化時選擇 CodeBuddy Code
- **則** 建立 `.codebuddy/commands/openspec/proposal.md`、`.codebuddy/commands/openspec/apply.md` 和 `.codebuddy/commands/openspec/archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Cline 產生斜線指令
- **當** 使用者於初始化時選擇 Cline
- **則** 建立 `.clinerules/openspec-proposal.md`、`.clinerules/openspec-apply.md` 和 `.clinerules/openspec-archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 包含 Cline 專屬的 Markdown 標題前置資料
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Crush 產生斜線指令
- **當** 使用者於初始化時選擇 Crush
- **則** 建立 `.crush/commands/openspec/proposal.md`、`.crush/commands/openspec/apply.md` 和 `.crush/commands/openspec/archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 包含 Crush 專屬且含有 OpenSpec 分類與標籤的前置資料
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Cursor 產生斜線指令
- **當** 使用者於初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 和 `.cursor/commands/openspec-archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Factory Droid 產生斜線指令
- **當** 使用者於初始化時選擇 Factory Droid
- **則** 建立 `.factory/commands/openspec-proposal.md`、`.factory/commands/openspec-apply.md` 和 `.factory/commands/openspec-archive.md`
- **並且** 從包含 Factory 相容 YAML 前置資料（`description` 與 `argument-hint` 欄位）的共用範本填充每個檔案
- **並且** 範本主體包含 `$ARGUMENTS` 佔位符，使 droid 可接收使用者輸入
- **並且** 將產生的內容包裹在 OpenSpec 管理標記中，以便 `openspec update` 可安全更新指令

#### Scenario: 為 OpenCode 產生斜線指令
- **當** 使用者於初始化時選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 和 `.opencode/commands/openspec-archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Windsurf 產生斜線指令
- **當** 使用者於初始化時選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 和 `.windsurf/workflows/openspec-archive.md`
- **並且** 從共用範本（以 OpenSpec 標記包裹）填充每個檔案，使工作流程內容與其他工具相符
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Kilo Code 產生斜線指令
- **當** 使用者於初始化時選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 和 `.kilocode/workflows/openspec-archive.md`
- **並且** 從共用範本（以 OpenSpec 標記包裹）填充每個檔案，使工作流程內容與其他工具相符
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Codex 產生斜線指令
- **當** 使用者於初始化時選擇 Codex
- **則** 建立全域提示檔案，位置於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md` 和 `~/.codex/prompts/openspec-archive.md`（若設置 `$CODEX_HOME` 則放置於 `$CODEX_HOME/prompts` 下）
- **並且** 從共用範本填充每個檔案，將第一個數字佔位符（`$1`）對應到主要使用者輸入（例如變更識別碼或問題文字）
- **並且** 以 OpenSpec 標記包裹產生內容，使 `openspec update` 可更新提示而不影響周圍使用者自訂註記

#### Scenario: 為 GitHub Copilot 產生斜線指令
- **當** 使用者於初始化時選擇 GitHub Copilot
- **則** 建立 `.github/prompts/openspec-proposal.prompt.md`、`.github/prompts/openspec-apply.prompt.md` 和 `.github/prompts/openspec-archive.prompt.md`
- **並且** 為每個檔案加入含有描述欄位的 YAML 前置資料以概述工作流程階段
- **並且** 包含 `$ARGUMENTS` 佔位符以捕獲使用者輸入
- **並且** 以 OpenSpec 標記包裹共用範本主體，使 `openspec update` 可更新內容
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 Gemini CLI 產生斜線指令
- **當** 使用者於初始化時選擇 Gemini CLI
- **則** 建立 `.gemini/commands/openspec/proposal.toml`、`.gemini/commands/openspec/apply.toml` 和 `.gemini/commands/openspec/archive.toml`
- **並且** 以 TOML 格式填充每個檔案，設定階段專屬的 `description = "<摘要>"` 以及多行 `prompt = """` 塊，內含共用 OpenSpec 範本
- **並且** 將 OpenSpec 管理標記（`<!-- OPENSPEC:START -->` / `<!-- OPENSPEC:END -->`）包裹置於 `prompt` 值內，使 `openspec update` 可以安全地在標記間更新內容而不接觸 TOML 框架
- **並且** 確保斜線指令文字與其他工具使用的現有提案／套用／封存範本相符

#### Scenario: 為 iFlow CLI 產生斜線指令
- **當** 使用者於初始化時選擇 iFlow CLI
- **則** 建立 `.iflow/commands/openspec-proposal.md`、`.iflow/commands/openspec-apply.md` 和 `.iflow/commands/openspec-archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 為每個指令包含含有 `name`、`id`、`category` 與 `description` 欄位的 YAML 前置資料
- **並且** 以 OpenSpec 管理標記包裹產生內容，使 `openspec update` 可安全刷新指令
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### Scenario: 為 RooCode 產生斜線指令
- **當** 使用者於初始化時選擇 RooCode
- **則** 建立 `.roo/commands/openspec-proposal.md`、`.roo/commands/openspec-apply.md` 和 `.roo/commands/openspec-archive.md`
- **並且** 從共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 包含簡單的 Markdown 標題（例如 `# OpenSpec: Proposal`），不使用 YAML 前置資料
- **並且** 適用時，以 OpenSpec 管理標記包裹產生內容，使 `openspec update` 可安全刷新指令
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示