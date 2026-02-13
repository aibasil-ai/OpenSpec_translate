## 修改後需求
### 需求：AI 工具設定
指令 SHALL 以標記系統使用 OpenSpec 指令設定 AI 程式助理。
#### 情境：提示選擇 AI 工具
- **當** 以互動模式執行時
- **則** 顯示多選選單並提示使用者「你使用哪些 AI 工具？」
- **並且** 列出所有可用工具並附有勾選框：
  - Claude Code（建立或更新 CLAUDE.md 與斜線指令）
  - Cursor（建立或更新 `.cursor/commands/*` 斜線指令）
  - OpenCode（建立或更新 `.opencode/command/openspec-*.md` 斜線指令）
  - Windsurf（建立或更新 `.windsurf/workflows/openspec-*.md` 工作流程）
  - Kilo Code（建立或更新 `.kilocode/workflows/openspec-*.md` 工作流程）
  - AGENTS.md standard（建立或更新含有 OpenSpec 標記的 AGENTS.md）
- **並且** 在已存在該工具管理檔案旁顯示「(已設定)」，使用戶了解選擇該工具會更新內容
- **並且** 不可用的工具顯示為「即將推出」且無法勾選
- **並且** 允許選擇一個以上工具後按 Enter 確認

### 需求：斜線指令設定
初始化指令 SHALL 為支援的編輯器產生共享範本的斜線指令檔案。

#### 情境：為 Claude Code 產生斜線指令
- **當** 使用者在初始化時選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md`、和 `.claude/commands/openspec/archive.md`
- **並且** 以共享範本填入每個檔案，使指令文字與其他工具一致
- **並且** 每個範本均包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Cursor 產生斜線指令
- **當** 使用者在初始化時選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md`、和 `.cursor/commands/openspec-archive.md`
- **並且** 以共享範本填入每個檔案，使指令文字與其他工具一致
- **並且** 每個範本均包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 OpenCode 產生斜線指令
- **當** 使用者在初始化時選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md`、和 `.opencode/commands/openspec-archive.md`
- **並且** 以共享範本填入每個檔案，使指令文字與其他工具一致
- **並且** 每個範本均包含對應 OpenSpec 工作流程階段的指示

#### 情境：為 Kilo Code 產生斜線指令
- **當** 使用者在初始化時選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md`、和 `.kilocode/workflows/openspec-archive.md`
- **並且** 以共享範本填入各檔案（並包裝於 OpenSpec 標記中），使工作流程文字與其他工具一致
- **並且** 每個範本均包含對應 OpenSpec 工作流程階段的指示