# CLI Validate 指令規範

## 新增需求

### 需求：頂層 validate 指令

CLI 必須提供頂層的 `validate` 指令，用於靈活選擇驗證更動及規範。

#### 情境：互動式驗證選擇

- **當** 執行 `openspec validate` 沒有參數時
- **則** 提示使用者選擇要驗證的內容（全部、更動、規範或特定項目）
- **並且** 根據所選執行驗證
- **並且** 以適當格式顯示結果

#### 情境：非互動環境不顯示提示

- **給定** stdin 非終端機（TTY），或傳入 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec validate` 沒有參數時
- **則** 不進行互動提示
- **並且** 輸出可用指令或旗標提示，然後以代碼 1 結束

#### 情境：直接驗證指定項目

- **當** 執行 `openspec validate <item-name>`
- **則** 自動判斷該項目是更動(change)或規範(spec)
- **並且** 驗證指定項目
- **並且** 顯示驗證結果

### 需求：批次與篩選驗證

validate 指令必須支援批次驗證旗標 (--all) 及依類型過濾驗證旗標 (--changes, --specs)。

#### 情境：驗證所有項目

- **當** 執行 `openspec validate --all`
- **則** 驗證 `openspec/changes/` 中的所有更動（不含 archive）
- **並且** 驗證 `openspec/specs/` 中的所有規範
- **並且** 顯示通過/失敗統計摘要
- **且** 若有任何驗證失敗，以代碼 1 結束

#### 情境：批次驗證範圍

- **當** 使用 `--all` 或 `--changes` 驗證時
- **則** 包含 `openspec/changes/` 下的所有更動提案
- **並且** 排除 `openspec/changes/archive/` 目錄

- **當** 使用 `--specs` 驗證時
- **則** 包含所有存在 `openspec/specs/<id>/spec.md` 的規範

#### 情境：驗證所有更動

- **當** 執行 `openspec validate --changes`
- **則** 驗證 `openspec/changes/` 下所有更動（不含 archive）
- **並且** 顯示每個更動的驗證結果
- **並且** 顯示統計摘要

#### 情境：驗證所有規範

- **當** 執行 `openspec validate --specs`
- **則** 驗證 `openspec/specs/` 下所有規範
- **並且** 顯示每個規範的驗證結果
- **並且** 顯示統計摘要

### 需求：驗證選項與進度指示

validate 指令必須支援標準驗證選項（--strict, --json），並於批次作業時顯示進度。

#### 情境：嚴格驗證

- **當** 執行 `openspec validate --all --strict`
- **則** 對所有項目套用嚴格驗證
- **並且** 警告視同錯誤
- **並且** 若任一項目有警告或錯誤即驗證失敗

#### 情境：JSON 輸出

- **當** 執行 `openspec validate --all --json`
- **則** 輸出驗證結果為 JSON 格式
- **並且** 包含每個項目的詳細問題
- **並且** 包含統計摘要

#### 情境：批次驗證 JSON 輸出格式

- **當** 執行 `openspec validate --all --json`（或 `--changes` / `--specs`）
- **則** 輸出 JSON 物件格式如下：
  - `items`：陣列，物件欄位 `{ id: string, type: "change"|"spec", valid: boolean, issues: Issue[], durationMs: number }`
  - `summary`：物件 `{ totals: { items: number, passed: number, failed: number }, byType: { change?: { items: number, passed: number, failed: number }, spec?: { items: number, passed: number, failed: number } } }`
  - `version`：字串，格式版本識別（例如 `"1.0"`）
- **並且** 若任一 `items[].valid === false`，以代碼 1 結束

其中 `Issue` 遵循既有每項驗證報告格式 `{ level: "ERROR"|"WARNING"|"INFO", path: string, message: string }`。

#### 情境：顯示驗證進度

- **當** 驗證多項目（如 --all, --changes, 或 --specs）
- **則** 顯示進度指示器或狀態更新
- **並且** 指示目前正在驗證的項目
- **並且** 顯示已通過及失敗項目累積數量

#### 情境：併發限制以提升效能

- **當** 驗證多項目時
- **則** 以有限併發數（例如 4 到 8 個平行驗證）執行
- **並且** 確保進度指示器保持即時反應

### 需求：項目類型偵測與模糊名稱處理

validate 指令必須處理名稱模糊及明確類型覆蓋，以確保行為清晰且可預測。

#### 情境：直接驗證項目自動類型偵測

- **當** 執行 `openspec validate <item-name>`
- **則** 若 `<item-name>` 唯一對應到更動或規範，則驗證該項目

#### 情境：更動與規範名稱模糊

- **給定** `<item-name>` 同時存在於更動與規範中
- **當** 執行 `openspec validate <item-name>`
- **則** 顯示名稱模糊錯誤，說明兩種對應結果
- **並且** 建議使用 `--type change` 或 `--type spec` 指定，或使用 `openspec change validate` / `openspec spec validate`
- **並且** 以代碼 1 結束且不執行驗證

#### 情境：未知項目名稱

- **當** `<item-name>` 不符任何更動或規範
- **則** 顯示找不到項目錯誤
- **並且** 若有相近匹配，顯示建議名稱
- **並且** 以代碼 1 結束

#### 情境：明確類型覆蓋

- **當** 執行 `openspec validate --type change <item>`
- **則** 將 `<item>` 視為更動 ID 驗證（跳過自動判斷）

- **當** 執行 `openspec validate --type spec <item>`
- **則** 將 `<item>` 視為規範 ID 驗證（跳過自動判斷）

### 需求：互動控制

- CLI 必須尊重 `--no-interactive` 選項以停用提示
- CLI 必須尊重環境變數 `OPEN_SPEC_INTERACTIVE=0` 以全域停用提示
- 僅當 stdin 為終端機且未禁用互動時，才顯示互動式提示

#### 情境：透過旗標或環境變數停用提示

- **當** 使用 `--no-interactive` 或設定環境變數 `OPEN_SPEC_INTERACTIVE=0` 執行 `openspec validate`
- **則** CLI 不顯示互動提示
- **並且** 輸出非互動模式下的提示或結果