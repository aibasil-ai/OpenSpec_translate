## 修改後的需求
### 需求：AI 工具配置
此指令必須使用標記系統，以 OpenSpec 指令設定 AI 程式輔助工具。
#### 情境：提示選擇 AI 工具
- **當** 以互動方式執行時
- **則** 以多選選單提示使用者「你使用哪些 AI 工具？」
- **且** 列出所有可用工具並附上多選框：
  - Claude Code（建立或更新 CLAUDE.md 與斜線指令）
  - Cursor（建立或更新 `.cursor/commands/*` 斜線指令）
  - OpenCode（建立或更新 `.opencode/commands/openspec-*.md` 斜線指令）
  - Windsurf（建立或更新 `.windsurf/workflows/openspec-*.md` 工作流程）
  - AGENTS.md 標準（建立或更新帶有 OpenSpec 標記的 AGENTS.md）
- **且** 在已管理檔案存在的工具旁顯示「（已配置）」使使用者了解選擇會刷新內容
- **且** 將未啟用的工具視為「敬請期待」並保持不可選
- **且** 允許在選擇一個或多個工具後按 Enter 確認

### 需求：斜線指令配置
初始化指令必須使用共用範本生成支援編輯器的斜線指令檔案。

#### 情境：為 Claude Code 生成斜線指令
- **當** 使用者於初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 及 `.claude/commands/openspec/archive.md`
- **且** 從共用範本填充每個檔案，使指令文字與其他工具相符
- **且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 Cursor 生成斜線指令
- **當** 使用者於初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 及 `.cursor/commands/openspec-archive.md`
- **且** 從共用範本填充每個檔案，使指令文字與其他工具相符
- **且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 OpenCode 生成斜線指令
- **當** 使用者於初始化時選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 及 `.opencode/commands/openspec-archive.md`
- **且** 從共用範本填充每個檔案，使指令文字與其他工具相符
- **且** 每個範本包含相關 OpenSpec 工作流程階段的指示

#### 情境：為 Windsurf 生成斜線指令
- **當** 使用者於初始化時選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 及 `.windsurf/workflows/openspec-archive.md`
- **且** 從共用範本填充每個檔案（以 OpenSpec 標記包裹），使工作流程文字與其他工具相符
- **且** 每個範本包含相關 OpenSpec 工作流程階段的指示