## 修改後的需求  
### 需求：AI 工具配置細節

該命令必須透過標記系統，使用 OpenSpec 專屬指令正確配置所選的 AI 工具。

#### 情境：配置 Claude Code

- **當** 選擇 Claude Code  
- **則** 在專案根目錄（非 openspec/ 裡）建立或更新 `CLAUDE.md`  
- **且** 在受控區塊內，寫入簡短的存根，指引隊友至 `@/openspec/AGENTS.md`

#### 情境：配置 CodeBuddy Code

- **當** 選擇 CodeBuddy Code  
- **則** 在專案根目錄（非 openspec/ 裡）建立或更新 `CODEBUDDY.md`  
- **且** 在受控區塊內，寫入簡短的存根，指引隊友至 `@/openspec/AGENTS.md`

#### 情境：配置 Cline

- **當** 選擇 Cline  
- **則** 在專案根目錄（非 openspec/ 裡）建立或更新 `CLINE.md`  
- **且** 在受控區塊內，寫入簡短的存根，指引隊友至 `@/openspec/AGENTS.md`

#### 情境：新建 CLAUDE.md

- **當** `CLAUDE.md` 不存在  
- **則** 建立新檔案，並用標記包覆下列存根指令，使完整工作流程保留在 `openspec/AGENTS.md`：  
```markdown
<!-- OPENSPEC:START -->
# OpenSpec 指令說明

本專案使用 OpenSpec 來管理 AI 助理工作流程。

- 詳細指引請參閱 '@/openspec/AGENTS.md'。
- 請保留此受控區塊，方便透過 'openspec update' 更新指令。
<!-- OPENSPEC:END -->
```

### 需求：斜線命令配置  
初始化命令必須使用共享範本為支援的編輯器產生斜線命令檔案。

#### 情境：生成 Claude Code 斜線命令

- **當** 用戶初始化時選擇 Claude Code  
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 與 `.claude/commands/openspec/archive.md`  
- **且** 從共享範本填充每個檔案，使命令語句與其他工具一致  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明

#### 情境：生成 CodeBuddy Code 斜線命令

- **當** 用戶初始化時選擇 CodeBuddy Code  
- **則** 建立 `.codebuddy/commands/openspec/proposal.md`、`.codebuddy/commands/openspec/apply.md` 與 `.codebuddy/commands/openspec/archive.md`  
- **且** 從共享範本填充每個檔案，使命令語句與其他工具一致  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明

#### 情境：生成 Cline 斜線命令

- **當** 用戶初始化時選擇 Cline  
- **則** 建立 `.clinerules/openspec-proposal.md`、`.clinerules/openspec-apply.md` 與 `.clinerules/openspec-archive.md`  
- **且** 從共享範本填充每個檔案，使命令語句與其他工具一致  
- **且** 包含 Cline 專屬的 Markdown 標題前置欄位  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明

#### 情境：生成 Cursor 斜線命令

- **當** 用戶初始化時選擇 Cursor  
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 與 `.cursor/commands/openspec-archive.md`  
- **且** 從共享範本填充每個檔案，使命令語句與其他工具一致  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明

#### 情境：生成 OpenCode 斜線命令

- **當** 用戶初始化時選擇 OpenCode  
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 與 `.opencode/commands/openspec-archive.md`  
- **且** 從共享範本填充每個檔案，使命令語句與其他工具一致  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明

#### 情境：生成 Windsurf 斜線命令

- **當** 用戶初始化時選擇 Windsurf  
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md` 與 `.windsurf/workflows/openspec-archive.md`  
- **且** 從共享範本（用 OpenSpec 標記包覆）填充每個檔案，使工作流程文字與其他工具一致  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明

#### 情境：生成 Kilo Code 斜線命令

- **當** 用戶初始化時選擇 Kilo Code  
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md` 與 `.kilocode/workflows/openspec-archive.md`  
- **且** 從共享範本（用 OpenSpec 標記包覆）填充每個檔案，使工作流程文字與其他工具一致  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明

#### 情境：生成 Codex 斜線命令

- **當** 用戶初始化時選擇 Codex  
- **則** 建立全域提示檔案於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md`、`~/.codex/prompts/openspec-archive.md`  
  （若環境變數 `$CODEX_HOME` 有設，則路徑在 `$CODEX_HOME/prompts`）  
- **且** 從共享範本填充每個檔案，將首個帶編號的佔位符 `$1` 映射成主要用戶輸入（如變更識別或問題文字）  
- **且** 使用 OpenSpec 標記包覆生成內容，方便 `openspec update` 在不觸及其餘自訂註解的前提下進行更新

#### 情境：生成 GitHub Copilot 斜線命令

- **當** 用戶初始化時選擇 GitHub Copilot  
- **則** 建立 `.github/prompts/openspec-proposal.prompt.md`、`.github/prompts/openspec-apply.prompt.md`、`.github/prompts/openspec-archive.prompt.md`  
- **且** 每檔包含 YAML 前置欄位，裡面有 `description` 欄位以摘要說明工作流程階段  
- **且** 包含 `$ARGUMENTS` 佔位符以捕捉用戶輸入  
- **且** 將共享範本主體用 OpenSpec 標記包覆，方便 `openspec update` 更新內容  
- **且** 每個範本包含該 OpenSpec 工作流程階段的指令說明