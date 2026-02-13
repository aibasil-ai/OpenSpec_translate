# CLI 初始規範

## 目的

`openspec init` 指令應該在任何專案中建立完整的 OpenSpec 目錄結構，使團隊能立即採用 OpenSpec 慣例，並支援多種 AI 程式碼助理。

## 要求
### 要求：進度指示器

指令在初始化過程中，必須顯示進度指示器，以提供每個步驟的清晰反饋。

#### 情境：顯示初始化進度

- **當** 執行初始化步驟時
- **則** 背景靜默地驗證環境（除非錯誤，否則不輸出）
- **並且** 使用 ora 旋轉器顯示進度：
  - 顯示旋轉：「⠋ 建立 OpenSpec 結構中...」
  - 成功後顯示：「✔ OpenSpec 結構已建立」
  - 顯示旋轉：「⠋ 配置 AI 工具中...」
  - 成功後顯示：「✔ AI 工具已配置」

### 要求：目錄建立
指令必須建立完整的 OpenSpec 目錄結構，包含所有必需目錄和檔案。

#### 情境：建立 OpenSpec 結構
- **當** 執行 `openspec init`
- **則** 建立以下目錄結構：
```
openspec/
├── project.md
├── AGENTS.md
├── specs/
└── changes/
    └── archive/
```

### 要求：檔案產生
指令必須產生必需的範本檔案並填寫適當內容以供立即使用。

#### 情境：產生範本檔案
- **當** 初始化 OpenSpec
- **則** 產生 `openspec/AGENTS.md` ，包含完整的 OpenSpec AI 助理使用說明
- **並且** 產生 `project.md`，提供專案上下文範本

### 要求：AI 工具配置
指令必須使用分組選擇體驗配置 AI 程式碼助理的 OpenSpec 說明，讓團隊能啟用原生整合，同時持續提供其他助理指導。

#### 情境：提示 AI 工具選擇
- **當** 在互動模式執行時
- **則** 顯示多選精靈，將選項分為兩個標題：
  - **原生支援提供者**：顯示每個可用的第一方整合（如 Claude Code、Cursor、OpenCode 等）與勾選框
  - **其他工具**：說明根目錄的 `AGENTS.md` 佈局檔始終會為符合 AGENTS 的助理產生，且不可取消選擇
- **並且** 已配置的原生工具標示「(已配置)」，表示選擇它會重新整理管理內容
- **並且** 欄位中未啟用或尚未提供者標示為「即將上線」，讓使用者知道目前無法選擇
- **並且** 即使未選擇任何原生提供者也能確認，因為根目錄佈局預設啟用
- **並且** 在延伸模式中，基礎提示文案改為「您想新增或重新整理哪些原生支援的 AI 工具？」

### 要求：AI 工具配置細節

指令必須使用標記系統，正確配置所選 AI 工具的 OpenSpec 特定說明。

#### 情境：配置 Claude Code

- **當** 選擇 Claude Code
- **則** 建立或更新專案根目錄（非 openspec/）的 `CLAUDE.md`
- **並且** 在管理區塊填入簡短的佈局，指向 `@/openspec/AGENTS.md` 以引導團隊成員

#### 情境：配置 CodeBuddy Code

- **當** 選擇 CodeBuddy Code
- **則** 建立或更新專案根目錄（非 openspec/）的 `CODEBUDDY.md`
- **並且** 管理區塊填入簡短佈局，指向 `@/openspec/AGENTS.md`

#### 情境：配置 Cline

- **當** 選擇 Cline
- **則** 建立或更新專案根目錄（非 openspec/）的 `CLINE.md`
- **並且** 管理區塊填入簡短佈局，指向 `@/openspec/AGENTS.md`

#### 情境：配置 iFlow CLI

- **當** 選擇 iFlow CLI
- **則** 建立或更新專案根目錄（非 openspec/）的 `IFLOW.md`
- **並且** 管理區塊填入簡短佈局，指向 `@/openspec/AGENTS.md`

#### 情境：建立全新 CLAUDE.md

- **當** `CLAUDE.md` 不存在
- **則** 新建檔案，內容包含以標記包覆的範例說明，強調所有完整流程留在 `openspec/AGENTS.md`：
```markdown
<!-- OPENSPEC:START -->
# OpenSpec Instructions

This project uses OpenSpec to manage AI assistant workflows.

- Full guidance lives in '@/openspec/AGENTS.md'.
- Keep this managed block so 'openspec update' can refresh the instructions.
<!-- OPENSPEC:END -->
```

### 要求：互動模式
指令必須提供一個互動式選單，清晰指導使用者進行 AI 工具選擇與導覽。

#### 情境：顯示互動選單
- **當** 在全新或延伸模式執行
- **則** 顯示循環選取選單，使用者可用空白鍵切換工具狀態，Enter 查看/確認所選
- **並且** 當在非已選擇工具的高亮項按 Enter 時，自動加入該工具再切換至檢視確認，使該工具被配置
- **並且** 已配置工具標示「(已配置)」；無法選擇項目標示「即將上線」
- **並且** 延伸模式中提示文案變更為「您想新增或重新整理哪些 AI 工具？」
- **並且** 內嵌顯示指示文字，說明空白鍵切換工具，Enter 在檢視前先選擇高亮工具

### 要求：安全檢查
指令必須執行安全確認，避免覆寫既有結構並確保權限正常。

#### 情境：偵測既有初始化
- **當** 已存在 `openspec/` 目錄
- **則** 告知使用者 OpenSpec 已初始化，略過重建基底結構並進入延伸模式
- **並且** 繼續執行 AI 工具選擇步驟，以便可新增更多工具
- **並且** 僅在使用者拒絕新增任何 AI 工具時顯示「已初始化」錯誤訊息

### 要求：成功輸出

指令初始化成功後，必須提供清楚且具行動指示的下一步說明。

#### 情境：顯示成功訊息
- **當** 初始化成功完成
- **則** 提示：「請說明來自 openspec/AGENTS.md 的 OpenSpec 工作流程，以及我應如何與您協作本專案」

#### 情境：顯示重新啟動指示
- **當** 初始化完成且已建立或重新整理工具
- **則** 在「下一步」區前顯著顯示重新啟動指令
- **並且** 提醒使用者斜線指令於啟動時載入
- **並且** 指示使用者重新啟動程式碼助理，確保 /openspec 指令顯示

### 要求：退出代碼

指令必須使用一貫的退出代碼，以代表不同失敗模式。

#### 情境：回傳退出代碼

- **當** 指令結束
- **則** 回傳對應退出代碼：
  - 0：成功
  - 1：一般錯誤（包含 OpenSpec 已存在）
  - 2：權限不足（留作未來用途）
  - 3：使用者取消操作（留作未來用途）

### 要求：額外 AI 工具初始化
`openspec init` 必須允許使用者於初次設定後新增其他 AI 助理的配置檔。

#### 情境：初次設定後追加工具配置
- **給定** 已存在 `openspec/` 目錄且至少含有一個 AI 工具檔案
- **當** 使用者執行 `openspec init` 並選擇不同的支援工具
- **則** 產生該工具設定檔，並使用 OpenSpec 標記機制，與首次初始化相同方式
- **並且** 既有工具配置檔不受影響，僅重新整理管理區塊
- **並且** 退出代碼為 0，並顯示成功摘要，高亮新加入的工具檔案

### 要求：成功輸出增強
`openspec init` 完成初始或延伸模式時，必須彙整和展示工具操作摘要。

#### 情境：顯示工具摘要
- **當** 命令成功完成時
- **則** 顯示已建立、重新整理或跳過的工具分類摘要（含已配置跳過項）
- **並且** 依所選工具名稱個人化「下一步」標題，如無工具則以泛用標籤代替

### 要求：退出代碼調整
`openspec init` 在延伸模式未選擇新增原生工具時，視為成功刷新。

#### 情境：允許空白延伸執行
- **當** OpenSpec 已初始化且使用者未新增任何原生工具
- **則** 成功完成，並刷新根目錄的 `AGENTS.md` 佈局
- **並且** 退出代碼為 0

### 要求：斜線指令配置
初始化指令必須為支援的編輯器生成斜線指令檔案，使用共享範本。

#### 情境：為 Antigravity 生成斜線指令
- **當** 使用者選擇 Antigravity
- **則** 建立 `.agent/workflows/openspec-proposal.md`、`.agent/workflows/openspec-apply.md` 和 `.agent/workflows/openspec-archive.md`
- **並且** 每檔案以 YAML 前置物件開頭，只含 `description: <階段摘要>` 欄位，後接用管理標記包覆的共享 OpenSpec 工作流程說明
- **並且** 工作流程主體包括與其他工具相同的提案／套用／歸檔指引，使 Antigravity 行為類似 Windsurf，指向 `.agent/workflows/` 目錄

#### 情境：為 Claude Code 生成斜線指令
- **當** 選擇 Claude Code
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md`、`.claude/commands/openspec/archive.md`
- **並且** 檔案內容使用共享範本，命令文字與其他工具一致
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 CodeBuddy Code 生成斜線指令
- **當** 選擇 CodeBuddy Code
- **則** 建立 `.codebuddy/commands/openspec/proposal.md`、`.codebuddy/commands/openspec/apply.md`、`.codebuddy/commands/openspec/archive.md`
- **並且** 使用包含 CodeBuddy 相容 YAML 前置物件的共享範本，包含 `description` 與 `argument-hint` 欄位
- **並且** `argument-hint` 參數以中括號語法（如 `[change-id]`）
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Cline 生成斜線指令
- **當** 選擇 Cline
- **則** 建立 `.clinerules/workflows/openspec-proposal.md`、`.clinerules/workflows/openspec-apply.md`、`.clinerules/workflows/openspec-archive.md`
- **並且** 使用共享範本使命令文字與其他工具一致
- **並且** 加入 Cline 專用的 Markdown 標頭前置物件
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Crush 生成斜線指令
- **當** 選擇 Crush
- **則** 建立 `.crush/commands/openspec/proposal.md`、`.crush/commands/openspec/apply.md`、`.crush/commands/openspec/archive.md`
- **並且** 使用共享範本使命令文字與其他工具一致
- **並且** 加入 Crush 專屬的 OpenSpec 分類與標籤前置物件
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Cursor 生成斜線指令
- **當** 選擇 Cursor
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md`、`.cursor/commands/openspec-archive.md`
- **並且** 使用共享範本使命令文字與其他工具一致
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Continue 生成斜線指令
- **當** 選擇 Continue
- **則** 建立 `.continue/prompts/openspec-proposal.prompt`、`.continue/prompts/openspec-apply.prompt`、`.continue/prompts/openspec-archive.prompt`
- **並且** 使用共享範本使命令文字與其他工具一致
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Factory Droid 生成斜線指令
- **當** 選擇 Factory Droid
- **則** 建立 `.factory/commands/openspec-proposal.md`、`.factory/commands/openspec-apply.md`、`.factory/commands/openspec-archive.md`
- **並且** 使用包含 Factory 相容 YAML 前置物件（`description` 和 `argument-hint` 欄位）的共享範本
- **並且** 範本正文包含 `$ARGUMENTS` 佔位符，使 droid 可接收使用者輸入
- **並且** 生成內容包覆 OpenSpec 管理標記，以確保 `openspec update` 能安全刷新指令

#### 情境：為 OpenCode 生成斜線指令
- **當** 選擇 OpenCode
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md`、`.opencode/commands/openspec-archive.md`
- **並且** 使用共享範本使命令文字與其他工具一致
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Windsurf 生成斜線指令
- **當** 選擇 Windsurf
- **則** 建立 `.windsurf/workflows/openspec-proposal.md`、`.windsurf/workflows/openspec-apply.md`、`.windsurf/workflows/openspec-archive.md`
- **並且** 使用包覆 OpenSpec 標記的共享範本，使工作流程文字與其他工具一致
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Kilo Code 生成斜線指令
- **當** 選擇 Kilo Code
- **則** 建立 `.kilocode/workflows/openspec-proposal.md`、`.kilocode/workflows/openspec-apply.md`、`.kilocode/workflows/openspec-archive.md`
- **並且** 使用包覆 OpenSpec 標記的共享範本，使工作流程文字與其他工具一致
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 Codex 生成斜線指令
- **當** 選擇 Codex
- **則** 建立全域提示檔於 `~/.codex/prompts/openspec-proposal.md`、`~/.codex/prompts/openspec-apply.md`、`~/.codex/prompts/openspec-archive.md`（或若設置 `$CODEX_HOME` 則改為 `$CODEX_HOME/prompts`）
- **並且** 使用共享範本，將首個有序佔位符（`$1`）映射到主要使用者輸入（例如變更識別碼或問題文字）
- **並且** 生成內容包覆 OpenSpec 標記，使 `openspec update` 能刷新提示內容而不影響周圍自訂說明

#### 情境：為 GitHub Copilot 生成斜線指令
- **當** 選擇 GitHub Copilot
- **則** 建立 `.github/prompts/openspec-proposal.prompt.md`、`.github/prompts/openspec-apply.prompt.md`、`.github/prompts/openspec-archive.prompt.md`
- **並且** 每檔案包含 YAML 前置物件，含有描述該工作流程階段的 `description` 欄位
- **並且** 範本中包含 `$ARGUMENTS` 佔位符以捕捉使用者輸入
- **並且** 使用包覆 OpenSpec 標記的共享範本，使 `openspec update` 可刷新內容
- **並且** 範本包含相關工作流程階段說明

#### 情境：為 Gemini CLI 生成斜線指令
- **當** 選擇 Gemini CLI
- **則** 建立 `.gemini/commands/openspec/proposal.toml`、`.gemini/commands/openspec/apply.toml`、`.gemini/commands/openspec/archive.toml`
- **並且** 每檔案以 TOML 格式，設定階段特定的 `description = "<摘要>"`，及包含共享 OpenSpec 範本的多行 `prompt = """` 區塊
- **並且** 將 OpenSpec 管理標記（`<!-- OPENSPEC:START -->` / `<!-- OPENSPEC:END -->`）放在 `prompt` 內容內，讓 `openspec update` 能安全更新標記區塊間內容而不改動 TOML 框架
- **並且** 指令文字與其他工具中使用的提案／套用／歸檔範本保持一致

#### 情境：為 iFlow CLI 生成斜線指令
- **當** 選擇 iFlow CLI
- **則** 建立 `.iflow/commands/openspec-proposal.md`、`.iflow/commands/openspec-apply.md`、`.iflow/commands/openspec-archive.md`
- **並且** 使用共享範本使命令文字與其他工具一致
- **並且** 每檔案包含 YAML 前置物件，含 `name`、`id`、`category` 與 `description` 欄位
- **並且** 生成內容包覆 OpenSpec 管理標記，讓 `openspec update` 可安全刷新指令區塊
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

#### 情境：為 RooCode 生成斜線指令
- **當** 選擇 RooCode
- **則** 建立 `.roo/commands/openspec-proposal.md`、`.roo/commands/openspec-apply.md`、`.roo/commands/openspec-archive.md`
- **並且** 使用共享範本使命令文字與其他工具一致
- **並且** 僅包含簡單 Markdown 標題（如 `# OpenSpec: Proposal`），不含 YAML 前置物件
- **並且** 生成內容在適用時包覆 OpenSpec 管理標記，讓 `openspec update` 可安全刷新指令
- **並且** 範本包含相關 OpenSpec 工作流程階段說明

### 要求：非互動模式
指令必須支援透過命令列選項進行非互動式操作，以利自動化與 CI/CD 使用。

#### 情境：非互動式選擇所有工具
- **當** 執行時帶 `--tools all`
- **則** 自動選擇所有可用 AI 工具，無需提示
- **並且** 使用這些工具繼續初始化

#### 情境：非互動式選擇特定工具
- **當** 執行時帶 `--tools claude,cursor`
- **則** 解析逗號分隔工具 ID，並驗證其有效性
- **並且** 僅使用指定有效工具繼續初始化

#### 情境：非互動式跳過工具配置
- **當** 執行時帶 `--tools none`
- **則** 完全跳過 AI 工具配置
- **並且** 僅建立 OpenSpec 目錄結構及範本檔案

#### 情境：工具規格錯誤
- **當** `--tools` 含有不在 AI 工具註冊表的 ID
- **則** 退出代碼為 1，並顯示可用值（`all`、`none` 或支援中工具 ID）

#### 情境：說明提示列出可用工具 ID
- **當** 顯示 `openspec init` CLI 說明
- **則** 在 `--tools` 選項說明中顯示有效值，來源自 AI 工具註冊表

### 要求：根目錄說明佈局
`openspec init` 必須持續建立根目錄 `AGENTS.md` 佈局檔，確保每個團隊成員都能找到主要的 OpenSpec 指令說明。

#### 情境：建立根目錄 `AGENTS.md`
- **給定** 專案中可能已有或無 `AGENTS.md`
- **當** 初始化完成於全新或延伸模式
- **則** 在版本庫根目錄建立或更新 `AGENTS.md`，採用 `TemplateManager.getAgentsStandardTemplate()` 的管理標記區塊
- **並且** 保留標記外既有內容，僅替換標記內部的佈局文字
- **並且** 不管選擇哪個原生 AI 工具都會建立此佈局檔

## 為什麼

手動建立 OpenSpec 目錄結構容易出錯並增加採用門檻。標準化的初始化指令確保：
- 專案間結構一致
- 必備的 AI 指令檔案恆在
- 新專案快速上手
- 從一開始即有清楚慣例