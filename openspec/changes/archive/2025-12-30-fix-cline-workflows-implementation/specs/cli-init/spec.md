# CLI 初始化的 Delta

## 已修改需求
### 需求：斜線指令配置
init 指令應使用共用範本為支援的編輯器生成斜線指令檔案。

#### 場景：為 Antigravity 生成斜線指令
- **當** 用戶在初始化時選擇 Antigravity
- **則** 建立 `.agent/workflows/openspec-proposal.md`、`.agent/workflows/openspec-apply.md` 與 `.agent/workflows/openspec-archive.md`
- **並且** 確保每個檔案開頭包含僅有 `description: <階段摘要>` 欄位的 YAML 前置資料，後接用管理標記包裹的共用 OpenSpec 工作流程指示
- **並且** 以其他工具使用的提案／套用／封存指引填充工作流程內容，使 Antigravity 的行為類似 Windsurf，指向 `.agent/workflows/` 目錄

#### 場景：為 Claude Code 生成斜線指令
- **當** 用戶在初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 與 `.claude/commands/openspec/archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 CodeBuddy Code 生成斜線指令
- **當** 用戶在初始化時選擇 CodeBuddy Code
- **則** 建立 `.codebuddy/commands/openspec/proposal.md`、`.codebuddy/commands/openspec/apply.md` 與 `.codebuddy/commands/openspec/archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Cline 生成斜線指令
- **當** 用戶在初始化時選擇 Cline
- **則** 建立 `.clinerules/workflows/openspec-proposal.md`、`.clinerules/workflows/openspec-apply.md` 與 `.clinerules/workflows/openspec-archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 包含 Cline 專屬的 Markdown 標題前置資料
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Crush 生成斜線指令
- **當** 用戶在初始化時選擇 Crush
- **則** 建立 `.crush/commands/openspec/proposal.md`、`.crush/commands/openspec/apply.md` 與 `.crush/commands/openspec/archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 包含 Crush 專屬的前置資料，包含 OpenSpec 類別與標籤
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Cursor 生成斜線指令
- **當** 用戶在初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 與 `.cursor/commands/openspec-archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Factory Droid 生成斜線指令
- **當** 用戶在初始化時選擇 Factory Droid
- **則** 建立 `.factory/commands/openspec-proposal.md`、`.factory/commands/openspec-apply.md` 與 `.factory/commands/openspec-archive.md`
- **並且** 以包含 Factory 相容的 YAML 前置資料（包含 `description` 與 `argument-hint` 欄位）的共用範本填充
- **並且** 範本本文中包含 `$ARGUMENTS` 佔位符，讓 droid 可接收任何用戶輸入
- **並且** 以 OpenSpec 管理標記包裹產生的內容，讓 `openspec update` 可安全更新指令

#### 場景：為 OpenCode 生成斜線指令
- **當** 用戶在初始化時選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 與 `.opencode/commands/openspec-archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Windsurf 生成斜線指令
- **當** 用戶在初始化時選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 與 `.windsurf/workflows/openspec-archive.md`
- **並且** 以包含 OpenSpec 標記包裹的共用範本填充，讓工作流程文字與其他工具一致
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Kilo Code 生成斜線指令
- **當** 用戶在初始化時選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 與 `.kilocode/workflows/openspec-archive.md`
- **並且** 以包含 OpenSpec 標記包裹的共用範本填充，讓工作流程文字與其他工具一致
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Codex 生成斜線指令
- **當** 用戶在初始化時選擇 Codex
- **則** 建立全域提示檔案於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md` 與 `~/.codex/prompts/openspec-archive.md`（若設定 `$CODEX_HOME`，則放在 `$CODEX_HOME/prompts` 下）
- **並且** 以共用範本填充每個檔案，將首個數字佔位符 `$1` 轉換為主要用戶輸入（例如變更識別符或問題文字）
- **並且** 以 OpenSpec 標記包裹產生內容，讓 `openspec update` 可刷新提示內容，而不會影響周邊的自訂註記

#### 場景：為 GitHub Copilot 生成斜線指令
- **當** 用戶在初始化時選擇 GitHub Copilot
- **則** 建立 `.github/prompts/openspec-proposal.prompt.md`、`.github/prompts/openspec-apply.prompt.md` 與 `.github/prompts/openspec-archive.prompt.md`
- **並且** 以包含描述工作流程階段的 `description` 欄位之 YAML 前置資料填充每個檔案
- **並且** 包含 `$ARGUMENTS` 佔位符以捕捉用戶輸入
- **並且** 以 OpenSpec 標記包裹共用範本文字，讓 `openspec update` 可更新內容
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 Gemini CLI 生成斜線指令
- **當** 用戶在初始化時選擇 Gemini CLI
- **則** 建立 `.gemini/commands/openspec/proposal.toml`、`.gemini/commands/openspec/apply.toml` 與 `.gemini/commands/openspec/archive.toml`
- **並且** 以 TOML 格式填充每個檔案，設定階段特定的 `description = "<摘要>"` 以及多行的 `prompt = """` 區塊，包含共用 OpenSpec 範本
- **並且** 將 OpenSpec 管理標記（`<!-- OPENSPEC:START -->` / `<!-- OPENSPEC:END -->`）包裹在 `prompt` 值內，讓 `openspec update` 可安全更新標記間的內容，而不會觸及 TOML 框架
- **並且** 確保斜線指令文案與其他工具使用的提案／套用／封存範本一致

#### 場景：為 iFlow CLI 生成斜線指令
- **當** 用戶在初始化時選擇 iFlow CLI
- **則** 建立 `.iflow/commands/openspec-proposal.md`、`.iflow/commands/openspec-apply.md` 與 `.iflow/commands/openspec-archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 每個命令包含帶有 `name`、`id`、`category` 與 `description` 欄位的 YAML 前置資料
- **並且** 以 OpenSpec 管理標記包裹產生的內容，讓 `openspec update` 可安全更新指令
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 場景：為 RooCode 生成斜線指令
- **當** 用戶在初始化時選擇 RooCode
- **則** 建立 `.roo/commands/openspec-proposal.md`、`.roo/commands/openspec-apply.md` 與 `.roo/commands/openspec-archive.md`
- **並且** 以共用範本填充每個檔案，使指令文字與其他工具一致
- **並且** 包含簡單的 Markdown 標題（例如 `# OpenSpec: Proposal`），不含 YAML 前置資料
- **並且** 在適用時以 OpenSpec 管理標記包裹產生內容，讓 `openspec update` 可安全更新指令
- **並且** 每個範本包含相關 OpenSpec 工作流程階段的指示