## 新增需求

### 需求：Schema fork 複製現有 schema
CLI 應提供 `openspec schema fork <source> [name]` 指令，將現有的 schema 複製到專案的 `openspec/schemas/` 目錄下。

#### 場景：使用明確名稱 fork
- **當** 使用者執行 `openspec schema fork spec-driven my-custom`
- **則** 系統根據解析順序（專案 → 使用者 → 套件）尋找 `spec-driven` schema
- **並且** 複製所有檔案到 `openspec/schemas/my-custom/`
- **並且** 在 `schema.yaml` 中將 `name` 欄位更新為 `my-custom`
- **並且** 顯示成功訊息，包含來源與目標路徑

#### 場景：使用預設名稱 fork
- **當** 使用者執行 `openspec schema fork spec-driven` 未指定名稱
- **則** 系統複製至 `openspec/schemas/spec-driven-custom/`
- **並且** 在 `schema.yaml` 中將 `name` 欄位更新為 `spec-driven-custom`

#### 場景：找不到來源 schema
- **當** 使用者執行 `openspec schema fork nonexistent`
- **則** 系統顯示找不到該 schema 的錯誤訊息
- **並且** 列出可用的 schema 清單
- **並且** 以非零代碼結束程序

### 需求：Schema fork 防止誤覆蓋
CLI 應在目標 schema 已存在時，要求使用者確認或必須使用 `--force` 標誌。

#### 場景：目標存在且未加 force
- **當** 使用者執行 `openspec schema fork spec-driven my-custom` 且目標目錄 `openspec/schemas/my-custom/` 已存在
- **則** 系統顯示錯誤訊息，指出目標已存在
- **並且** 建議使用 `--force` 以覆蓋
- **並且** 以非零代碼結束程序

#### 場景：目標存在且使用 force 標誌
- **當** 使用者執行 `openspec schema fork spec-driven my-custom --force` 且目標存在
- **則** 系統刪除現有的目標目錄
- **並且** 複製來源 schema 至目標
- **並且** 顯示成功訊息

#### 場景：對覆蓋要求互動確認
- **當** 使用者在互動模式下執行 `openspec schema fork spec-driven my-custom` 且目標存在
- **則** 系統提示是否確認覆蓋
- **並且** 根據使用者回應決定是否繼續

### 需求：Schema fork 保留所有 schema 檔案
CLI 應複製整個 schema 目錄，包括模板、設定與其他附加檔案。

#### 場景：複製包含模板檔案
- **當** 使用者 fork 一個含有模板檔案（如 `proposal.md`, `design.md`）的 schema
- **則** 所有模板檔案皆被複製到目標目錄
- **並且** 模板內容不被修改

#### 場景：複製包含巢狀目錄
- **當** 使用者 fork 一個含巢狀目錄（如 `templates/specs/`）的 schema
- **則** 巢狀目錄結構被完整保留
- **並且** 所有巢狀檔案都被複製

### 需求：Schema fork 支援 JSON 格式輸出
CLI 應支援 `--json` 標誌以提供機器可讀的輸出。

#### 場景：成功時 JSON 輸出
- **當** 使用者執行 `openspec schema fork spec-driven my-custom --json`
- **則** 系統輸出 JSON 格式，包含 `forked: true`、`source`、`destination` 與 `sourcePath` 欄位

#### 場景：JSON 輸出包含來源位置
- **當** 使用者執行 `openspec schema fork spec-driven --json`
- **則** JSON 輸出包含 `sourceLocation` 欄位，顯示 "project"、"user" 或 "package"