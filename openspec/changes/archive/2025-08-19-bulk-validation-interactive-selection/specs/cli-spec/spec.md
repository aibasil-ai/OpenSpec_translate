# CLI Spec Command Spec

## ADDED Requirements

### Requirement: Interactive spec validation

The spec validate command SHALL support interactive selection when no spec-id is provided.

#### Scenario: Interactive spec selection for validation

- **WHEN** executing `openspec spec validate` without arguments
- **THEN** display an interactive list of available specs
- **AND** allow the user to select a spec to validate
- **AND** validate the selected spec
- **AND** maintain all existing validation options (--strict, --json)

#### Scenario: Non-interactive fallback keeps current behavior

- **GIVEN** stdin is not a TTY or `--no-interactive` is provided or environment variable `OPEN_SPEC_INTERACTIVE=0`
- **WHEN** executing `openspec spec validate` without a spec-id
- **THEN** do not prompt interactively
- **AND** print the existing error message for missing spec-id
- **AND** set non-zero exit code

---

# CLI 規格指令說明

## 新增需求

### 需求：互動式規格驗證

當未提供 spec-id 時，spec validate 指令 必須 支援互動式選擇。

#### 情境：互動式選擇規格進行驗證

- **當** 執行 `openspec spec validate` 且沒有參數
- **則** 顯示可用規格的互動式清單
- **並且** 允許使用者選擇要驗證的規格
- **並且** 驗證所選擇的規格
- **並且** 保留所有現有的驗證選項（--strict, --json）

#### 情境：非互動模式回退保留現有行為

- **已知** stdin 不是 TTY，或提供 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec spec validate` 且沒有指定 spec-id
- **則** 不進行互動提示
- **並且** 輸出缺少 spec-id 的既有錯誤訊息
- **並且** 設定非零退出代碼