# CLI 變更指令規範

## 新增需求

### 需求：互動式驗證選擇

當未提供變更名稱時，change validate 指令必須支援互動式選擇。

#### 情境：互動式變更驗證選擇

- **當** 執行 `openspec change validate` 且無參數時
- **則** 顯示可用變更的互動清單
- **同時** 允許使用者選擇欲驗證的變更
- **並且** 驗證所選擇的變更

#### 情境：非互動式回退保持現有行為

- **假設** stdin 非 TTY、或提供 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec change validate` 且無變更名稱時
- **則** 不進行互動提示
- **並且** 印出現有的提示訊息，包含可用變更 ID
- **同時** 設定 `process.exitCode = 1`