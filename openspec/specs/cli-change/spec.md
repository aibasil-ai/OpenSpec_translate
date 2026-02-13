# cli-change 規格

## 目的
待補充 - 由歸檔變更 add-change-commands 建立。完成歸檔後更新目的說明。

## 需求
### 需求：變更指令

系統應提供 `change` 指令，包含顯示、列出和驗證變更提案的子指令。

#### 場景：以 JSON 顯示變更

- **當** 執行 `openspec change show update-error --json`
- **則** 解析 markdown 變更檔案
- **並且** 擷取變更結構與差異
- **並且** 將有效 JSON 輸出至標準輸出

#### 場景：列出所有變更

- **當** 執行 `openspec change list`
- **則** 掃描 openspec/changes 目錄
- **並且** 回傳所有待處理變更的清單
- **並且** 支援使用 `--json` 標誌輸出 JSON 格式

#### 場景：僅顯示需求變更

- **當** 執行 `openspec change show update-error --requirements-only`
- **則** 僅顯示需求變更（新增/修改/移除/重新命名）
- **並且** 排除「原因」與「變更內容」區段

#### 場景：驗證變更結構

- **當** 執行 `openspec change validate update-error`
- **則** 解析變更檔案
- **並且** 根據 Zod schema 驗證格式
- **並且** 確保差異格式正確

### 需求：相容舊版指令

系統應維持與現有 `list` 指令的向下相容性，並顯示棄用通知。

#### 場景：舊版 list 指令

- **當** 執行 `openspec list`
- **則** 顯示目前變更清單（現有行為）
- **並且** 顯示棄用通知：「注意：'openspec list' 已棄用，請改用 'openspec change list'。」

#### 場景：舊版 list 指令搭配 --all 標誌

- **當** 執行 `openspec list --all`
- **則** 顯示所有變更（現有行為）
- **並且** 顯示相同棄用通知

### 需求：互動式顯示選擇

變更顯示指令在未提供變更名稱時，應支援互動式選擇功能。

#### 場景：變更顯示互動式選擇

- **當** 執行 `openspec change show` 未附參數
- **則** 顯示可用變更的互動式清單
- **並且** 允許使用者選擇要顯示的變更
- **並且** 顯示選擇的變更內容
- **並且** 保留所有現有顯示選項（如 --json、--deltas-only）

#### 場景：非互動式回退保留現有行為

- **前提** stdin 非 TTY，或提供 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec change show` 未提供變更名稱
- **則** 不進行互動提示
- **並且** 印出現有提示及可用變更 ID 清單
- **並且** 設定 `process.exitCode = 1`

### 需求：互動式驗證選擇

變更驗證指令在未提供變更名稱時，應支援互動式選擇功能。

#### 場景：變更驗證互動式選擇

- **當** 執行 `openspec change validate` 未附參數
- **則** 顯示可用變更的互動式清單
- **並且** 允許使用者選擇要驗證的變更
- **並且** 驗證所選變更

#### 場景：非互動式回退保留現有行為

- **前提** stdin 非 TTY，或提供 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec change validate` 未提供變更名稱
- **則** 不進行互動提示
- **並且** 印出現有提示及可用變更 ID 清單
- **並且** 設定 `process.exitCode = 1`