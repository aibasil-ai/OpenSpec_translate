## 新增需求

### 需求：Schema 的 Apply 區塊

系統應該支援在 schema 定義中有一個 `apply` 區塊，用於控制何時以及如何開始實作。

#### 情境：帶有 apply 區塊的 schema

- **當** schema 定義有 `apply` 區塊時
- **那麼** 系統應使用 `apply.requires` 來判斷哪些 artifact 必須存在，才可開始 apply
- **且** 使用 `apply.tracks` 來識別用於進度追蹤的檔案（若無則為 null）
- **且** 使用 `apply.instruction` 作為給 agent 的指導說明

#### 情境：沒有 apply 區塊的 schema

- **當** schema 沒有 `apply` 區塊時
- **那麼** 系統會要求所有 artifacts 都必須存在，才可使用 apply
- **且** 使用預設指令：「所有 artifact 均完成。請繼續實作。」

### 需求：Apply 指令說明命令

系統應透過 `openspec instructions apply` 指令產生對 schema 有認知的 apply 指令說明。

#### 情境：產生 apply 指令說明

- **當** 使用者執行 `openspec instructions apply --change <id>`
- **且** schema 定義的 `apply.requires` 中所有需求 artifact 都存在
- **那麼** 系統輸出：
  - 所有現存 artifact 的上下文檔案
  - schema 特定的指令文字說明
  - 進度追蹤檔案路徑（若 `apply.tracks` 有定義）

#### 情境：因缺少 artifact 導致無法 apply

- **當** 使用者執行 `openspec instructions apply --change <id>`
- **且** 缺少必要的 artifacts
- **那麼** 系統會指出 apply 被阻擋
- **且** 列出必須先建立的 artifact 項目

#### 情境：apply 指令說明的 JSON 輸出

- **當** 使用者執行 `openspec instructions apply --change <id> --json`
- **那麼** 輸出 JSON 格式，內容包含：
  - `contextFiles`：現存 artifact 檔案路徑陣列
  - `instruction`：apply 指令說明文字
  - `tracks`：進度追蹤檔案路徑或 null
  - `applyRequires`：所需的 artifact ID 清單

## 修改需求

### 需求：Status 命令

系統應該顯示一個變更（change）中 artifact 的完成狀態，並包含 apply 是否準備就緒。

#### 情境：Status JSON 包含 apply 需求

- **當** 使用者執行 `openspec status --change <id> --json`
- **那麼** 系統輸出 JSON，內容包含：
  - `changeName`, `schemaName`, `isComplete`, `artifacts` 陣列
  - `applyRequires`：apply 階段所需的 artifact ID 清單