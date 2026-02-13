# cli-artifact-workflow 規範

## 目的
待定 - 由封存變更 add-artifact-workflow-cli 建立。封存完成後更新目的說明。

## 需求

### 需求：狀態指令

系統必須顯示變更的 artifact 完成狀態，包括被構建（空白）的變更。

> **修正錯誤**：先前需 `proposal.md` 存在於 `getActiveChangeIds()`。

#### 情境：顯示所有狀態

- **當** 使用者執行 `openspec status --change <id>` 時
- **則** 系統顯示每個 artifact 及狀態指示符：
  - `[x]` 表示完成的 artifact
  - `[ ]` 表示就緒的 artifact
  - `[-]` 表示阻塞的 artifact（同時列出缺少的依賴）

#### 情境：狀態顯示完成摘要

- **當** 使用者執行 `openspec status --change <id>` 時
- **則** 輸出包含完成百分比及計數（例如，「2/4 artifacts complete」）

#### 情境：狀態 JSON 輸出

- **當** 使用者執行 `openspec status --change <id> --json` 時
- **則** 系統輸出包含 changeName、schemaName、isComplete 和 artifacts 陣列的 JSON

#### 情境：狀態 JSON 包含 apply 需求

- **當** 使用者執行 `openspec status --change <id> --json` 時
- **則** 系統輸出 JSON 包含：
  - `changeName`、`schemaName`、`isComplete`、`artifacts` 陣列
  - `applyRequires`：需要 apply 階段的 artifact ID 陣列

#### 情境：對 scaffolded 變更查詢狀態

- **當** 使用者於無 artifacts 的變更執行 `openspec status --change <id>` 時
- **則** 系統顯示所有 artifacts 與其狀態
- **且** 無依賴之 root artifacts 以就緒 `[ ]` 顯示
- **且** 依賴的 artifact 顯示阻塞 `[-]`

#### 情境：缺少 change 參數

- **當** 使用者執行 `openspec status` 未帶 `--change`
- **則** 系統顯示錯誤並列出可用變更
- **且** 包含 scaffolded 變更（無 proposal.md 的目錄）

#### 情境：未知變更

- **當** 使用者執行 `openspec status --change unknown-id`
- **且** 目錄 `openspec/changes/unknown-id/` 不存在
- **則** 系統顯示錯誤，並列出所有可用的變更目錄

### 需求：指令說明指令

系統必須輸出用於建立 artifact 的豐富說明，包括 scaffolded 變更的說明。

#### 情境：顯示豐富說明

- **當** 使用者執行 `openspec instructions <artifact> --change <id>`
- **則** 系統輸出：
  - Artifact 元資料（ID、輸出路徑、描述）
  - 範本內容
  - 依賴狀態（完成 / 缺失）
  - 可解鎖的 artifacts（完成後可用的項目）

#### 情境：指令說明 JSON 輸出

- **當** 使用者執行 `openspec instructions <artifact> --change <id> --json`
- **則** 系統輸出符合 ArtifactInstructions 介面的 JSON

#### 情境：未知 artifact

- **當** 使用者執行 `openspec instructions unknown-artifact --change <id>`
- **則** 系統顯示錯誤並列出該 schema 之有效 artifact ID

#### 情境：artifact 有未滿足依賴

- **當** 使用者要求阻塞 artifact 的說明
- **則** 系統顯示說明並包含缺少依賴的警告

#### 情境：scaffolded 變更的指令說明

- **當** 使用者對 scaffolded 變更執行 `openspec instructions proposal --change <id>`
- **則** 系統輸出建立 proposal 的範本與元資料
- **且** 不需已有任何 artifact

### 需求：範本指令

系統必須顯示 schema 中所有 artifacts 的解析後範本路徑。

#### 情境：列出預設 schema 範本路徑

- **當** 使用者執行 `openspec templates`
- **則** 系統顯示每個 artifact 及其使用預設 schema 解析後的範本路徑

#### 情境：列出自訂 schema 範本路徑

- **當** 使用者執行 `openspec templates --schema tdd`
- **則** 系統顯示指定 schema 的範本路徑

#### 情境：範本 JSON 輸出

- **當** 使用者執行 `openspec templates --json`
- **則** 系統輸出 artifact ID 對應範本路徑的 JSON

#### 情境：範本解析來源

- **當** 顯示範本路徑時
- **則** 系統指示每個範本為使用者覆寫或套件內建

### 需求：新建變更指令

系統必須建立新的變更目錄並進行驗證。

#### 情境：建立有效變更

- **當** 使用者執行 `openspec new change add-feature`
- **則** 系統建立 `openspec/changes/add-feature/` 目錄

#### 情境：無效變更名稱

- **當** 使用者執行 `openspec new change "Add Feature"`（名稱無效）
- **則** 系統顯示驗證錯誤及指引

#### 情境：重複變更名稱

- **當** 使用者執行 `openspec new change existing-change` （已存在）
- **則** 系統顯示錯誤，指出變更已存在

#### 情境：建立時帶描述

- **當** 使用者執行 `openspec new change add-feature --description "Add new feature"`
- **則** 系統建立變更目錄，並將描述寫入 README.md

### 需求：Schema 選擇

系統必須支援工作流程指令的自訂 schema 選擇。

#### 情境：預設 schema

- **當** 使用者執行工作流程指令，未指定 `--schema`
- **則** 系統使用 "spec-driven" schema

#### 情境：自訂 schema

- **當** 使用者執行 `openspec status --change <id> --schema tdd`
- **則** 系統針對 artifact 圖使用指定的 schema

#### 情境：未知 schema

- **當** 使用者指定未知的 schema
- **則** 系統顯示錯誤並列出可用 schemas

### 需求：輸出格式化

系統必須提供一致的輸出格式。

#### 情境：彩色輸出

- **當** 終端機支援顏色
- **則** 狀態指示符使用顏色：綠色（完成）、黃色（就緒）、紅色（阻塞）

#### 情境：無彩色輸出

- **當** 使用 `--no-color` 或設定 NO_COLOR 環境變數
- **則** 輸出僅使用文字指示，無 ANSI 色彩

#### 情境：進度指示

- **當** 載入變更狀態需時較長
- **則** 系統顯示讀取轉圈（spinner）動畫

### 需求：實驗性隔離

系統必須以隔離方式實作 artifact 工作流程指令，方便移除。

#### 情境：單檔實作

- **當** 實作 artifact workflow 功能
- **則** 所有指令集中在 `src/commands/artifact-workflow.ts`

#### 情境：說明文字標記

- **當** 使用者執行任何 artifact workflow 指令的 `--help`
- **則** 說明文字標明該指令為實驗性功能

### 需求：Schema Apply 區塊

系統必須支援 schema 定義中的 `apply` 區塊，控制何時及如何開始實作。

#### 情境：有 apply 區塊的 schema

- **當** schema 定義有 `apply` 區塊
- **則** 系統使用 `apply.requires` 判斷 apply 前必須完成的 artifacts
- **且** 使用 `apply.tracks` 指定追蹤進度的檔案（或 null 表示無）
- **且** 使用 `apply.instruction` 提供給 agent 的指引文字

#### 情境：無 apply 區塊的 schema

- **當** schema 無 `apply` 區塊
- **則** 系統要求所有 artifacts 須存在才能執行 apply
- **且** 使用預設說明：「所有 artifacts 已完成。即將進入實作階段。」

### 需求：Apply 指令說明

系統必須透過 `openspec instructions apply` 產生與 schema 相關的 apply 指令說明。

#### 情境：產生 apply 說明

- **當** 使用者執行 `openspec instructions apply --change <id>`
- **且** 所有必需的 artifacts（依 schema 的 `apply.requires`）存在
- **則** 系統輸出：
  - 所有現有 artifacts 的上下文檔案
  - schema 特定的指令說明文字
  - 進度追蹤檔案路徑（若 `apply.tracks` 已設定）

#### 情境：apply 因缺少 artifact 阻塞

- **當** 使用者執行 `openspec instructions apply --change <id>`
- **且** 必需的 artifacts 缺失
- **則** 系統顯示 apply 被阻塞
- **且** 列出必須先建立的 artifacts

#### 情境：apply 指令說明 JSON 輸出

- **當** 使用者執行 `openspec instructions apply --change <id> --json`
- **則** 系統輸出 JSON，包含：
  - `contextFiles`：現有 artifacts 的路徑陣列
  - `instruction`：apply 的指令說明文字
  - `tracks`：進度追蹤檔案路徑或 null
  - `applyRequires`：必需 artifact ID 清單

## 移除的需求

### 需求：下一步指令

**原因**：與狀態指令重複 — `openspec status` 已顯示哪個 artifact 是「就緒」（status: "ready"）、阻塞或已完成。

**遷移方案**：使用 `openspec status --change <id> --json` 並過濾狀態為 `"ready"` 的 artifacts，找出下一個可建立的 artifact。