# cli-validate 規範

## 目的
待補充 - 由封存 change improve-validate-error-messages 產生。封存後更新目的說明。

## 需求
### 需求：驗證應提供可行的修正建議
驗證輸出應包含修正每個錯誤的具體指引，包括預期結構、範例標題與建議的驗證指令。

#### 場景：變更中未找到任何 Delta
- **當** 驗證的變更沒有解析出任何 delta
- **則** 顯示錯誤「No deltas found」並提供以下指導：
  - 說明變更規格必須包含 `## ADDED Requirements`、`## MODIFIED Requirements`、`## REMOVED Requirements` 或 `## RENAMED Requirements`
  - 提醒作者檔案必須位於 `openspec/changes/{id}/specs/<capability>/spec.md` 路徑下
  - 明確註記：「規格 delta 檔案不可於操作標題前方開始使用標題」
  - 建議執行 `openspec change show {id} --json --deltas-only` 進行除錯

#### 場景：缺少必要章節
- **當** 缺少必要章節時
- **則** 附上預期標題名稱與最小範本：
  - 規格：`## Purpose`、`## Requirements`
  - 變更：`## Why`、`## What Changes`
  - 提供一段缺失章節的範例內容，且包含可複製的占位文字
  - 提及 `openspec/AGENTS.md` 中的快速參考章節為權威範本

#### 場景：缺少需求描述文字
- **當** 需求標題後，在場景標題之前沒有描述性文字
- **則** 發出錯誤說明 `### Requirement:` 行必須在任何 `#### Scenario:` 標題前有敘事性文字
  - 顯示符合規範的範例：「### Requirement: Foo」後接「The system SHALL ...」
  - 建議新增 1~2 句描述規範行為的文字，再列出場景
  - 引用 `openspec/AGENTS.md` 中的預檢查清單

### 需求：驗證器應偵測可能誤格式化的場景並警告，提供修正範例
驗證器應能識別疑似場景的有點行（例如以 WHEN/THEN/AND 開頭的行），並發出針對性警告，附上轉換為 `#### Scenario:` 格式的範例。

#### 場景：在 Requirement 項下出現有點式 WHEN/THEN
- **當** 在 Requirement 下發現以 WHEN/THEN/AND 開頭的有點列，且無任何 `#### Scenario:` 標題
- **則** 發出警告：「Scenarios must use '#### Scenario:' headers」，並示範轉換範本：
```
#### Scenario: Short name
- **WHEN** ...
- **THEN** ...
- **AND** ...
```

### 需求：所有問題訊息須包含檔案路徑及結構化位置
錯誤、警告及訊息必須包含：
- 原始檔案路徑（例如 `openspec/changes/{id}/proposal.md`、`.../specs/{cap}/spec.md`）
- 結構化路徑（例如 `deltas[0].requirements[0].scenarios`）

#### 場景：Zod 驗證錯誤
- **當** 檢核架構失敗時
- **則** 訊息必須包含 `file`、`path` 與可行的修正建議

### 需求：無效結果的人類可讀輸出須附「下一步」區塊
CLI 在項目驗證不通過且未使用 `--json` 時，應附加下一步操作區塊，包含：
- 統計摘要行
- 3 條主要指導重點（針對最多或阻斷錯誤）
- 建議用 `--json` 重新執行與/或除錯指令

#### 場景：變更驗證失敗摘要
- **當** 變更驗證失敗時
- **則** 印出「Next steps」並附 2~3 條具體建議，並建議執行 `openspec change show <id> --json --deltas-only`

### 需求：頂層 validate 指令

CLI 必須提供一個頂層的 `validate` 指令，用於靈活選擇驗證變更與規格。

#### 場景：互動式驗證選擇

- **當** 執行 `openspec validate`（無參數）
- **則** 提示使用者選擇要驗證的內容（全部、變更、規格或特定項目）
- **並且** 根據選擇執行驗證
- **並且** 以適當格式呈現結果

#### 場景：非互動環境不提示

- **前提** stdin 非 TTY，或使用 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec validate`（無參數）
- **則** 不進行互動提示
- **並且** 列印可用指令/參數提示，並以代碼 1 結束

#### 場景：直接驗證項目

- **當** 執行 `openspec validate <item-name>`
- **則** 自動判斷項目為變更或規格
- **並且** 驗證指定項目
- **並且** 顯示驗證結果

### 需求：批次及篩選式驗證

validate 指令須支援批次驗證標誌（`--all`）及類型篩選（`--changes`、`--specs`）。

#### 場景：驗證全部

- **當** 執行 `openspec validate --all`
- **則** 驗證所有 `openspec/changes/`（不含 archive）下的變更
- **並且** 驗證所有 `openspec/specs/` 下之規格
- **並且** 顯示通過與失敗項目摘要
- **並且** 若有失敗則以代碼 1 結束

#### 場景：批次驗證範圍

- **當** 使用 `--all` 或 `--changes` 驗證
- **則** 包含 `openspec/changes/` 下所有變更提案
- **並且** 排除 `openspec/changes/archive/` 資料夾

- **當** 使用 `--specs` 驗證
- **則** 包含所有於 `openspec/specs/<id>/spec.md` 的規格

#### 場景：驗證所有變更

- **當** 執行 `openspec validate --changes`
- **則** 驗證 `openspec/changes/` 下所有變更（排除 archive）
- **並且** 顯示每個變更的驗證結果
- **並且** 顯示摘要統計

#### 場景：驗證所有規格

- **當** 執行 `openspec validate --specs`
- **則** 驗證 `openspec/specs/` 下所有規格
- **並且** 顯示每個規格的驗證結果
- **並且** 顯示摘要統計

### 需求：驗證選項與進度顯示

validate 指令須支援標準驗證選項（`--strict`、`--json`），並在批次操作中顯示進度。

#### 場景：嚴格模式驗證

- **當** 執行 `openspec validate --all --strict`
- **則** 對全部項目執行嚴格驗證
- **並且** 將警告視為錯誤
- **並且** 遇有警告或錯誤即判定失敗

#### 場景：JSON 輸出

- **當** 執行 `openspec validate --all --json`
- **則** 輸出 JSON 格式的驗證結果
- **並且** 包含每個項目的詳細問題清單
- **並且** 包含摘要統計

#### 場景：批次驗證 JSON 輸出結構

- **當** 執行 `openspec validate --all --json`（或 `--changes` / `--specs`）
- **則** 輸出 JSON 物件，格式如下：
  - `items`: 陣列，每個為物件，欄位包含 `{ id: string, type: "change"|"spec", valid: boolean, issues: Issue[], durationMs: number }`
  - `summary`: 物件 `{ totals: { items: number, passed: number, failed: number }, byType: { change?: { items: number, passed: number, failed: number }, spec?: { items: number, passed: number, failed: number } } }`
  - `version`: 字串，schema 版本標示（如 `"1.0"`）
- **並且** 若任一 `items[].valid === false`，以代碼 1 結束

其中 `Issue` 符合單一項目驗證報告格式 `{ level: "ERROR"|"WARNING"|"INFO", path: string, message: string }`。

#### 場景：顯示驗證進度

- **當** 驗證多項目（`--all`、`--changes`、`--specs`）
- **則** 顯示進度指示器或狀態更新
- **並且** 指示目前正在驗證的項目
- **並且** 顯示已通過／失敗的即時計數

#### 場景：並行限制以維持效能

- **當** 驗證多項目時
- **則** 以有限度的並行度（例如 4~8 個同時）執行驗證
- **並且** 保持進度指示靈敏回饋

### 需求：項目類型辨識與模糊處理

validate 指令應處理名稱模糊與明確型別覆寫，確保行為明確且可預期。

#### 場景：直接驗證項目自動偵測類型

- **當** 執行 `openspec validate <item-name>`
- **則** 若 `<item-name>` 唯一匹配變更或規格，即驗證該項目

#### 場景：變更與規格名稱模糊

- **前提** `<item-name>` 同時以變更與規格名存在
- **當** 執行 `openspec validate <item-name>`
- **則** 印出模糊錯誤，說明兩種匹配結果
- **並建議** 使用 `--type change` 或 `--type spec`，或改用 `openspec change validate` / `openspec spec validate`
- **並以** 代碼 1 離開且不執行驗證

#### 場景：未知項目名稱

- **當** `<item-name>` 既非變更亦非規格
- **則** 印出找不到項目錯誤
- **並且** 如有，提供最相近名稱建議
- **並以** 代碼 1 離開

#### 場景：明確指定類型覆寫

- **當** 執行 `openspec validate --type change <item>`
- **則** 將 `<item>` 視為變更 ID 並驗證（跳過自動偵測）

- **當** 執行 `openspec validate --type spec <item>`
- **則** 將 `<item>` 視為規格 ID 並驗證（跳過自動偵測）

### 需求：互動控制

- CLI 應尊重 `--no-interactive` 選項以禁止提示
- CLI 應尊重環境變數 `OPEN_SPEC_INTERACTIVE=0` 以全域禁止提示
- 互動式提示僅於 stdin 為 TTY 且未禁用互動時顯示

#### 場景：透過選項或環境禁用提示

- **當** 執行 `openspec validate` 且有 `--no-interactive` 選項或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **則** CLI 不顯示互動提示
- **並且** 輸出非互動式提示資訊或選擇的輸出結果

### 需求：解析器應支援跨平台行尾格式
Markdown 解析器須正確識別章節，無論檔案採用何種行尾格式（LF、CRLF、CR）。

#### 場景：使用 CRLF 行尾解析必要章節
- **前提** 變更提案 Markdown 使用 CRLF 行尾儲存
- **且** 文件包含 `## Why` 與 `## What Changes`
- **當** 執行 `openspec validate <change-id>`
- **則** 驗證過程能識別章節且不產生解析錯誤