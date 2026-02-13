# cli-show 規格說明

## 目的
待定 - 由封存變更 add-interactive-show-command 創建。封存後更新目的說明。

## 要求

### 要求：頂層 show 指令

CLI 必須提供頂層的 `show` 指令，用於智能選擇並顯示變更與規格。

#### 場景：互動式顯示選擇

- **當** 執行 `openspec show` 而未帶參數時
- **則** 提示使用者選擇類型（變更或規格）
- **並且** 顯示所選類型的可用項目列表
- **並** 顯示選取項目的內容

#### 場景：非互動環境不提示

- **假設** stdin 非 TTY 或提供了 `--no-interactive`，或環境變數設為 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec show` 且無參數
- **則** 不提示
- **並且** 印出有用的提示範例，如 `openspec show <item>` 或 `openspec change/spec show`
- **並且** 以退出碼 1 結束

#### 場景：直接顯示項目

- **當** 執行 `openspec show <item-name>`
- **則** 自動判斷該項為變更或規格
- **並** 顯示該項目的內容
- **並** 根據類型使用適當的格式

#### 場景：類型判斷與歧義處理

- **當** 執行 `openspec show <item-name>`
- **則** 若 `<item-name>` 唯一匹配變更或規格，則顯示該項目
- **並且** 若同時匹配變更與規格，則印出歧義錯誤，並建議使用 `--type change|spec` 或 `openspec change show` / `openspec spec show`
- **並且** 若不匹配任何項目，印出找不到項目，並提供最接近的匹配建議

#### 場景：明確類型覆蓋

- **當** 執行 `openspec show --type change <item>`
- **則** 將 `<item>` 視為變更 ID 並顯示（跳過自動判斷）

- **當** 執行 `openspec show --type spec <item>`
- **則** 將 `<item>` 視為規格 ID 並顯示（跳過自動判斷）

### 要求：輸出格式選項

show 指令必須支援多種輸出格式，與現有指令保持一致。

#### 場景：JSON 輸出

- **當** 執行 `openspec show <item> --json`
- **則** 輸出該項目的 JSON 格式
- **並且** 包含解析後的元資料與結構
- **並且** 與現有 change/spec show 指令格式一致

#### 場景：旗標範圍與委派

- **當** 透過頂層指令顯示變更或規格時
- **則** 接受通用旗標如 `--json`
- **並且** 將類型專屬旗標傳遞至相應實作
  - 僅限變更的旗標：`--deltas-only` （別名 `--requirements-only` 已棄用）
  - 僅限規格的旗標：`--requirements`、`--no-scenarios`、`-r/--requirement`
- **並且** 忽略對應類型不相關的旗標並發出警告

### 要求：互動控制

- CLI 必須尊重 `--no-interactive` 禁用提示。
- CLI 必須尊重環境變數 `OPEN_SPEC_INTERACTIVE=0` 全局禁用提示。
- 僅當 stdin 為 TTY 且未禁用交互式時，才顯示互動提示。

#### 場景：變更專用選項

- **當** 以 `openspec show <change-name> --deltas-only` 顯示變更時
- **則** 只顯示 JSON 格式的差異
- **並且** 保持與現有變更 show 選項相容

#### 場景：規格專用選項

- **當** 以 `openspec show <spec-id> --requirements` 顯示規格時
- **則** 只顯示 JSON 格式的需求
- **並且** 支援其他規格選項（`--no-scenarios`、`-r`）
- **並且** 保持與現有規格 show 選項相容