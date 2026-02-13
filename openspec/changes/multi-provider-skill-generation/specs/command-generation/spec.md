# command-generation 規範

## 目的

定義一個通用的指令產生系統，透過策略/介面轉接器模式支援多種 AI 工具，將指令內容與工具特定的格式分離。

## 新增需求

### 需求：CommandContent 介面

系統必須定義一個與工具無關的 `CommandContent` 介面，用於描述指令資料。

#### 情境：CommandContent 結構

- **當** 定義要產生的指令時
- **則** `CommandContent` 必須包含：
  - `id`：字串型識別碼（例如：`explore`、`apply`）
  - `name`：易讀的名稱（例如：`OpenSpec Explore`）
  - `description`：指令目的簡短說明
  - `category`：分類群組（例如：`OpenSpec`）
  - `tags`：字串陣列標籤
  - `body`：指令內容說明

### 需求：ToolCommandAdapter 介面

系統必須定義一個 `ToolCommandAdapter` 介面，用於每種工具的格式化。

#### 情境：Adapter 介面結構

- **當** 實作工具轉接器時
- **則** `ToolCommandAdapter` 必須有：
  - `toolId`：字串識別碼，對應 `AIToolOption.value`
  - `getFilePath(commandId: string)`：回傳指令檔案路徑（相對於專案根目錄，或如 Codex 等全域工具可為絕對路徑）
  - `formatFile(content: CommandContent)`：回傳包含 frontmatter 的完整檔案內容字串

#### 情境：Claude adapter 格式化

- **當** 格式化 Claude Code 指令時
- **則** adapter 必須輸出包含 `name`、`description`、`category`、`tags` 欄位的 YAML frontmatter
- **且** 檔案路徑須符合 `.claude/commands/opsx/<id>.md` 格式

#### 情境：Cursor adapter 格式化

- **當** 格式化 Cursor 指令時
- **則** adapter 必須輸出包含 `name`（格式為 `/opsx-<id>`）、`id`、`category`、`description` 欄位的 YAML frontmatter
- **且** 檔案路徑須符合 `.cursor/commands/opsx-<id>.md` 格式

#### 情境：Windsurf adapter 格式化

- **當** 格式化 Windsurf 指令時
- **則** adapter 必須輸出包含 `name`、`description`、`category`、`tags` 欄位的 YAML frontmatter
- **且** 檔案路徑須符合 `.windsurf/workflows/opsx-<id>.md` 格式

### 需求：指令產生函式

系統必須提供一個 `generateCommand` 函式，負責結合指令資料與轉接器輸出格式。

#### 情境：產生指令檔案

- **當** 呼叫 `generateCommand(content, adapter)` 時
- **則** 回傳物件須包含：
  - `path`：由 `adapter.getFilePath(content.id)` 取得的檔案路徑
  - `fileContent`：由 `adapter.formatFile(content)` 產生的完整檔案內容字串

#### 情境：產生多個指令

- **當** 為某種工具產生所有 opsx 指令時
- **則** 系統須遍歷所有指令內容，並使用該工具的 adapter 逐一產生檔案

### 需求：CommandAdapterRegistry

系統必須提供一個註冊表以查詢工具轉接器。

#### 情境：以 tool ID 取得 adapter

- **當** 呼叫 `CommandAdapterRegistry.get('cursor')`
- **則** 回傳 Cursor adapter 實例，若無註冊則回傳 undefined

#### 情境：取得所有 adapters

- **當** 呼叫 `CommandAdapterRegistry.getAll()`
- **則** 回傳所有已註冊轉接器的陣列

#### 情境：找不到 adapter

- **當** 查詢未註冊工具之 adapter
- **則** `CommandAdapterRegistry.get()` 回傳 undefined
- **且** 呼叫方須妥善處理未找到 adapter 的狀況

### 需求：共用指令內容

指令的 `body` 內容在各工具間必須共用。

#### 情境：各工具使用相同指令內容

- **當** 為 Claude 與 Cursor 產生 `explore` 指令時
- **則** 兩者均使用相同的 `body` 內容
- **且** 僅 frontmatter 與檔案路徑格式不同