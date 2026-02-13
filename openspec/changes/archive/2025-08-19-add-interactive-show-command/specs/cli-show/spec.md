# CLI 顯示命令規格

## 新增需求

### 需求：頂層顯示命令

CLI 必須提供一個頂層的 `show` 命令，用以智慧選擇並顯示變更 (change) 與規格 (spec)。

#### 情境：互動式顯示選擇

- **當** 執行 `openspec show` 且不帶參數時
- **則** 提示使用者選擇類型（change 或 spec）
- **並且** 顯示該類型可用項目清單
- **並且** 顯示所選項目的內容

#### 情境：非互動環境不提示

- **給定** stdin 非 TTY、或提供 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec show` 且不帶參數時
- **則** 不提示
- **並且** 印出有用提示範例，說明如何使用 `openspec show <item>` 或 `openspec change/spec show`
- **並且** 以代碼 1 結束

#### 情境：直接顯示項目

- **當** 執行 `openspec show <item-name>`
- **則** 自動判斷該項目屬於 change 還是 spec
- **並且** 顯示該項目內容
- **並且** 根據項目類型使用適當格式化

#### 情境：類型判斷與歧義處理

- **當** 執行 `openspec show <item-name>`
- **則** 若 `<item-name>` 唯一匹配 change 或 spec，顯示該項目
- **並且** 若同時匹配 change 與 spec，印出歧義錯誤，並建議使用 `--type change|spec` 或透過 `openspec change show` / `openspec spec show`
- **並且** 若皆不匹配，列出未找到並印出相似候補建議

#### 情境：明確類型覆寫

- **當** 執行 `openspec show --type change <item>`
- **則** 將 `<item>` 視為 change ID，直接顯示，跳過自動判斷

- **當** 執行 `openspec show --type spec <item>`
- **則** 將 `<item>` 視為 spec ID，直接顯示，跳過自動判斷

### 需求：輸出格式選項

show 命令必須支援與現有命令一致的多種輸出格式。

#### 情境：JSON 輸出

- **當** 執行 `openspec show <item> --json`
- **則** 以 JSON 格式輸出該項目
- **並且** 包含解析後的 metadata 與結構資料
- **並且** 維持與現有 change/spec 顯示命令格式一致性

#### 情境：參數作用域與轉發

- **當** 透過頂層命令顯示 change 或 spec 時
- **則** 接受共用旗標，如 `--json`
- **並且** 將類型專屬旗標轉發至對應功能實作
  - 僅限 change 的旗標：`--deltas-only`（別名 `--requirements-only`：棄用）
  - 僅限 spec 的旗標：`--requirements`、`--no-scenarios`、`-r/--requirement`
- **並且** 對偵測到類型不相關的旗標忽略並發出警告

### 需求：互動控制

- CLI 必須尊重 `--no-interactive` 用以停用提示
- CLI 必須尊重環境變數 `OPEN_SPEC_INTERACTIVE=0` 全面停用提示
- 互動提示只在 stdin 為 TTY 且未停用互動時顯示

#### 情境：change 專屬選項

- **當** 顯示 change 且執行 `openspec show <change-name> --deltas-only`
- **則** 僅以 JSON 显示 deltas
- **並且** 支持現有 change show 選項相容性

#### 情境：spec 專屬選項

- **當** 顯示 spec 且執行 `openspec show <spec-id> --requirements`
- **則** 僅以 JSON 顯示 requirements
- **並且** 支持其他 spec 選項（`--no-scenarios`, `-r`）
- **並且** 支持現有 spec show 選項相容性