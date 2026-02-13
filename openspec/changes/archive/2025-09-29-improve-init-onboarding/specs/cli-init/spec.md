```markdown
## MODIFIED Requirements
### Requirement: AI Tool Configuration

The command SHALL configure AI coding assistants with OpenSpec instructions based on user selection.

#### Scenario: Prompting for AI tool selection

- **WHEN** run interactively
- **THEN** prompt the user with "Which AI tools do you use?" using a multi-select menu
- **AND** list every available tool with a checkbox:
  - Claude Code (creates or refreshes CLAUDE.md and slash commands)
  - Cursor (creates or refreshes `.cursor/commands/*` slash commands)
  - AGENTS.md standard (creates or refreshes AGENTS.md with OpenSpec markers)
- **AND** show "(already configured)" beside tools whose managed files exist so users understand selections will refresh content
- **AND** treat disabled tools as "coming soon" and keep them unselectable
- **AND** allow confirming with Enter after selecting one or more tools

### Requirement: AI Tool Configuration Details

The command SHALL properly configure selected AI tools with OpenSpec-specific instructions using a marker system.

#### Scenario: Configuring Claude Code

- **WHEN** Claude Code is selected
- **THEN** create or update `CLAUDE.md` in the project root directory (not inside openspec/)

#### Scenario: Creating new CLAUDE.md

- **WHEN** CLAUDE.md does not exist
- **THEN** create new file with OpenSpec content wrapped in markers:
```markdown
<!-- OPENSPEC:START -->
# OpenSpec Instructions

Instructions for AI coding assistants using OpenSpec for spec-driven development.

## TL;DR Quick Checklist
- Search existing work: `openspec spec list --long`, `openspec list`
- Decide scope: new capability vs modify existing capability
- Pick a unique `change-id`: verb-led kebab-case (`add-`, `update-`, `remove-`, `refactor-`)
- Scaffold: `proposal.md`, `tasks.md`, optional `design.md`, and spec deltas
- Validate with `openspec validate [change-id] --strict`
- Request approval before implementation
<!-- OPENSPEC:END -->
```

#### Scenario: Updating existing CLAUDE.md

- **WHEN** CLAUDE.md already exists
- **THEN** preserve all existing content
- **AND** insert OpenSpec content at the beginning of the file using markers
- **AND** ensure markers don't duplicate if they already exist

#### Scenario: Managing content with markers

- **WHEN** using the marker system
- **THEN** use `<!-- OPENSPEC:START -->` to mark the beginning of managed content
- **AND** use `<!-- OPENSPEC:END -->` to mark the end of managed content
- **AND** allow OpenSpec to update its content without affecting user customizations
- **AND** preserve all content outside the markers intact

### Requirement: Interactive Mode

The command SHALL provide an interactive menu for AI tool selection with clear navigation instructions.

#### Scenario: Displaying interactive menu

- **WHEN** run
- **THEN** prompt the user with: "Which AI tools do you use?"
- **AND** show a checkbox-based multi-select menu with available tools (Claude Code, Cursor, AGENTS.md standard)
- **AND** show disabled options as "coming soon" (not selectable)
- **AND** display inline help indicating Space toggles selections and Enter confirms

#### Scenario: Navigating the menu

- **WHEN** the user is in the menu
- **THEN** allow arrow keys to move between options
- **AND** allow Spacebar to toggle the highlighted option
- **AND** allow Enter key to confirm all current selections

### Requirement: Success Output

The command SHALL provide clear, actionable next steps upon successful initialization.

#### Scenario: Displaying success message

- **WHEN** initialization completes successfully
- **THEN** display a success banner followed by actionable prompts tailored to the selected tools
- **AND** summarize which assistant files were created versus refreshed (e.g., `CLAUDE.md (created)`, `.cursor/commands/openspec-apply.md (refreshed)`)
- **AND** include copy-pasteable onboarding prompts for each configured assistant, replacing placeholder text ([YOUR FEATURE HERE]) with real guidance to customize
- **AND** reference AGENTS.md-compatible assistants when no tool-specific file exists (e.g., when only AGENTS.md standard is selected)
```
  
繁體中文翻譯如下：

```markdown
## 修改後需求
### 需求：AI 工具配置

此指令應根據使用者選擇，使用 OpenSpec 指令配置 AI 程式輔助工具。

#### 情境：提示選擇 AI 工具

- **當** 以互動模式執行時
- **則** 以多選清單詢問使用者「你使用哪些 AI 工具？」
- **並且** 列出所有可用工具並附上核取方塊：
  - Claude Code（建立或更新 CLAUDE.md 及斜線指令）
  - Cursor（建立或更新 `.cursor/commands/*` 斜線指令）
  - AGENTS.md 標準（建立或更新含 OpenSpec 標記的 AGENTS.md）
- **並且** 在已管理檔案存在的工具名稱旁顯示「（已配置）」以提示使用者該選項將更新內容
- **並且** 對尚未啟用的工具顯示「即將推出」並禁止選取
- **並且** 可按 Enter 確認選取一個或多個工具

### 需求：AI 工具配置細節

此指令應使用標記系統，對所選 AI 工具進行 OpenSpec 專用指令的正確配置。

#### 情境：配置 Claude Code

- **當** 選擇 Claude Code
- **則** 在專案根目錄建立或更新 `CLAUDE.md`（不放在 openspec/ 內）

#### 情境：新建 CLAUDE.md

- **當** `CLAUDE.md` 不存在
- **則** 建立檔案並以標記包裹以下 OpenSpec 內容：
```markdown
<!-- OPENSPEC:START -->
# OpenSpec 指令說明

使用 OpenSpec 以規格驅動開發的 AI 程式輔助工具指令。

## 內容快覽重點
- 搜尋既有工作：`openspec spec list --long`、`openspec list`
- 決定範圍：新增功能或修改現有功能
- 選擇唯一的 `change-id`：以動詞開頭的 kebab-case（`add-`、`update-`、`remove-`、`refactor-`）
- 建立腳手架：`proposal.md`、`tasks.md`、可選 `design.md` 以及規格差異檔
- 使用 `openspec validate [change-id] --strict` 驗證
- 實作前請求核准
<!-- OPENSPEC:END -->
```

#### 情境：更新既有 CLAUDE.md

- **當** `CLAUDE.md` 已存在
- **則** 保留原檔內容
- **並且** 在檔案開頭插入以標記包裹的 OpenSpec 內容
- **並且** 確保標記不會重複出現

#### 情境：使用標記管理內容

- **當** 使用標記系統
- **則** 使用 `<!-- OPENSPEC:START -->` 標記管理內容起點
- **並且** 使用 `<!-- OPENSPEC:END -->` 標記管理內容終點
- **並且** 允許 OpenSpec 更新標記區塊內內容，不影響使用者自訂
- **並且** 保留標記外的所有內容不動

### 需求：互動模式

此指令應提供 AI 工具選擇的互動式選單，以及清楚的操作提示。

#### 情境：顯示互動選單

- **當** 執行時
- **則** 提示使用者：「你使用哪些 AI 工具？」
- **並且** 顯示附有核取方塊的多選清單，列出可用工具（Claude Code、Cursor、AGENTS.md 標準）
- **並且** 禁用選項顯示為「即將推出」（不可選取）
- **並且** 顯示內嵌提示，告知空白鍵切換選擇，Enter 確認

#### 情境：選單操作方式

- **當** 使用者於選單內
- **則** 允許用方向鍵移動焦點
- **並且** 允許用空白鍵切換當前焦點項目選取狀態
- **並且** 允許用 Enter 鍵確認所有當前選項

### 需求：成功訊息輸出

此指令應在初始化成功後，提供清楚且具體的後續行動指示。

#### 情境：顯示成功訊息

- **當** 初始化成功完成
- **則** 顯示成功橫幅，接著根據所選工具給出具操作性的提示
- **並且** 概述建立或更新的輔助檔案，如 `CLAUDE.md (已建立)`、`.cursor/commands/openspec-apply.md (已更新)`
- **並且** 附上可複製貼上的導入提示給每個被配置的輔助工具，並用實際指導取代占位文字（[YOUR FEATURE HERE]）
- **並且** 若僅選擇 AGENTS.md 標準且無專屬工具檔，則引用 AGENTS.md 相容的輔助提示
```