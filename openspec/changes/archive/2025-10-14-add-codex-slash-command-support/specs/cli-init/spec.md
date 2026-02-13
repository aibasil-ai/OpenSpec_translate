## MODIFIED 要求
### 要求：AI 工具設定
指令須使用標記系統，依據 OpenSpec 指示來設定 AI 程式碼助理。
#### 情境：提示選擇 AI 工具
- **當** 以互動模式執行時
- **則** 以多重選擇選單提示使用者：「你使用哪些 AI 工具？」
- **並且** 列出所有可用工具並附上核取方塊：
  - Claude Code（建立或更新 CLAUDE.md 與斜線指令）
  - Cursor（建立或更新 `.cursor/commands/*` 斜線指令）
  - OpenCode（建立或更新 `.opencode/command/openspec-*.md` 斜線指令）
  - Windsurf（建立或更新 `.windsurf/workflows/openspec-*.md` 工作流程）
  - Kilo Code（建立或更新 `.kilocode/workflows/openspec-*.md` 工作流程）
  - Codex（建立或更新 `~/.codex/prompts/openspec-*.md` 全域提示）
  - AGENTS.md 標準（建立或更新含 OpenSpec 標記之 AGENTS.md）
- **並且** 在已管理檔案存在的工具旁標示「（已設定）」讓使用者了解選擇將刷新內容
- **並且** 將未啟用的工具視為「敬請期待」，使其無法被選取
- **並且** 允許選擇一個或多個工具之後按 Enter 確認

### 要求：斜線指令設定
初始化指令須使用共用範本，為支援編輯器產生斜線指令檔案。

#### 情境：為 Claude Code 產生斜線指令
- **當** 使用者在初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 及 `.claude/commands/openspec/archive.md`
- **並且** 從共用範本填入內容，使指令文字與其他工具相符
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Cursor 產生斜線指令
- **當** 使用者在初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 及 `.cursor/commands/openspec-archive.md`
- **並且** 從共用範本填入內容，使指令文字與其他工具相符
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 OpenCode 產生斜線指令
- **當** 使用者在初始化時選擇 OpenCode
- **則** 建立 `.opencode/command/openspec-proposal.md`、`.opencode/command/openspec-apply.md` 及 `.opencode/command/openspec-archive.md`
- **並且** 從共用範本填入內容，使指令文字與其他工具相符
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Windsurf 產生斜線指令
- **當** 使用者在初始化時選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 及 `.windsurf/workflows/openspec-archive.md`
- **並且** 從共用範本填入內容（以 OpenSpec 標記包裹），使工作流程文字與其他工具相符
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Kilo Code 產生斜線指令
- **當** 使用者在初始化時選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 及 `.kilocode/workflows/openspec-archive.md`
- **並且** 從共用範本填入內容（以 OpenSpec 標記包裹），使工作流程文字與其他工具相符
- **並且** 每個範本包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Codex 產生斜線指令
- **當** 使用者在初始化時選擇 Codex
- **則** 建立全域提示檔案於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md` 及 `~/.codex/prompts/openspec-archive.md`（若環境變數 `$CODEX_HOME` 已設則於其下的 prompts 資料夾）
- **並且** 從共用範本填入內容，將第一個編號佔位符（`$1`）映射至主要使用者輸入（例如變更識別碼或問題文字）
- **並且** 以 OpenSpec 標記包裹產生內容，使 `openspec update` 能更新提示而不影響周圍的自訂註記