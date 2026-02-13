## 新增需求

### 需求：變更 Metadata

系統應該透過 Zod schema 在 `.openspec.yaml` 檔案中儲存並驗證逐一變更的 metadata。

#### 情境：建立變更時建立 Metadata 檔案

- **當** 使用者執行 `openspec new change add-feature --schema tdd`
- **則** 系統會在該變更目錄中建立 `.openspec.yaml`
- **且** 該檔案包含 `schema: tdd` 與 `created: <YYYY-MM-DD>`

#### 情境：讀取時驗證 Metadata

- **當** 系統讀取 `.openspec.yaml`
- **且** `schema` 欄位參考了未知的 schema
- **則** 系統會顯示一個驗證錯誤，並列出可用的 schema

#### 情境：Metadata schema 驗證

- **當** `.openspec.yaml` 含有無效 YAML 或缺少必要欄位
- **則** 系統會顯示 Zod 驗證錯誤並包含錯誤細節

#### 情境：缺少 Metadata 檔案

- **當** 變更目錄中沒有 `.openspec.yaml` 檔案
- **則** 系統預設使用 `spec-driven` schema

## 修改需求

### 需求：新增變更指令

系統應該建立新的變更目錄並做驗證，並可選擇加入 schema metadata。

#### 情境：建立有效的變更

- **當** 使用者執行 `openspec new change add-feature`
- **則** 系統會建立 `openspec/changes/add-feature/` 目錄
- **且** 建立包含 `schema: spec-driven`（預設值）的 `.openspec.yaml` 檔案

#### 情境：建立含 schema 的變更

- **當** 使用者執行 `openspec new change add-feature --schema tdd`
- **則** 系統會建立 `openspec/changes/add-feature/` 目錄
- **且** 建立包含 `schema: tdd` 的 `.openspec.yaml` 檔案

#### 情境：建立時指定無效 schema

- **當** 使用者執行 `openspec new change add-feature --schema unknown`
- **則** 系統會顯示錯誤並列出可用的 schema
- **且** 不會建立變更目錄

#### 情境：建立時指定無效變更名稱

- **當** 使用者執行 `openspec new change "Add Feature"` (無效名稱)
- **則** 系統會顯示驗證錯誤並提供指導說明

#### 情境：建立重複的變更名稱

- **當** 使用者執行 `openspec new change existing-change` (已存在的變更)
- **則** 系統會顯示錯誤指出該變更已存在

#### 情境：建立時加入描述

- **當** 使用者執行 `openspec new change add-feature --description "Add new feature"`
- **則** 系統會在變更目錄中建立 README.md 並包含描述內容

### 需求：Schema 選擇

系統應支援工作流程指令的自訂 schema 選擇，並能從變更 metadata 自動偵測。

#### 情境：從 metadata 自動偵測 schema

- **當** 使用者執行 `openspec status --change <id>`，沒有帶 `--schema`
- **且** 該變更有 `.openspec.yaml` 且 `schema: tdd`
- **則** 系統會使用 `tdd` schema

#### 情境：明確指定 schema 覆蓋 Metadata

- **當** 使用者執行 `openspec status --change <id> --schema spec-driven`
- **且** 該變更有 `.openspec.yaml` 帶有 `schema: tdd`
- **則** 系統會使用明確指定的 `spec-driven` schema（優先使用 flag）

#### 情境：預設 schema 後備方案

- **當** 使用者執行工作流程指令沒有帶 `--schema`
- **且** 該變更無 `.openspec.yaml` 檔案
- **則** 系統會使用預設的 `spec-driven` schema

#### 情境：透過 flag 自訂 schema

- **當** 使用者執行 `openspec status --change <id> --schema tdd`
- **則** 系統會使用指定的 schema 來產生 artifact graph

#### 情境：未知 schema

- **當** 使用者指定了未知的 schema
- **則** 系統會顯示錯誤並列出可用的 schema