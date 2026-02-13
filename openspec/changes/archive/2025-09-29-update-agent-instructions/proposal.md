# 更新 OpenSpec 代理指令說明

## 為什麼要更新

目前的 OpenSpec 代理指令需要更新，以遵循 AI 助理指示的最佳實踐（簡潔、清晰、去除歧義）、確保 CLI 命令與實際實現保持一致，並且正確記錄代理應遵循的三階段工作流程模式。

## 變更內容

### 核心結構改進
- **將三階段工作流程置於前端**，作為主要思考框架：
  1. 建立變更提案（proposal.md、spec 差異、design.md、tasks.md）
  2. 執行變更提案：
     - 先閱讀 proposal.md 了解變更內容
     - 如有設計文件，閱讀 design.md 以掌握技術背景
     - 閱讀 tasks.md 實作清單
     - 逐項執行任務
     - 任務完成後立即標記完成
  3. 變更提案歸檔（部署後使用 archive 命令）
- **將指令長度減半**，同時保持所有關鍵資訊
- **重構架構為明確層級**：核心工作流程 → 快速上手 → 指令 → 詳細說明 → 邊緣案例

### 決策清晰度提升
- **新增常見場景決策樹**（bug 與功能，是否需要提案）
- **移除模糊不清的判斷條件**，避免干擾代理決策
- **增加「執行任務前」檢查清單**，用於蒐集必要背景
- **增加「建立規格前」規則** — 先查驗現有規格，避免重複

### CLI 指令文件更新
- **完整命令文件說明覆蓋現有功能：**
  - `openspec init [path]` - 在專案中初始化 OpenSpec
  - `openspec list` - 列出所有啟動中變更（預設）
  - `openspec list --specs` - 列出所有規格
  - `openspec show [項目]` - 顯示變更或規格（自動判斷）
  - `openspec show` - 互動式選擇模式
  - `openspec diff [變更]` - 顯示變更的規格差異
  - `openspec validate [項目]` - 驗證變更或規格
  - `openspec archive [變更]` - 部署後歸檔完成的變更
  - `openspec update [路徑]` - 更新 OpenSpec 指令文件
- **說明所有旗標與選項：**
  - `--json` 用於程式化輸出格式
  - `--type change|spec` 用以消除歧義
  - `--skip-specs` 可用於純工具歸檔
  - `--strict` 嚴格驗證模式
  - `--no-interactive` 關閉提示對話
- **移除已棄用命令（如名詞優先語法 `openspec change show`）**
- **新增每個命令變體的具體範例**
- **文件化調試命令：**
  - `openspec show [change] --json --deltas-only` 用以檢查 delta 差異
  - `openspec validate [change] --strict` 進行嚴格完整驗證

### 規格檔案結構說明
- **完整規格檔案範例展示正確結構：**
  ```markdown
  ## ADDED Requirements
  ### Requirement: 清楚的需求陳述
  系統必須提供此功能...
  
  #### Scenario: 描述性情境名稱
  - **WHEN** 發生條件
  - **THEN** 預期結果
  - **AND** 額外結果
  ```
- **情境（Scenario）格式需求（關鍵，常見錯誤來源）：**
  - 必須用 `#### Scenario:` 標題（4個井字號）
  - 不得使用子彈清單或粗體文字代替
  - 每個需求至少包含一個情境
- **Delta 檔案位置說明：**
  - 規格檔置於 `changes/{name}/specs/` 目錄
  - Delta 將由這些規格自動擷取
  - 使用操作前綴詞：ADDED、MODIFIED、REMOVED、RENAMED

### 疑難排解章節
- **常見錯誤與解決方案：**
  - “Change must have at least one delta” → 確認 specs/ 目錄存在且內有 .md 檔
  - “Requirement must have at least one scenario” → 確認情境格式使用 `#### Scenario:`
  - 無響應的情境解析失敗 → 確認標題格式完全正確
- **Delta 偵測調試方法：**
  - 使用 `openspec show [change] --json --deltas-only` 查看解析到的 delta
  - 檢查規格檔是否含操作前綴（例如 ## ADDED Requirements）
  - 確認 specs/ 子目錄結構正確
- **驗證最佳實務：**
  - 建議總是使用 `--strict` 旗標進行完整檢查
  - 使用 JSON 輸出並配合工具查看：`--json | jq '.deltas'`

### 代理專用改進
- **執行流程明確步驟：**
  1. 閱讀 proposal.md 理解目標
  2. 閱讀 design.md（若存在）掌握技術決策
  3. 閱讀 tasks.md 得到實作清單
  4. 依序一一實作任務
  5. 任務完成後立即標記： `- [x] 任務名稱`
  6. 嚴禁跳過或批次標記完成任務
- **規格搜尋流程：** 
  - 建立新規格前，先用 `openspec list --specs` 查現有規格
  - 若功能已存在，優先修改既有規格避免重複
- **工具選擇矩陣** — 什麼時候用 Grep、Glob、Read
- **錯誤復原模式** — 常見失敗處理方法
- **上下文管理指南** — 任務前需閱讀項目
- **驗證流程** — 確認變更正確的步驟

### 最佳實踐章節
- **簡潔回答** — 適合時用一句話回答
- **具體準確** — 使用明確檔案路徑與行號（例：file.ts:42）
- **先從簡單開始** — 預設 <100 行、單檔實作
- **需複雜時須提供合理依據** — 會需要資料或效能指標

## 影響範圍

- 受影響規格：無（此為工具/文件改動）
- 受影響程式碼：
  - `src/core/templates/claude-template.ts` — 更新 CLAUDE.md 範本
- 受影響文件：
  - `openspec/README.md` — 主要 OpenSpec 指令說明
  - 由 `openspec init` 產生的 CLAUDE.md 文件

備註：此為工具及基礎架構更新，無須修改規格。歸檔時請使用指令 `openspec archive update-agent-instructions --skip-specs`。