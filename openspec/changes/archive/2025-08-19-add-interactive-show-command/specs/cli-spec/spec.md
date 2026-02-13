# CLI Spec Command Spec

## ADDED Requirements

### Requirement: Interactive spec show

The spec show command SHALL support interactive selection when no spec-id is provided.

#### Scenario: Interactive spec selection for show

- **WHEN** executing `openspec spec show` without arguments
- **THEN** display an interactive list of available specs
- **AND** allow the user to select a spec to show
- **AND** display the selected spec content
- **AND** maintain all existing show options (--json, --requirements, --no-scenarios, -r)

#### Scenario: Non-interactive fallback keeps current behavior

- **GIVEN** stdin is not a TTY or `--no-interactive` is provided or environment variable `OPEN_SPEC_INTERACTIVE=0`
- **WHEN** executing `openspec spec show` without a spec-id
- **THEN** do not prompt interactively
- **AND** print the existing error message for missing spec-id
- **AND** set non-zero exit code

# CLI 規格命令規格

## 新增需求

### 需求：互動式顯示規格

當未提供 spec-id 時，spec show 命令應支援互動式選擇。

#### 情境：顯示規格的互動式選擇

- **當** 執行 `openspec spec show` 且無參數時
- **則** 顯示可用規格的互動式清單
- **並且** 允許使用者選擇要顯示的規格
- **並且** 顯示所選規格內容
- **並且** 保持所有現有的顯示選項（--json、--requirements、--no-scenarios、-r）

#### 情境：非互動式回退保持現有行為

- **假設** stdin 不是 TTY 或提供了 `--no-interactive` 或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec spec show` 且未輸入 spec-id 時
- **則** 不進行互動式提示
- **並且** 輸出現有的缺少 spec-id 錯誤訊息
- **並且** 設定非零退出碼