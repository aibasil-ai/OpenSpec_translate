# 規格：使用設定進行 Schema 解決

## 新增需求

### 需求：對於新建變更，預設使用設定中的 schema

系統應該在未明確指定 `--schema` 參數時，使用 `openspec/config.yaml` 裡的 schema 欄位作為新建變更的預設 schema。

#### 情境：未帶 --schema 參數且存在設定檔時，建立變更
- **當** 使用者執行 `openspec new change foo` 且設定檔中有 `schema: "tdd"`
- **則** 系統應建立 schema 為 "tdd" 的變更

#### 情境：未帶 --schema 參數且無設定檔時，建立變更
- **當** 使用者執行 `openspec new change foo` 且不存在設定檔
- **則** 系統應建立 schema 為預設 "spec-driven" 的變更

#### 情境：帶有明確 --schema 參數時，建立變更
- **當** 使用者執行 `openspec new change foo --schema custom` 且設定檔含有 `schema: "tdd"`
- **則** 系統應建立 schema 為 "custom" 的變更（命令列參數覆蓋設定）

### 需求：依更新的優先順序解析 schema

系統應該以以下優先順序來解析變更的 schema：命令列參數、變更元資料、專案設定、硬編碼預設值。

#### 情境：提供了命令列參數
- **當** 使用者執行命令時帶有 `--schema custom`
- **則** 系統應使用 "custom"，不論變更元資料或設定為何

#### 情境：變更元資料指定 schema
- **當** 變更包含 `.openspec.yaml` 且有 `schema: bound`，而設定檔有 `schema: tdd`
- **則** 系統應使用變更元資料中的 "bound"

#### 情境：僅專案設定指定 schema
- **當** 沒有命令列參數或變更元資料，但設定檔含 `schema: tdd`
- **則** 系統應使用專案設定中的 "tdd"

#### 情境：完全沒有指定 schema
- **當** 沒有命令列參數、變更元資料或專案設定
- **則** 系統應使用硬編碼預設 "spec-driven"

### 需求：在設定中支援專案本地 schema 名稱

系統應允許設定中的 schema 欄位引用定義於 `openspec/schemas/` 的專案本地 schema。

#### 情境：設定引用專案本地 schema
- **當** 設定檔中有 `schema: "my-workflow"` 且 `openspec/schemas/my-workflow/` 存在
- **則** 系統應解決為專案本地 schema

#### 情境：設定引用不存在的 schema
- **當** 設定檔中有 `schema: "nonexistent"`，且該 schema 不存在
- **則** 系統嘗試載入 schema 時應顯示錯誤，並提供模糊比對建議及所有有效 schema 清單

### 需求：提供有用的無效 schema 錯誤訊息

系統應顯示包含模糊比對建議、可用 schema 清單及修正指引的 schema 錯誤訊息。

#### 情境：帶有拼字錯誤的 schema 名稱（近似匹配）
- **當** 設定檔含有 `schema: "spce-driven"`（拼字錯誤）
- **則** 錯誤訊息應包含「您是否想：spec-driven（內建）」的建議

#### 情境：schema 名稱完全錯誤，無近似匹配
- **當** 設定檔含有 `schema: "completely-wrong"`
- **則** 錯誤訊息應列出所有可用的內建和專案本地 schema

#### 情境：錯誤訊息包含修正指示
- **當** 設定檔引用無效 schema 時
- **則** 錯誤訊息應包含「修正：編輯 openspec/config.yaml，將 'schema: X' 改為有效的 schema 名稱」

#### 情境：錯誤訊息區分內建與專案本地 schema
- **當** 錯誤訊息列出可用的 schema
- **則** 輸出應明確標示「內建」或「專案本地」

### 需求：維持對既有變更的相容性

系統應繼續支援沒有專案設定的既有變更。

#### 情境：沒有設定檔的既有變更
- **當** 變更為設定功能推出前建立且無設定檔存在
- **則** 系統應用既有邏輯解析 schema（變更元資料或硬編碼預設）

#### 情境：既有變更後續加入設定檔
- **當** 在已有變更的專案中增加了設定檔
- **則** 既有變更仍應持續使用 `.openspec.yaml` 綁定的 schema