# cli-artifact-workflow 規範

## 目的
CLI 指令用於工件流程操作，向使用者和代理暴露工件圖和指令載入功能。指令為頂層設計以提升流暢的用戶體驗，並獨立實作以方便移除。

## 新增需求

### 需求：狀態指令
系統必須顯示變更的工件完成狀態。

#### 情境：顯示所有狀態
- **當** 使用者執行 `openspec status --change <id>`
- **則** 系統顯示每個工件及狀態指示器：
  - `[x]` 代表已完成的工件
  - `[ ]` 代表準備好的工件
  - `[-]` 代表被阻擋的工件（並列出缺少的依賴）

#### 情境：狀態顯示完成摘要
- **當** 使用者執行 `openspec status --change <id>`
- **則** 輸出包含完成百分比和數量（例如：「2/4 個工件完成」）

#### 情境：狀態 JSON 輸出
- **當** 使用者執行 `openspec status --change <id> --json`
- **則** 系統輸出包含 changeName、schemaName、isComplete 及 artifacts 陣列的 JSON

#### 情境：缺少變更參數
- **當** 使用者執行 `openspec status` 未帶 `--change`
- **則** 系統顯示錯誤並列出可用變更清單

#### 情境：未知變更
- **當** 使用者執行 `openspec status --change unknown-id`
- **則** 系統顯示錯誤，指出該變更不存在

### 需求：下一步指令
系統必須顯示哪些工件已準備好可被建立。

#### 情境：顯示準備好的工件
- **當** 使用者執行 `openspec next --change <id>`
- **則** 系統列出所有依賴皆滿足的工件

#### 情境：沒有工件準備好
- **當** 所有工件都完成或被阻擋
- **則** 系統表示沒有工件可準備，就緒工件說明原因

#### 情境：所有工件完成
- **當** 該變更中的所有工件均完成
- **則** 系統顯示變更已完成

#### 情境：下一步 JSON 輸出
- **當** 使用者執行 `openspec next --change <id> --json`
- **則** 系統輸出準備好工件 ID 的 JSON 陣列

### 需求：指令說明指令
系統必須輸出建立工件的豐富指令說明。

#### 情境：顯示豐富指令說明
- **當** 使用者執行 `openspec instructions <artifact> --change <id>`
- **則** 系統輸出：
  - 工件的元資料（ID、輸出路徑、描述）
  - 範本內容
  - 依賴狀態（完成／缺失）
  - 解鎖工件（完成後解鎖的項目）

#### 情境：指令說明 JSON 輸出
- **當** 使用者執行 `openspec instructions <artifact> --change <id> --json`
- **則** 系統輸出符合 ArtifactInstructions 介面的 JSON

#### 情境：未知工件
- **當** 使用者執行 `openspec instructions unknown-artifact --change <id>`
- **則** 系統顯示錯誤，列出該 schema 有效的工件 ID

#### 情境：工件有未符合依賴
- **當** 使用者請求被阻擋工件的指令說明
- **則** 系統顯示指令說明並附上缺少依賴的警告

### 需求：範本指令
系統必須顯示 schema 中所有工件已解析的範本路徑。

#### 情境：使用預設 schema 列出範本路徑
- **當** 使用者執行 `openspec templates`
- **則** 系統顯示使用預設 schema 的每個工件及其解析後的範本路徑

#### 情境：使用自定義 schema 列出範本路徑
- **當** 使用者執行 `openspec templates --schema tdd`
- **則** 系統顯示指定 schema 的範本路徑

#### 情境：範本 JSON 輸出
- **當** 使用者執行 `openspec templates --json`
- **則** 系統輸出將工件 ID 映射到範本路徑的 JSON

#### 情境：範本解析來源
- **當** 顯示範本路徑時
- **則** 系統說明該範本是使用者覆寫或封裝包內建

### 需求：建立新變更指令
系統必須建立新變更目錄並進行驗證。

#### 情境：建立有效變更
- **當** 使用者執行 `openspec new change add-feature`
- **則** 系統建立目錄 `openspec/changes/add-feature/`

#### 情境：無效變更名稱
- **當** 使用者執行 `openspec new change "Add Feature"`（無效名稱）
- **則** 系統顯示驗證錯誤並提供指引

#### 情境：重複變更名稱
- **當** 使用者執行 `openspec new change existing-change`（該變更已存在）
- **則** 系統顯示錯誤，指出該變更已存在

#### 情境：建立並附帶描述
- **當** 使用者執行 `openspec new change add-feature --description "Add new feature"`
- **則** 系統建立變更目錄並在 README.md 中加入描述

### 需求：Schema 選擇
系統必須支援工件流程指令的自定義 schema 選擇。

#### 情境：預設 schema
- **當** 使用者執行未帶 `--schema` 之流程指令
- **則** 系統使用「spec-driven」schema

#### 情境：自定義 schema
- **當** 使用者執行 `openspec status --change <id> --schema tdd`
- **則** 系統使用指定 schema 產生工件圖

#### 情境：未知 schema
- **當** 使用者指定未知的 schema
- **則** 系統顯示錯誤並列出可用 schema

### 需求：輸出格式化
系統必須提供一致的輸出格式。

#### 情境：彩色輸出
- **當** 終端支援色彩
- **則** 狀態指示使用顏色：綠（完成）、黃（準備好）、紅（阻擋）

#### 情境：無彩色輸出
- **當** 使用 `--no-color` 旗標或設定 NO_COLOR 環境變數
- **則** 輸出僅使用純文字指示器，不帶 ANSI 色碼

#### 情境：進度指示
- **當** 載入變更狀態需要時間
- **則** 系統顯示載入旋轉器（spinner）

### 需求：實驗性隔離
系統必須獨立實作工件流程指令，以方便移除。

#### 情境：單一文件實作
- **當** 實作工件流程功能
- **則** 所有指令集中於 `src/commands/artifact-workflow.ts`

#### 情境：說明文本標注
- **當** 使用者對任一工件流程指令輸入 `--help`
- **則** 說明文本標明此指令為實驗性功能