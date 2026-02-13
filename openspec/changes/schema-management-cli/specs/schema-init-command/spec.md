## 新增需求

### 需求：Schema init 指令建立專案本地 schema
CLI 應提供 `openspec schema init <name>` 指令，在 `openspec/schemas/<name>/` 下建立新的 schema 目錄，並包含有效的 `schema.yaml` 檔案及預設範本檔案。

#### 情境：建立有效名稱的 schema
- **當** 使用者執行 `openspec schema init my-workflow`
- **則** 系統建立目錄 `openspec/schemas/my-workflow/`
- **並且** 建立包含 name、version、description 與 artifacts 陣列的 `schema.yaml`
- **並且** 建立 artifacts 所參考的範本檔案
- **並且** 顯示包含建立路徑的成功訊息

#### 情境：拒絕不合法的 schema 名稱
- **當** 使用者執行 `openspec schema init "My Workflow"`（名稱含空白）
- **則** 系統顯示關於不合法 schema 名稱的錯誤
- **並且** 建議使用 kebab-case 格式
- **並且** 以非零代碼結束執行

#### 情境：schema 名稱已存在
- **當** 使用者執行 `openspec schema init existing-schema` 且資料夾 `openspec/schemas/existing-schema/` 已存在
- **則** 系統顯示 schema 已存在的錯誤
- **並且** 建議使用 `--force` 來覆寫或使用 `schema fork` 來複製
- **並且** 以非零代碼結束執行

### 需求：Schema init 支援互動模式
CLI 若在互動式終端執行且未帶明確旗標，應提示輸入 schema 設定。

#### 情境：互動式提示輸入描述
- **當** 使用者在互動式終端執行 `openspec schema init my-workflow`
- **則** 系統提示輸入 schema 描述
- **並且** 於產生的 `schema.yaml` 內使用所提供的描述

#### 情境：互動式提示選擇 artifacts
- **當** 使用者在互動式終端執行 `openspec schema init my-workflow`
- **則** 系統顯示多選提示，內容包含常用 artifacts（proposal、specs、design、tasks）
- **並且** 每個選項附有簡短描述
- **並且** 於產生的 `schema.yaml` 內使用所選擇的 artifacts

#### 情境：非互動模式搭配旗標
- **當** 使用者執行 `openspec schema init my-workflow --description "My workflow" --artifacts proposal,tasks`
- **則** 系統於不提示互動的情況下建立 schema
- **並且** 使用旗標值進行設定

### 需求：Schema init 支援設定專案預設
CLI 應提供將新建 schema 設為專案預設的選項。

#### 情境：互動式設定為預設
- **當** 使用者在互動模式執行 `openspec schema init my-workflow`
- **且** 使用者確認設定為預設
- **則** 系統更新 `openspec/config.yaml`，將 `defaultSchema` 設為 `my-workflow`

#### 情境：以旗標設定為預設
- **當** 使用者執行 `openspec schema init my-workflow --default`
- **則** 系統建立 schema 並更新 `openspec/config.yaml`，將 `defaultSchema` 設為 `my-workflow`

#### 情境：跳過設定預設
- **當** 使用者執行 `openspec schema init my-workflow --no-default`
- **則** 系統建立 schema，且不修改 `openspec/config.yaml`

### 需求：Schema init 輸出 JSON 格式
CLI 應支援 `--json` 旗標以輸出機器可讀格式。

#### 情境：成功時的 JSON 輸出
- **當** 使用者執行 `openspec schema init my-workflow --json --description "Test" --artifacts proposal`
- **則** 系統輸出包含 `created: true`、`path` 與 `schema` 欄位的 JSON
- **並且** 不顯示互動提示或載入動畫

#### 情境：錯誤時的 JSON 輸出
- **當** 使用者執行 `openspec schema init "invalid name" --json`
- **則** 系統輸出包含 `error` 欄位描述問題的 JSON
- **並且** 以非零代碼結束執行