# 變更：採用動詞–名詞 CLI 結構（棄用名詞基礎指令）

## 為什麼

最廣泛使用的 CLI（如 git、docker、kubectl）通常以動詞（動作）開頭，後接名詞（對象）。這符合使用者思考：「對 Y 執行 X 動作」的邏輯。使用動詞作為頂層指令可提升清晰度、可發現性與擴充性。

## 變更內容

- 將頂層動詞指令提升為主要入口：`list`、`show`、`validate`、`diff`、`archive`。
- 棄用以名詞為頂層指令的模式：`openspec spec ...` 和 `openspec change ...`。
- 適用時以旗標進行名詞範圍限定（例如 `--changes`、`--specs`），並保持聰明的預設行為。
- 明確說明當 `show` 和 `validate` 指令的名稱衝突時的使用方法。

### 對應關係（從 → 到）

- **列出（List）**
  - 從：`openspec change list`
  - 到：`openspec list --changes`（為預設），或 `openspec list --specs`

- **顯示（Show）**
  - 從：`openspec spec show <spec-id>` / `openspec change show <change-id>`
  - 到：`openspec show <item-id>`（自動判別），模糊時可用 `--type spec|change`

- **驗證（Validate）**
  - 從：`openspec spec validate <spec-id>` / `openspec change validate <change-id>`
  - 到：`openspec validate <item-id> --type spec|change`，批次驗證則使用 `openspec validate --specs` / `--changes` / `--all`

### 向後相容

- `openspec spec` 和 `openspec change` 指令將保留並顯示棄用警告，維持一個版本週期。
- 協助文件及說明文字會更新，指引用戶使用動詞–名詞的新方案。

## 影響範圍

- **受影響規範文件**：
  - `cli-list`：新增 `--specs` 支援及明確 `--changes`（預設仍屬變更）
  - `openspec-conventions`：新增明確要求動詞–名詞的 CLI 設計及棄用指引
- **受影響程式碼**：
  - `src/cli/index.ts`：撤銷頂層 `list` 的棄用狀態；標記 `change list` 為棄用；確保說明文字與警告一致
  - `src/core/list.ts`：支援透過 `--specs` 列出規範，預設列出變更；輸出格式共用
  - 可選後續改進：強化 `show` / `validate` 指令說明及模糊判別處理

## 明確變更項目

**CLI 設計**

- 從：混用以名詞（`spec`、`change`）為頂層及部分動詞指令；`openspec list` 現為棄用
- 到：動詞指令為主軸：`openspec list|show|validate|diff|archive`；名詞以旗標或項目 ID 指定；名詞指令棄用
- 理由：與主流程式 CLI 一致；提升使用體驗；簡化心智負擔
- 影響：非破壞性更新，棄用期內使用者可逐步切換

**列舉行為**

- 從：`openspec change list`（主要），`openspec list`（棄用）
- 到：`openspec list` 為主要指令，預設列出變更（`--changes`）；新增 `--specs` 參數列出規範
- 理由：統一動詞–名詞格式；提升可發現性
- 影響：新增選項，並保留既有行為

## 推行與棄用政策

- 名詞基礎指令顯示棄用警告，維持一個版本週期。
- 在 `openspec/README.md` 和 CLI 說明中記錄新用法。
- 一個版本後，視情況移除名詞指令，或保留作為無警告的別名。

## 未決議題

- `show` 指令是否也要支援無 ID 時用 `--changes` / `--specs` 以便探索？（此議題暫不處理；目前自動判別及 `--type` 保留）