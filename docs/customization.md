# 自訂化

OpenSpec 提供三個層級的自訂化：

| 層級 | 功能說明 | 適合對象 |
|-------|--------------|----------|
| **專案設定** | 設定預設值、注入上下文/規則 | 大多數團隊 |
| **自訂 Schema** | 定義您自己的工作流程產物 | 有獨特流程的團隊 |
| **全域覆寫** | 在所有專案中共享 schema | 進階使用者 |

---

## 專案設定

`openspec/config.yaml` 是最簡單的方式讓您的團隊客製化 OpenSpec。它可以讓您：

- **設定預設 schema** - 免去每次指令都帶 `--schema`
- **注入專案上下文** - AI 了解您的技術棧、慣例等
- **為每個產物增加規則** - 特定產物的客製化規則

### 快速設定

```bash
openspec init
```

它會帶您互動式建立設定檔。或您也可以手動建立：

```yaml
# openspec/config.yaml
schema: spec-driven

context: |
  技術棧：TypeScript、React、Node.js、PostgreSQL
  API 風格：RESTful，文件在 docs/api.md
  測試：Jest + React Testing Library
  我們重視所有公開 API 的向下相容性

rules:
  proposal:
    - 包含回滾計畫
    - 指出受影響團隊
  specs:
    - 使用 Given/When/Then 格式
    - 參考現有範例，避免自行發明新模式
```

### 運作原理

**預設 schema：**

```bash
# 沒有設定檔
openspec new change my-feature --schema spec-driven

# 有設定檔 - schema 自動帶入
openspec new change my-feature
```

**上下文與規則注入：**

當產生任何產物時，上下文與規則會被注入 AI 提示中：

```xml
<context>
技術棧：TypeScript、React、Node.js、PostgreSQL
...
</context>

<rules>
- 包含回滾計畫
- 指出受影響團隊
</rules>

<template>
[Schema 內建模板]
</template>
```

- **上下文** 會出現在所有產物中
- **規則** 僅出現於對應的產物中

### Schema 決策順序

OpenSpec 需要 schema 時，按以下順序尋找：

1. CLI 參數：`--schema <name>`
2. 變更元資料（變更資料夾中的 `.openspec.yaml`）
3. 專案設定檔（`openspec/config.yaml`）
4. 預設（`spec-driven`）

---

## 自訂 Schema

當專案設定不夠用時，可以建立您自己的完整自訂工作流程 schema。自訂 Schema 位於您專案的 `openspec/schemas/` 目錄，並與程式碼共同版本控管。

```text
your-project/
├── openspec/
│   ├── config.yaml        # 專案設定
│   ├── schemas/           # 自訂 schemas 放這裡
│   │   └── my-workflow/
│   │       ├── schema.yaml
│   │       └── templates/
│   └── changes/           # 您的變更
└── src/
```

### 分支 (fork) 內建 Schema

最快的自訂方式是分支內建 schema：

```bash
openspec schema fork spec-driven my-workflow
```

此指令會把整個 `spec-driven` schema 複製到 `openspec/schemas/my-workflow/`，您可以自由編輯。

**您將獲得：**

```text
openspec/schemas/my-workflow/
├── schema.yaml           # 工作流程定義
└── templates/
    ├── proposal.md       # 提案產物模板
    ├── spec.md           # 規格模板
    ├── design.md         # 設計模板
    └── tasks.md          # 任務模板
```

接著編輯 `schema.yaml` 改變工作流程，或修改模板改變 AI 生成內容。

### 從零開始建立 Schema

要建立全新工作流程：

```bash
# 互動式
openspec schema init research-first

# 非互動式
openspec schema init rapid \
  --description "快速迭代工作流程" \
  --artifacts "proposal,tasks" \
  --default
```

### Schema 結構

Schema 定義您的工作流程中產物及其相依關係：

```yaml
# openspec/schemas/my-workflow/schema.yaml
name: my-workflow
version: 1
description: 我們團隊的自訂工作流程

artifacts:
  - id: proposal
    generates: proposal.md
    description: 初始提案文件
    template: proposal.md
    instruction: |
      撰寫一份說明為何需要此變更的提案。
      著重問題本身，不討論解決方案。
    requires: []

  - id: design
    generates: design.md
    description: 技術設計
    template: design.md
    instruction: |
      撰寫設計文件，說明如何實作。
    requires:
      - proposal    # 必須先有提案才能建立設計

  - id: tasks
    generates: tasks.md
    description: 實作檢查清單
    template: tasks.md
    requires:
      - design

apply:
  requires: [tasks]
  tracks: tasks.md
```

**主要欄位：**

| 欄位 | 用途 |
|-------|---------|
| `id` | 唯一識別碼，用於命令與規則 |
| `generates` | 輸出檔案名稱（支援 glob，例如 `specs/**/*.md`） |
| `template` | `templates/` 目錄下的模板檔案 |
| `instruction` | AI 撰寫此產物的說明指令 |
| `requires` | 相依性 - 必須先有的產物 |

### 模板

模板是引導 AI 撰寫的 Markdown 檔案。建立產物時，模板會被注入 prompt。

```markdown
<!-- templates/proposal.md -->
## 為什麼

<!-- 解釋此變更的動機，解決什麼問題？ -->

## 變更內容

<!-- 描述會有哪些改動。具體說明新功能或修改之處。 -->

## 影響

<!-- 受影響的程式碼、API、依賴、系統 -->
```

模板可包含：
- AI 須填寫的章節標題
- 給 AI 的 HTML 註解指導
- 範例格式示意

### 驗證您的 Schema

使用前先驗證：

```bash
openspec schema validate my-workflow
```

這會檢查：
- `schema.yaml` 語法正確性
- 是否所有引用的模板存在
- 沒有循環相依
- 產物 ID 合法

### 使用您的自訂 Schema

建立後，透過以下方式使用：

```bash
# 指定執行時使用
openspec new change feature --schema my-workflow

# 或在 config.yaml 設為預設
schema: my-workflow
```

### 偵錯 Schema 決策

不確定到底用的是哪個 schema？查詢：

```bash
# 查看特定 schema 解析自哪裡
openspec schema which my-workflow

# 列出所有可用 schemas
openspec schema which --all
```

輸出會顯示 schema 來源，可能是您的專案、使用者目錄、或套件內：

```text
Schema: my-workflow
Source: project
Path: /path/to/project/openspec/schemas/my-workflow
```

---

> **注意：** OpenSpec 也支援使用者層級的 schema，位置在 `~/.local/share/openspec/schemas/`，可供多專案共享，但建議優先使用專案層級的 `openspec/schemas/` 以利版本控管。

---

## 範例

### 快速迭代工作流程

一個輕量快速迭代的工作流程範例：

```yaml
# openspec/schemas/rapid/schema.yaml
name: rapid
version: 1
description: 以最低負擔快速迭代

artifacts:
  - id: proposal
    generates: proposal.md
    description: 簡易提案
    template: proposal.md
    instruction: |
      撰寫簡短的變更提案。
      著重「什麼」與「為何」，跳過詳細規格。
    requires: []

  - id: tasks
    generates: tasks.md
    description: 實作檢查清單
    template: tasks.md
    requires: [proposal]

apply:
  requires: [tasks]
  tracks: tasks.md
```

### 新增審查產物

分支預設 schema 加入審查步驟：

```bash
openspec schema fork spec-driven with-review
```

然後編輯 `schema.yaml` 新增：

```yaml
  - id: review
    generates: review.md
    description: 實作前審查清單
    template: review.md
    instruction: |
      根據設計文件建立審查清單。
      包含安全性、效能及測試重點。
    requires:
      - design

  - id: tasks
    # ... 原有 tasks 設定 ...
    requires:
      - specs
      - design
      - review    # tasks 現在也需審查完成
```

---

## 參考

- [CLI 參考：Schema 指令](cli.md#schema-commands) - 完整指令文件