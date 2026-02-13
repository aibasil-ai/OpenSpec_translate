# 更新指令規範

## 目的

作為使用 OpenSpec 的開發者，我希望在新版本發布時更新專案中的 OpenSpec 指令，從而獲得 AI 代理指令的改進。

## 需求

### 需求：更新行為  
更新指令應以團隊友善的方式將 OpenSpec 指令檔案更新為最新範本。

#### 情境：執行更新指令

- **當** 使用者執行 `openspec update`  
- **則** 以最新範本取代 `openspec/AGENTS.md`  
- **且** 若存在根目錄層級的 stub（`AGENTS.md` 或 `CLAUDE.md`），則刷新該檔案，使其指向 `@/openspec/AGENTS.md`

### 需求：先決條件

該命令需在已有 OpenSpec 結構的前提下才允許更新。

#### 情境：檢查先決條件

- **假設** 該命令需要現有 `openspec` 目錄（由 `openspec init` 產生）  
- **當** `openspec` 目錄不存在  
- **則** 顯示錯誤訊息：「找不到 OpenSpec 目錄。請先執行 'openspec init'。」  
- **且** 以代碼 1 終止執行

### 需求：檔案處理  
更新指令應以可預測且安全的方式處理檔案更新。

#### 情境：更新檔案

- **當** 進行檔案更新時  
- **則** 完全取代 `openspec/AGENTS.md` 為最新範本  
- **且** 若存在根目錄層級的 stub，更新其管理區塊內容，以維持指引隊友至 `@/openspec/AGENTS.md`

### 需求：工具無關的更新  
更新指令應以可預測的方式刷新 OpenSpec 管理的檔案，同時尊重各團隊所選擇的工具。

#### 情境：更新檔案

- **當** 更新檔案時  
- **則** 完全取代 `openspec/AGENTS.md` 為最新範本  
- **且** 建立或刷新根目錄層級的 `AGENTS.md` stub（即使該檔先前不存在）  
- **且** 僅更新現有 AI 工具檔案中 OpenSpec 管理之區塊內容，保持使用者原創內容不受影響  
- **且** 除非該檔已存在，否則不產生新的原生工具設定檔（如斜線指令、CLAUDE.md 等）

### 需求：核心檔案一律更新  
更新指令應始終更新核心 OpenSpec 檔案並顯示 ASCII 安全的成功訊息。

#### 情境：成功更新

- **當** 更新成功完成時  
- **則** 以最新範本取代 `openspec/AGENTS.md`  
- **且** 若存在根目錄層級的 stub，刷新其內容，使其仍指向 `@/openspec/AGENTS.md`

### 需求：斜線指令更新

更新指令應刷新已配置工具的斜線指令檔案，但不建立新檔，並確保 OpenCode 的 archive 指令接受變更 ID 參數。

#### 情境：為 Antigravity 更新斜線指令

- **當** `.agent/workflows/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 刷新每個檔案中 OpenSpec 管理區段，使工作流程文字與其他工具一致，並保留現有單欄位的 `description` 範本頁首  
- **且** 更新時不建立缺失的工作流程檔案，與 Windsurf 及其他 IDE 行為一致

#### 情境：為 Claude Code 更新斜線指令

- **當** `.claude/commands/openspec/` 內包含 `proposal.md`、`apply.md` 和 `archive.md`  
- **則** 利用共用範本刷新所有檔案  
- **且** 範本需包含對應工作流程階段的指令說明

#### 情境：為 CodeBuddy Code 更新斜線指令

- **當** `.codebuddy/commands/openspec/` 內包含 `proposal.md`、`apply.md` 和 `archive.md`  
- **則** 使用包含 YAML 範本頁首中 `description` 與 `argument-hint` 欄位的共用 CodeBuddy 範本刷新檔案  
- **且** 使用中括號格式表示 `argument-hint` 參數（例如 `[change-id]`）  
- **且** 保留 OpenSpec 管理標記以外的使用者自訂內容

#### 情境：為 Cline 更新斜線指令

- **當** `.clinerules/workflows/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 使用共用範本刷新檔案  
- **且** 加入 Cline 特定的 Markdown 標題頁首  
- **且** 範本需包含對應工作流程階段的指令說明

#### 情境：為 Continue 更新斜線指令

- **當** `.continue/prompts/` 內包含 `openspec-proposal.prompt`、`openspec-apply.prompt` 和 `openspec-archive.prompt`  
- **則** 使用共用範本刷新檔案  
- **且** 範本需包含對應工作流程階段的指令說明

#### 情境：為 Crush 更新斜線指令

- **當** `.crush/commands/` 內包含 `openspec/proposal.md`、`openspec/apply.md` 和 `openspec/archive.md`  
- **則** 使用共用範本刷新檔案  
- **且** 加入 Crush 專屬的頁首包含 OpenSpec 類別與標籤資訊  
- **且** 範本需包含對應工作流程階段的指令說明

#### 情境：為 Cursor 更新斜線指令

- **當** `.cursor/commands/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 使用共用範本刷新檔案  
- **且** 範本需包含對應工作流程階段的指令說明

#### 情境：為 Factory Droid 更新斜線指令

- **當** `.factory/commands/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 使用包含 YAML 範本頁首中 `description` 與 `argument-hint` 欄位的共用 Factory 範本刷新檔案  
- **且** 範本文字體保留 `$ARGUMENTS` 佔位符，以便使用者輸入繼續流向機器人  
- **且** 僅更新 OpenSpec 管理標記內的內容，保留其他未管理備註  
- **且** 更新時跳過建立缺失檔案

#### 情境：為 OpenCode 更新斜線指令

- **當** `.opencode/command/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 使用共用範本刷新檔案  
- **且** 範本須包含對應工作流程階段的指令說明  
- **且** archive 指令範本頁首包含 `$ARGUMENTS` 佔位符，以接受變更 ID 參數

#### 情境：為 Windsurf 更新斜線指令

- **當** `.windsurf/workflows/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 使用包覆於 OpenSpec 標記內的共用範本刷新檔案  
- **且** 範本包含對應工作流程階段指令說明  
- **且** 不建立缺失檔案（更新指令僅刷新已存在檔案）

#### 情境：為 Kilo Code 更新斜線指令

- **當** `.kilocode/workflows/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 使用包覆於 OpenSpec 標記內的共用範本刷新檔案  
- **且** 範本包含對應工作流程階段指令說明  
- **且** 不建立缺失檔案（更新指令僅刷新已存在檔案）

#### 情境：為 Codex 更新斜線指令

- **假設** 全球 Codex 提示目錄中含有 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **當** 使用者執行 `openspec update`  
- **則** 利用共用斜線指令範本（含佔位符說明）刷新每個檔案  
- **且** 保留範本外的未管理內容  
- **且** 不在缺失時建立 Codex 提示檔案

#### 情境：為 GitHub Copilot 更新斜線指令

- **當** `.github/prompts/` 內包含 `openspec-proposal.prompt.md`、`openspec-apply.prompt.md` 和 `openspec-archive.prompt.md`  
- **則** 使用共用範本刷新檔案，並保留 YAML 範本頁首  
- **且** 僅更新標記間的 OpenSpec 管理區塊  
- **且** 範本包含對應工作流程階段指令說明

#### 情境：為 Gemini CLI 更新斜線指令

- **當** `.gemini/commands/openspec/` 內包含 `proposal.toml`、`apply.toml` 和 `archive.toml`  
- **則** 使用共用提案/套用/封存範本刷新檔案主體  
- **且** 僅取代 `prompt = """` 區塊內 `<!-- OPENSPEC:START -->` 與 `<!-- OPENSPEC:END -->` 間內容，保留 TOML 框架（`description`、`prompt`）結構完整  
- **且** 更新時不建立缺失 `.toml` 檔案，僅刷新既有 Gemini 指令

#### 情境：為 iFlow CLI 更新斜線指令

- **當** `.iflow/commands/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`  
- **則** 利用共用範本刷新檔案  
- **且** 保留含 `name`、`id`、`category` 與 `description` 欄位的 YAML 範本頁首  
- **且** 僅更新標記間的 OpenSpec 管理區塊  
- **且** 範本須包含對應工作流程階段指令說明

#### 情境：缺少斜線指令檔案

- **當** 工具缺少斜線指令檔案時  
- **則** 更新時不建立新檔案

### 需求：封存指令參數支援

封存斜線指令範本應支援接受變更 ID 參數（適用含 `$ARGUMENTS` 佔位符的工具）。

#### 情境：使用變更 ID 參數執行封存指令

- **當** 使用者輸入 `/openspec:archive <change-id>`，並提供變更 ID  
- **則** 範本應指示 AI 將提供的變更 ID 與 `openspec list` 核對  
- **且** 若有效，使用該 ID 進行封存  
- **且** 若錯誤則快速失敗

#### 情境：無參數呼叫封存指令（向下相容）

- **當** 使用者輸入 `/openspec:archive` 而無提供變更 ID  
- **則** 範本指示 AI 從上下文或執行 `openspec list` 辨識變更 ID  
- **且** 繼續現有行為（保有向下相容性）

#### 情境：OpenCode 封存範本產生

- **當** 產生 OpenCode 封存斜線指令檔案時  
- **則** 頁首包含 `$ARGUMENTS` 佔位符  
- **且** 使用清楚結構如 `<ChangeId>\n  $ARGUMENTS\n</ChangeId>` 表示所需參數  
- **且** 範本文字中包括驗證變更 ID 是否有效的步驟

## 邊緣情況

### 需求：錯誤處理

該指令需優雅處理邊緣案例。

#### 情境：檔案權限錯誤

- **當** 寫入檔案失敗  
- **則** 錯誤自然而然地冒泡，包含檔案路徑訊息

#### 情境：AI 工具檔案缺失

- **當** AI 工具設定檔不存在  
- **則** 跳過更新該檔案  
- **且** 不建立新檔案

#### 情境：自訂目錄名稱

- **當** 考慮自訂目錄名稱  
- **則** 本次變更不支援  
- **且** 採用預設目錄名稱 `openspec`

## 成功準則

使用者應能：

- 以單一指令更新 OpenSpec 指令  
- 獲得最新 AI 代理指令說明  
- 清楚看到更新成功的確認

更新流程應：

- 簡單且快速（不需版本檢查）  
- 可預期（每次產生相同結果）  
- 自成一體（不需網路）