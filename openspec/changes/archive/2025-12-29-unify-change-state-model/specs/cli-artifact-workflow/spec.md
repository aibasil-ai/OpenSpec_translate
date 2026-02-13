# cli-artifact-workflow 規範增量

## 修改後的需求

### 需求：狀態指令

系統必須顯示變更的成果物完成狀態，包括腳手架（空）變更。

> **修正錯誤**：先前透過 `getActiveChangeIds()` 要求必須存在 `proposal.md`。

#### 情境：顯示所有狀態的狀態

- **當** 使用者執行 `openspec status --change <id>`
- **則** 系統顯示每個成果物的狀態指標：
  - `[x]` 表示已完成的成果物
  - `[ ]` 表示已準備好的成果物
  - `[-]` 表示被阻擋的成果物（並列出缺少的依賴）

#### 情境：狀態顯示完成摘要

- **當** 使用者執行 `openspec status --change <id>`
- **則** 輸出包含完成百分比與計數（例如，「2/4 個成果物已完成」）

#### 情境：狀態 JSON 輸出

- **當** 使用者執行 `openspec status --change <id> --json`
- **則** 系統輸出 JSON，包括 changeName、schemaName、isComplete 與 artifacts 陣列

#### 情境：腳手架變更的狀態

- **當** 使用者執行 `openspec status --change <id>`，且該變更沒有任何成果物
- **則** 系統顯示所有成果物及其狀態
- **且** 根成果物（無依賴）顯示為準備好 `[ ]`
- **且** 有依賴的成果物顯示為被阻擋 `[-]`

#### 情境：缺少變更參數

- **當** 使用者執行 `openspec status` 未帶 `--change`
- **則** 系統顯示錯誤訊息，並列出可用的變更清單
- **且** 包含腳手架變更（沒有 `proposal.md` 的目錄）

#### 情境：未知變更

- **當** 使用者執行 `openspec status --change unknown-id`
- **且** 目錄 `openspec/changes/unknown-id/` 不存在
- **則** 系統顯示錯誤訊息，列出所有可用變更目錄清單

### 需求：下一步指令

系統必須顯示哪些成果物已準備建立，包括腳手架變更。

#### 情境：顯示準備好的成果物

- **當** 使用者執行 `openspec next --change <id>`
- **則** 系統列出所有依賴皆已滿足的成果物

#### 情境：沒有準備好的成果物

- **當** 所有成果物皆已完成或被阻擋
- **則** 系統提示沒有成果物準備好（並解釋原因）

#### 情境：所有成果物皆完成

- **當** 該變更中所有成果物皆已完成
- **則** 系統提示該變更已完成

#### 情境：下一步 JSON 輸出

- **當** 使用者執行 `openspec next --change <id> --json`
- **則** 系統輸出已準備成果物 ID 陣列的 JSON

#### 情境：腳手架變更的下一步

- **當** 使用者執行 `openspec next --change <id>`，且該變更沒有成果物
- **則** 系統顯示根成果物（例如 "proposal"）準備建立

### 需求：指示指令

系統必須輸出豐富化的建立成果物指示，包括腳手架變更。

#### 情境：顯示豐富化指示

- **當** 使用者執行 `openspec instructions <artifact> --change <id>`
- **則** 系統輸出：
  - 成果物元資料（ID、輸出路徑、描述）
  - 範本內容
  - 依賴狀態（已完成／缺少）
  - 可解鎖的成果物（完成後可用）

#### 情境：指示 JSON 輸出

- **當** 使用者執行 `openspec instructions <artifact> --change <id> --json`
- **則** 系統輸出符合 ArtifactInstructions 介面的 JSON

#### 情境：未知成果物

- **當** 使用者執行 `openspec instructions unknown-artifact --change <id>`
- **則** 系統顯示錯誤訊息，列出該 schema 中有效的成果物 ID

#### 情境：成果物存在未滿足的依賴

- **當** 使用者請求被阻擋成果物的指示
- **則** 系統顯示指示並警告缺少依賴項目

#### 情境：腳手架變更的指示

- **當** 使用者執行 `openspec instructions proposal --change <id>`，且為腳手架變更
- **則** 系統輸出提案的範本與元資料
- **且** 不要求任何成果物已存在