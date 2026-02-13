# 專案本地 Schema（Project-Local Schemas）

## 摘要

新增專案本地的 schema 解析路徑（`./openspec/schemas/`），並將其設為 schema 查找鏈中最高優先權。此功能使團隊能將自訂工作流程 schema 版本控管於同一 Git 儲存庫。

## 動機

現行 schema 解析為兩層：

1. 使用者覆寫：`~/.local/share/openspec/schemas/<name>/`
2. 套件內建：`<npm-package>/schemas/<name>/`

造成團隊使用上的摩擦：

- 自訂 schema 需每台機器透過 XDG 路徑設定
- 無法藉由版本控制分享 schema
- 團隊工作流程無單一真實來源（single source of truth）

## 設計決策

### 三層解析順序

```
1. ./openspec/schemas/<name>/                    # 專案本地 (新增)
2. ~/.local/share/openspec/schemas/<name>/       # 使用者全域 (XDG)
3. <npm-package>/schemas/<name>/                 # 套件內建
```

專案本地優先，具備以下優點：

- 版本控管自訂工作流程
- 透過 Git 自動共享團隊設定
- 無需每台機器單獨設定

### 採用分支（Fork）模型，不是繼承（Inheritance）

自訂 schema 是完整定義，非擴充，無 `extends` 關鍵字。

**原因說明：** 為簡化設計。繼承機制增加複雜度（衝突解決、部分覆寫、追蹤來源）。需要自訂工作流程的使用者可完整定義一份，這樣心智能清晰：

- 使用預設 → 調整配置路徑（見 project-config 變更）
- 需要不同結構 → 自行分支（fork）路徑（自行定義 schema）

### 目錄結構範例

```
openspec/
├── schemas/                      # 專案本地 schemas
│   └── my-workflow/
│       ├── schema.yaml           # 完整 schema 定義
│       └── templates/
│           ├── artifact1.md
│           ├── artifact2.md
│           └── ...
└── changes/
```

### Schema 命名方式

專案本地 schema 以目錄名稱作為識別：

- `openspec/schemas/my-workflow/` → 在 CLI 與設定中用 `my-workflow` 指代
- 適用於 `--schema my-workflow` 旗標
- 適用於 `schema: my-workflow` 設定欄位（見 project-config 變更）

## 範圍

### 受理範圍

- 新增解析器函式 `getProjectSchemasDir()`
- 修改 `getSchemaDir()` 先判斷專案本地路徑
- 修改 `listSchemas()` 包含專案 schemas
- 修改 `listSchemasWithInfo()` 加入 `source: 'project'`
- 修改 `schemasCommand` 輸出顯示專案 schema 來源

### 不在此次範圍

- Schema 管理 CLI（`openspec schema copy/which/diff/reset`）——未來擴充
- Schema 繼承/extends —— 明確不支援
- 模板層級覆寫（部分分支）——明確不支援

## 使用者體驗

### 建立自訂 Schema

```bash
# 建立 schema 目錄
mkdir -p openspec/schemas/my-workflow/templates

# 定義 schema
cat > openspec/schemas/my-workflow/schema.yaml << 'EOF'
name: my-workflow
version: 1
description: Our team's planning workflow

artifacts:
  - id: research
    generates: research.md
    template: research.md
    description: Background research
    requires: []

  - id: proposal
    generates: proposal.md
    template: proposal.md
    description: Change proposal
    requires: [research]

  - id: tasks
    generates: tasks.md
    template: tasks.md
    description: Implementation tasks
    requires: [proposal]
EOF

# 建立模板檔案
echo "# Research\n\n..." > openspec/schemas/my-workflow/templates/research.md
# … 依此類推
```

### 使用自訂 Schema

```bash
# 指令列旗標方式
openspec new change add-feature --schema my-workflow
openspec status --change add-feature --schema my-workflow

# 透過 config.yaml（需 project-config 配合修改）
# schema: my-workflow
```

### 團隊共享

```bash
# 提交至版本庫
git add openspec/schemas/
git commit -m "Add custom workflow schema"
git push

# 隊友自動更新
git pull
openspec status --change add-feature --schema my-workflow  # 無痛使用
```

## 實作細節

### 需修改檔案

| 檔案                             | 變更內容                          |
|---------------------------------|---------------------------------|
| `src/core/artifact-graph/resolver.ts` | 新增 `getProjectSchemasDir()`，更新解析優先序 |
| `src/commands/artifact-workflow.ts`   | 修改 `schemasCommand` 顯示來源資訊      |

### 專案根目錄偵測

採用既有 `findProjectRoot()` 模式或以當前工作目錄為基準。專案本地 schema 路徑固定為專案根目錄之下的 `./openspec/schemas/`。

### 來源標示

`listSchemasWithInfo()` 回傳新增 `source: 'project' | 'user' | 'package'` 屬性。需同時更新型別定義與實作。

## 測試考量

- 建立臨時專案及本地 schema，驗證解析優先權
- 測試本地 schema 能覆寫同名使用者層級 schema
- 驗證 `listSchemas()` 有包含專案 schema
- 驗證 `schemasCommand` 可正確顯示來源標籤

## 相關變更

- **project-config**：新增 `config.yaml` 的 `schema` 欄位，可參考專案本地 schema