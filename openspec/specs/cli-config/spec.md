# cli-config 規範

## 目的
提供使用者友善的 CLI 介面，以檢視及修改全域 OpenSpec 設定，無需手動編輯 JSON 檔案。

## 要求
### 要求：指令結構

config 指令必須提供所有設定操作的子指令。

#### 情境：可用的子指令

- **當** 使用者執行 `openspec config --help`
- **則** 顯示以下可用子指令：
  - `path` - 顯示設定檔位置
  - `list` - 顯示所有當前設定
  - `get <key>` - 取得特定值
  - `set <key> <value>` - 設定一個值
  - `unset <key>` - 移除一個 key（回復預設）
  - `reset` - 重置設定為預設值
  - `edit` - 在編輯器中開啟設定檔

### 要求：設定路徑

config 指令必須顯示設定檔位置。

#### 情境：顯示設定檔路徑

- **當** 使用者執行 `openspec config path`
- **則** 輸出設定檔的絕對路徑
- **且** 以狀態碼 0 結束

### 要求：列出設定

config 指令必須顯示所有當前設定值。

#### 情境：以易讀格式列出設定

- **當** 使用者執行 `openspec config list`
- **則** 以類 YAML 格式顯示所有設定
- **且** 對巢狀物件以縮排顯示

#### 情境：以 JSON 格式列出設定

- **當** 使用者執行 `openspec config list --json`
- **則** 輸出完整設定為有效的 JSON 格式
- **且** 僅輸出 JSON（不附加任何文字）

### 要求：取得設定值

config 指令必須取得特定設定值。

#### 情境：取得頂層 key

- **當** 使用者執行 `openspec config get <key>`（key 為有效的頂層 key）
- **則** 僅印出原始值（無標籤或格式）
- **且** 以狀態碼 0 結束

#### 情境：使用點號表示法取得巢狀 key

- **當** 使用者執行 `openspec config get featureFlags.someFlag`
- **則** 使用點號遍歷巢狀結構
- **且** 印出該路徑下的值

#### 情境：取得不存在的 key

- **當** 使用者執行 `openspec config get <key>`（key 不存在）
- **則** 不輸出內容（空輸出）
- **且** 以狀態碼 1 結束

#### 情境：取得物件值

- **當** 使用者執行 `openspec config get <key>`，該值為物件
- **則** 以 JSON 格式印出該物件

### 要求：設定值

config 指令必須設定值，並自動進行型別轉換。

#### 情境：設定字串值

- **當** 使用者執行 `openspec config set <key> <value>`
- **且** value 不符合布林或數值型態格式
- **則** 儲存為字串
- **且** 顯示確認訊息

#### 情境：設定布林值

- **當** 使用者執行 `openspec config set <key> true` 或 `openspec config set <key> false`
- **則** 儲存為布林型態（非字串）
- **且** 顯示確認訊息

#### 情境：設定數字值

- **當** 使用者執行 `openspec config set <key> <value>`
- **且** value 為有效的整數或浮點數
- **則** 儲存為數字型態（非字串）

#### 情境：使用 `--string` 標誌強制字串

- **當** 使用者執行 `openspec config set <key> <value> --string`
- **則** 不論內容為何，皆以字串形式儲存
- **且** 可將字面文字 "true" 或 "123" 儲存為字串

#### 情境：設定巢狀 key

- **當** 使用者執行 `openspec config set featureFlags.newFlag true`
- **則** 若中間物件不存在則建立之
- **且** 在該巢狀路徑設定值

### 要求：移除設定（Unset）

config 指令必須移除設定覆寫。

#### 情境：移除存在的 key

- **當** 使用者執行 `openspec config unset <key>`
- **且** 該 key 在設定中存在
- **則** 從設定檔移除該 key
- **且** 該值回復預設值
- **且** 顯示確認訊息

#### 情境：移除不存在的 key

- **當** 使用者執行 `openspec config unset <key>`
- **且** 該 key 不存在於設定中
- **則** 顯示訊息提示該 key 未設定
- **且** 以狀態碼 0 結束

### 要求：重置設定

config 指令必須將設定重置為預設值。

#### 情境：使用確認重置全部設定

- **當** 使用者執行 `openspec config reset --all`
- **則** 在繼續執行前提示確認
- **且** 若確認，刪除設定檔案或重置為預設值
- **且** 顯示確認訊息

#### 情境：使用 -y 標誌跳過確認

- **當** 使用者執行 `openspec config reset --all -y`
- **則** 直接重置不提示確認

#### 情境：未帶 --all 執行重置

- **當** 使用者執行 `openspec config reset`（未帶 `--all`）
- **則** 顯示錯誤訊息指明必須使用 `--all`
- **且** 以狀態碼 1 結束

### 要求：編輯設定

config 指令必須在使用者編輯器中開啟設定檔。

#### 情境：成功開啟編輯器

- **當** 使用者執行 `openspec config edit`
- **且** 環境變數 `$EDITOR` 或 `$VISUAL` 有設定
- **則** 使用該編輯器開啟設定檔
- **且** 若設定檔不存在，先建立並帶入預設值
- **且** 等待編輯器關閉後才返回

#### 情境：未設定編輯器

- **當** 使用者執行 `openspec config edit`
- **且** `$EDITOR` 和 `$VISUAL` 均未設定
- **則** 顯示錯誤訊息建議設定 `$EDITOR`
- **且** 以狀態碼 1 結束

### 要求：Key 命名慣例

config 指令必須使用與 JSON 結構相符的 camelCase key。

#### 情境：keys 與 JSON 結構一致

- **當** 從 CLI 訪問設定 key 時
- **則** 使用與 JSON 實際屬性名稱相符的 camelCase
- **且** 支援使用點號表示法存取巢狀屬性（例如： `featureFlags.someFlag`）

### 要求：Schema 驗證

config 指令必須使用 zod 依照設定 schema 驗證設定寫入，預設拒絕不明 key，除非明確覆寫。

#### 情境：預設拒絕未知 key

- **當** 使用者執行 `openspec config set someFutureKey 123`
- **則** 顯示描述性錯誤訊息指出該 key 無效
- **且** 不修改設定檔
- **且** 以狀態碼 1 結束

#### 情境：使用覆寫參數接受未知 key

- **當** 使用者執行 `openspec config set someFutureKey 123 --allow-unknown`
- **則** 成功儲存該值
- **且** 以狀態碼 0 結束

#### 情境：拒絕無效的 feature flag 值

- **當** 使用者執行 `openspec config set featureFlags.someFlag notABoolean`
- **則** 顯示描述性錯誤訊息
- **且** 不修改設定檔
- **且** 以狀態碼 1 結束

### 要求：保留 `--scope` 標誌

config 指令必須保留 `--scope` 標誌以供未來擴充。

#### 情境：scope 標誌預設為 global

- **當** 使用者執行任何 config 指令但未使用 `--scope`
- **則** 預設操作全域設定

#### 情境：project scope 尚未實作

- **當** 使用者執行 `openspec config --scope project <子指令>`
- **則** 顯示錯誤訊息："Project-local config is not yet implemented"
- **且** 以狀態碼 1 結束