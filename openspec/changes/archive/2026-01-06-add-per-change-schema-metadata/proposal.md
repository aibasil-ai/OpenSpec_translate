## 為什麼

目前，schema（工作流程類型）必須在每個 experimental workflow 命令中以 `--schema` 標誌傳遞。這樣做重複且易出錯。代理無法得知某個變更使用哪個 schema，因此他們預設為 `spec-driven`，而無法利用如 `tdd` 等替代工作流程。

## 變更內容

**範圍：僅限實驗性 artifact workflow** （`openspec new change`、`openspec status`、`openspec instructions`、`openspec templates`）

- 在使用 `openspec new change` 建立變更時，將 schema 選擇存入 `.openspec.yaml` 的元資料檔案中
- 在實驗性工作流程命令中自動從元資料偵測 schema
- 使 `--schema` 標誌變成可選（僅作為覆蓋，元資料優先）
- 為 `openspec new change` 命令新增 `--schema` 選項

**不受影響**：舊有命令（`openspec validate`、`openspec archive`、`openspec list`、`openspec show`）

## 功能

### 新功能
- `change-metadata`：讀寫每個變更的元資料檔案

### 修改的功能
- `cli-artifact-workflow`：指令會自動從變更元資料偵測 schema

## 影響

- **影響程式碼**：`src/utils/change-utils.ts`、`src/core/artifact-graph/instruction-loader.ts`、`src/commands/artifact-workflow.ts`
- **代理技能**：可簡化 — 不再需要明確傳遞 schema
- **向後相容**：無 `.openspec.yaml` 的變更將回退到預設的 `spec-driven`
- **隔離性**：所有變更均侷限於實驗性工作流程程式碼；舊有命令不受影響