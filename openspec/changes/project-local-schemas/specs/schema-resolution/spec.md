## 新增需求

### 需求：專案本地 schema 解決優先權

當有提供 `projectRoot` 時，系統 **必須** 以專案本地目錄 (`./openspec/schemas/<name>/`) 中的 schema 解決優先權最高。

#### 場景：專案本地 schema 優先於使用者覆寫
- **當** 名為 "my-workflow" 的 schema 存在於 `./openspec/schemas/my-workflow/schema.yaml`
- **且** 同名 schema 也存在於 `~/.local/share/openspec/schemas/my-workflow/schema.yaml`
- **且** 調用 `getSchemaDir("my-workflow", projectRoot)`
- **則** 系統 **必須** 回傳專案本地路徑

#### 場景：專案本地 schema 優先於套件內建
- **當** 名為 "spec-driven" 的 schema 存在於 `./openspec/schemas/spec-driven/schema.yaml`
- **且** "spec-driven" 為套件內建 schema
- **且** 調用 `getSchemaDir("spec-driven", projectRoot)`
- **則** 系統 **必須** 回傳專案本地路徑

#### 場景：找不到專案本地 schema 時退回用戶覆寫
- **當** 專案本地不存在名為 "my-workflow" 的 schema (`./openspec/schemas/my-workflow/`)
- **且** 使用者覆寫位置有名為 "my-workflow" 的 schema (`~/.local/share/openspec/schemas/my-workflow/schema.yaml`)
- **且** 調用 `getSchemaDir("my-workflow", projectRoot)`
- **則** 系統 **必須** 回傳使用者覆寫路徑

#### 場景：找不到專案本地及使用者 schema 時退回套件內建
- **當** 專案本地不存在名為 "spec-driven" 的 schema (`./openspec/schemas/spec-driven/`)
- **且** 使用者覆寫位置不存在該 schema (`~/.local/share/openspec/schemas/spec-driven/`)
- **且** "spec-driven" 是套件內建 schema
- **且** 調用 `getSchemaDir("spec-driven", projectRoot)`
- **則** 系統 **必須** 回傳套件內建路徑

#### 場景：未提供 projectRoot 時維持向後相容
- **當** 調用 `getSchemaDir("my-workflow")`，沒有帶入 `projectRoot`
- **則** 系統 **必須** 只有檢查使用者覆寫及套件內建位置
- **且** 系統 **不得** 檢查專案本地路徑

### 需求：取得專案 schemas 目錄輔助函式

系統 **必須** 提供 `getProjectSchemasDir(projectRoot)` 函式，用以回傳專案本地的 schemas 目錄路徑。

#### 場景：回傳正確路徑
- **當** 調用 `getProjectSchemasDir("/path/to/project")`
- **則** 系統 **必須** 回傳 `/path/to/project/openspec/schemas`

### 需求：列出 schemas 時包含專案本地

當傳入 `projectRoot` 時，系統 **必須** 在列出可用 schemas 時包含專案本地 schemas。

#### 場景：專案本地 schemas 出現在清單中
- **當** 名為 "team-flow" 的 schema 存在於 `./openspec/schemas/team-flow/schema.yaml`
- **且** 調用 `listSchemas(projectRoot)`
- **則** 回傳清單中 **必須** 包含 "team-flow"

#### 場景：專案本地 schema 會覆蓋同名使用者 schema
- **當** 名為 "custom" 的 schema 同時存在於專案本地及使用者覆寫位置
- **且** 調用 `listSchemas(projectRoot)`
- **則** 回傳清單中 "custom" **只能出現一次**

#### 場景：listSchemas 不帶 projectRoot 時向後相容
- **當** 調用 `listSchemas()`，沒帶入 `projectRoot`
- **則** 系統 **必須** 只包含使用者覆寫及套件內建 schemas

### 需求：schemas 資訊包含來源標示

系統 **必須** 在 `listSchemasWithInfo()` 結果中，對專案本地 schemas 加上 `source: 'project'` 標示。

#### 場景：專案本地 schema 顯示來源為 project
- **當** 名為 "team-flow" 的 schema 存在於 `./openspec/schemas/team-flow/schema.yaml`
- **且** 調用 `listSchemasWithInfo(projectRoot)`
- **則** "team-flow" 的 schema 資訊 **必須** 顯示 `source: 'project'`

#### 場景：使用者覆寫 schema 顯示來源為 user
- **當** 名為 "my-custom" 的 schema 僅存在於使用者覆寫位置 `~/.local/share/openspec/schemas/my-custom/`
- **且** 調用 `listSchemasWithInfo(projectRoot)`
- **則** "my-custom" 的 schema 資訊 **必須** 顯示 `source: 'user'`

#### 場景：套件內建 schema 顯示來源為 package
- **當** "spec-driven" 僅存在於套件內建
- **且** 調用 `listSchemasWithInfo(projectRoot)`
- **則** "spec-driven" 的 schema 資訊 **必須** 顯示 `source: 'package'`

### 需求：schemas 指令顯示來源

`openspec schemas` 指令 **必須** 顯示每個 schema 的來源。

#### 場景：輸出格式包含來源
- **當** 使用者執行 `openspec schemas`
- **則** 輸出內容 **必須** 顯示每個 schema 及其來源標籤（project、user 或 package）