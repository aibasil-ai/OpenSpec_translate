## 修改需求

### 需求：斜線指令配置
初始化命令必須使用共用範本為支援的編輯器產生斜線指令檔案。

#### 情境：為 Claude Code 產生斜線指令
- **當** 使用者在初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 及 `.claude/commands/openspec/archive.md`
- **並且** 以共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 每個範本均包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 Cursor 產生斜線指令
- **當** 使用者在初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 及 `.cursor/commands/openspec-archive.md`
- **並且** 以共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 每個範本均包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 OpenCode 產生斜線指令
- **當** 使用者在初始化時選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 及 `.opencode/commands/openspec-archive.md`
- **並且** 以共用範本填充每個檔案，使指令內容與其他工具相符
- **並且** 每個範本均包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 Windsurf 產生斜線指令
- **當** 使用者在初始化時選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 及 `.windsurf/workflows/openspec-archive.md`
- **並且** 以共用範本（以 OpenSpec 標記包裹）填充每個檔案，使工作流程內容與其他工具相符
- **並且** 每個範本均包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 Kilo Code 產生斜線指令
- **當** 使用者在初始化時選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 及 `.kilocode/workflows/openspec-archive.md`
- **並且** 以共用範本（以 OpenSpec 標記包裹）填充每個檔案，使工作流程內容與其他工具相符
- **並且** 每個範本均包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 Codex 產生斜線指令
- **當** 使用者在初始化時選擇 Codex
- **則** 建立全域提示檔案於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md` 及 `~/.codex/prompts/openspec-archive.md`（若有設定環境變數 `$CODEX_HOME`，則在 `$CODEX_HOME/prompts` 下）
- **並且** 使用共用範本填充每個檔案，將第一個編號佔位符（`$1`）對應為主要使用者輸入（例如變更標識符或問題文字）
- **並且** 以 OpenSpec 標記包裹產出內容，讓 `openspec update` 可以更新提示內容而不會改動周圍的自訂備註

#### 情境：為 GitHub Copilot 產生斜線指令
- **當** 使用者在初始化時選擇 GitHub Copilot
- **則** 建立 `.github/prompts/openspec-proposal.prompt.md`、`.github/prompts/openspec-apply.prompt.md` 及 `.github/prompts/openspec-archive.prompt.md`
- **並且** 每個檔案以 YAML 前置資料格式包含一個描述該工作流程階段的 `description` 欄位
- **並且** 包含可捕捉使用者輸入的 `$ARGUMENTS` 佔位符
- **並且** 以 OpenSpec 標記包裹共用範本文字體，讓 `openspec update` 可更新內容
- **並且** 每個範本均包含相關 OpenSpec 工作流程階段的指示