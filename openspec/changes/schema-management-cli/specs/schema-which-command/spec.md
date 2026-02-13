## 新增需求

### 需求：顯示解析結果的 Schema
CLI 必須提供 `openspec schema which <name>` 指令，以顯示 schema 從何處解析。

#### 場景：Schema 從專案解析
- **條件** 使用者執行 `openspec schema which my-workflow`，且 schema 存在於 `openspec/schemas/my-workflow/`
- **結果** 系統顯示來源為「project」
- **且** 顯示 schema 目錄的完整路徑

#### 場景：Schema 從使用者資料目錄解析
- **條件** 使用者執行 `openspec schema which my-workflow`，且該 schema 僅存在於使用者資料目錄
- **結果** 系統顯示來源為「user」
- **且** 顯示包含 XDG 資料目錄的完整路徑

#### 場景：Schema 從套件解析
- **條件** 使用者執行 `openspec schema which spec-driven`，且無覆寫存在
- **結果** 系統顯示來源為「package」
- **且** 顯示套件中 schemas 目錄的完整路徑

#### 場景：找不到 Schema
- **條件** 使用者執行 `openspec schema which nonexistent`
- **結果** 系統顯示錯誤指出找不到該 schema
- **且** 列出可用的 schema 清單
- **且** 以非零代碼退出

### 需求：顯示 shadowing 資訊的 Schema
CLI 必須標示當某 schema 覆蓋（shadow）優先權較低層級的其他 schema。

#### 場景：專案 schema 覆蓋套件 schema
- **條件** 使用者執行 `openspec schema which spec-driven`，且專案與套件皆有 `spec-driven`
- **結果** 系統顯示專案 schema 為啟用版本
- **且** 標示其覆蓋了套件版本
- **且** 顯示被覆蓋的套件 schema 路徑

#### 場景：無覆蓋情況
- **條件** schema 僅存在於一處
- **結果** 系統不顯示任何覆蓋資訊

#### 場景：多重覆蓋
- **條件** 專案 schema 覆蓋了使用者與套件兩處 schema
- **結果** 系統依優先順序列出所有被覆蓋的位置

### 需求：JSON 格式輸出的 Schema
CLI 必須支援 `--json` 參數，輸出機器可讀格式。

#### 場景：基本 JSON 輸出
- **條件** 使用者執行 `openspec schema which spec-driven --json`
- **結果** 系統輸出含有 `name`、`source` 與 `path` 欄位的 JSON

#### 場景：含覆蓋資料的 JSON 輸出
- **條件** 使用者執行 `openspec schema which spec-driven --json`，該 schema 有覆蓋其他版本
- **結果** JSON 中納入含有覆蓋來源(`source`)與路徑(`path`)的 `shadows` 陣列

### 需求：支援列出模式的 Schema
CLI 必須支援列出所有 schema 及其解析來源。

#### 場景：列出所有 schema
- **條件** 使用者執行 `openspec schema which --all`
- **結果** 系統顯示所有可用 schema，依來源群組分類
- **且** 標示哪些 schema 覆蓋了其他 schema

#### 場景：以 JSON 格式列出
- **條件** 使用者執行 `openspec schema which --all --json`
- **結果** 系統輸出含有每個 schema 解析資訊的 JSON 陣列