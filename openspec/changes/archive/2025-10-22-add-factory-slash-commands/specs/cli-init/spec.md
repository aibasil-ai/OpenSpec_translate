## 修改後的需求
### 需求：斜線命令配置
初始化指令應使用共用範本產生支援編輯器的斜線命令檔案。

#### 情境：為 Claude Code 產生斜線命令
- **當** 使用者於初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 與 `.claude/commands/openspec/archive.md`
- **並且** 從共用範本填充每個檔案，使命令文字與其它工具一致
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Cursor 產生斜線命令
- **當** 使用者於初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 與 `.cursor/commands/openspec-archive.md`
- **並且** 從共用範本填充每個檔案，使命令文字與其它工具一致
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Factory Droid 產生斜線命令
- **當** 使用者於初始化時選擇 Factory Droid
- **則** 建立 `.factory/commands/openspec-proposal.md`、`.factory/commands/openspec-apply.md` 與 `.factory/commands/openspec-archive.md`
- **並且** 從包含 Factory 兼容 YAML 頭資料的共用範本填充 `description` 與 `argument-hint` 欄位
- **並且** 範本文本體包含 `$ARGUMENTS` 佔位符，以便 droid 接收使用者輸入
- **並且** 將產生的內容包覆在 OpenSpec 管理標記中，使 `openspec update` 能安全更新命令

#### 情境：為 OpenCode 產生斜線命令
- **當** 使用者於初始化時選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 與 `.opencode/commands/openspec-archive.md`
- **並且** 從共用範本填充每個檔案，使命令文字與其它工具一致
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Windsurf 產生斜線命令
- **當** 使用者於初始化時選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 與 `.windsurf/workflows/openspec-archive.md`
- **並且** 從共用範本填充（並包覆於 OpenSpec 標記中），使工作流程文本與其它工具一致
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Kilo Code 產生斜線命令
- **當** 使用者於初始化時選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 與 `.kilocode/workflows/openspec-archive.md`
- **並且** 從共用範本填充（並包覆於 OpenSpec 標記中），使工作流程文本與其它工具一致
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Codex 產生斜線命令
- **當** 使用者於初始化時選擇 Codex
- **則** 建立全域提示檔於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md` 與 `~/.codex/prompts/openspec-archive.md`（若設定 `$CODEX_HOME`，則位於 `$CODEX_HOME/prompts` 下）
- **並且** 從共用範本填充每個檔案，其中第一個編號佔位符 (`$1`) 對應主要使用者輸入（例如變更識別符或問題文字）
- **並且** 將產生內容包覆於 OpenSpec 標記，使 `openspec update` 可更新提示且不影響周圍自訂註解

#### 情境：為 GitHub Copilot 產生斜線命令
- **當** 使用者於初始化時選擇 GitHub Copilot
- **則** 建立 `.github/prompts/openspec-proposal.prompt.md`、`.github/prompts/openspec-apply.prompt.md` 與 `.github/prompts/openspec-archive.prompt.md`
- **並且** 以 YAML 頭資料包含摘要工作流程階段的 `description` 欄位填充每個檔案
- **並且** 包含 `$ARGUMENTS` 佔位符以捕捉使用者輸入
- **並且** 將共用範本文字以 OpenSpec 標記包覆，使 `openspec update` 可更新內容
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示