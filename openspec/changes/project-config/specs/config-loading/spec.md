# 規格：配置載入

## 新增需求

### 需求：從 openspec/config.yaml 載入專案配置

系統應從專案根目錄相對路徑 `openspec/config.yaml` 讀取並解析專案配置檔案。

#### 情境：存在有效的配置文件
- **當** `openspec/config.yaml` 存在且含有有效的 YAML 內容
- **則** 系統解析該檔案並回傳 ProjectConfig 物件

#### 情境：配置文件不存在
- **當** `openspec/config.yaml` 不存在
- **則** 系統回傳 null 且不報錯

#### 情境：配置文件含有無效 YAML 語法
- **當** `openspec/config.yaml` 含有格式錯誤的 YAML
- **則** 系統記錄警告訊息並回傳 null

#### 情境：配置文件 YAML 有效但結構不符
- **當** `openspec/config.yaml` 含有有效 YAML 但未通過 Zod 結構驗證
- **則** 系統記錄含有驗證細節的警告訊息並回傳 null

### 需求：支援 .yml 副檔名別名

系統應支援同時接受 `.yaml` 與 `.yml` 副檔名的配置檔案。

#### 情境：配置文件使用 .yml 副檔名
- **當** `openspec/config.yml` 存在且 `openspec/config.yaml` 不存在
- **則** 系統從 `openspec/config.yml` 讀取

#### 情境：兩者檔案皆存在
- **當** `openspec/config.yaml` 與 `openspec/config.yml` 均存在
- **則** 系統優先使用 `openspec/config.yaml`

### 需求：採用逐欄位容錯解析

系統應獨立解析每個配置欄位，蒐集有效欄位並對無效欄位發出警告，不拒絕整份配置。

#### 情境：schema 欄位有效
- **當** 配置含有 `schema: "spec-driven"`
- **則** 將 schema 欄位包含於回傳配置中

#### 情境：schema 欄位缺失
- **當** 配置缺少 `schema` 欄位
- **則** 不會記錄警告（該欄位在解析層級為選用）

#### 情境：schema 欄位為空字串
- **當** 配置含有 `schema: ""`
- **則** 記錄警告且不將該欄位包含於回傳配置

#### 情境：schema 欄位為不正確型態
- **當** 配置含有 `schema: 123`（數字非字串）
- **則** 記錄警告且不將該欄位包含於回傳配置

#### 情境：context 欄位有效
- **當** 配置含有 `context: "Tech stack: TypeScript"`
- **則** 將 context 欄位包含於回傳配置中

#### 情境：context 欄位為不正確型態
- **當** 配置含有 `context: 123`（數字非字串）
- **則** 記錄警告且不將該欄位包含於回傳配置

#### 情境：rules 欄位結構有效
- **當** 配置含有 `rules: { proposal: ["Rule 1"], specs: ["Rule 2"] }`
- **則** 將 rules 欄位連同有效規則包含於回傳配置中

#### 情境：rules 欄位某 artifact 對應值為非陣列
- **當** 配置含有 `rules: { proposal: "not an array", specs: ["Valid"] }`
- **則** 對 proposal 記錄警告，但仍包含 specs 規則於回傳配置

#### 情境：rules 陣列包含非字串元素
- **當** 配置含有 `rules: { proposal: ["Valid rule", 123, ""] }`
- **則** 僅包含 "Valid rule"，針對無效元素記錄警告

#### 情境：有效與無效欄位混合
- **當** 配置含有效 schema、無效 context 型態、有效 rules
- **則** 回傳配置含 schema 與 rules，針對 context 記錄警告

### 需求：限制 context 欄位大小

系統應拒絕超過 50KB 的 context 欄位並記錄警告。

#### 情境：context 在大小限制內
- **當** 配置含 1KB 大小的 context
- **則** 將 context 包含於回傳配置

#### 情境：context 正好等於大小限制
- **當** 配置含正好 50KB 大小的 context
- **則** 將 context 包含於回傳配置

#### 情境：context 超過大小限制
- **當** 配置含 51KB 大小的 context
- **則** 系統記錄帶有大小與限制資訊的警告，且不包含 context 欄位於回傳配置

### 需求：將 artifact ID 驗證延後至指令載入時進行

系統在載入配置時，不對 rules 中的 artifact ID 進行驗證。驗證在指令載入並確認 schema 後進行。

#### 情境：載入含 rules 的配置
- **當** 配置含有 `rules: { unknownartifact: [...] }`
- **則** 配置載入成功且無驗證錯誤

#### 情境：指令載入時進行驗證
- **當** 載入任何 artifact 的指令時，且配置中 rules 含未知 artifact ID
- **則** 發出有關未知 artifact ID 的警告（詳見 rules 注入規格）

### 需求：優雅處理配置錯誤不中斷運作

系統在配置載入或解析失敗時，應繼續以預設值運行。

#### 情境：於指令執行時配置解析失敗
- **當** 配置檔案有語法錯誤且使用者執行 `openspec new change`
- **則** 指令以預設 schema "spec-driven" 執行

#### 情境：警告對使用者可見
- **當** 配置載入失敗
- **則** 系統於標準錯誤輸出警告訊息，並帶有失敗細節