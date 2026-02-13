## 背景

這是 artifact-graph POC 的 Slice 3。我們已有：
- `ArtifactGraph` 類別，含圖形操作（Slice 1）
- 基於檔案系統的狀態偵測 `detectCompleted()`（Slice 1）
- XDG schema 解決方案 `resolveSchema()`（Slice 1）
- 工具函式 `createChange()` 與 `validateChangeName()`（Slice 2）

在 `restructure-schema-directories` 實作後，schemas 將會是自包含的目錄：
```
schemas/<name>/
├── schema.yaml
└── templates/
    └── *.md
```

本提案在此結構上新增模板載入及指令增豐功能。

## 目標 / 非目標

**目標：**
- 從 schema 目錄載入模板
- 根據 change 特定上下文（依賴狀態）增豐模板
- 格式化變更狀態供 CLI 輸出

**非目標：**
- 模板設計者 UI
- 動態模板編譯/執行
- 快取（保持無狀態性與其他部分一致）

## 決策

### 1. 純函式優於類別

遵循 `resolver.ts` 和 `state.ts` 的模式。使用簡單的 `ChangeContext` 介面搭配純函式：

```typescript
interface ChangeContext {
  changeName: string;
  changeDir: string;
  schemaName: string;
  graph: ArtifactGraph;
  completed: CompletedSet;
}

function loadChangeContext(projectRoot: string, changeName: string, schemaName?: string): ChangeContext
function loadTemplate(schemaName: string, templatePath: string): string
function getInstructions(artifactId: string, context: ChangeContext): string
function formatStatus(context: ChangeContext): string
```

**原因：** 符合現有程式碼架構，易於測試，無隱藏狀態。

### 2. 從 schema 目錄解析模板

模板由 schema 目錄下的 `templates/` 子目錄載入：

```typescript
function loadTemplate(schemaName: string, templatePath: string): string {
  const schemaDir = getSchemaDir(schemaName);  // 取自 resolver.ts
  const fullPath = path.join(schemaDir, 'templates', templatePath);
  return fs.readFileSync(fullPath, 'utf-8');
}
```

解析透過 `getSchemaDir()` 處理，該函式會檢查使用者覆寫 → package 內建。

**原因：** 利用既有的 schema 解析機制，模板與 schema 共同存在。

### 3. 從 artifact 定義取得模板路徑

artifact 的 `template` 欄位是相對於 schema `templates/` 目錄的路徑：

```yaml
artifacts:
  - id: proposal
    template: "proposal.md"  # 對應 schemas/<schema>/templates/proposal.md
```

**原因：** 明確簡單，無神奇路徑。

### 4. 最小化上下文注入

模板是 markdown 格式。注入方式是在開頭加入帶上下文的標頭區段：

```markdown
---
change: add-auth
artifact: proposal
schema: spec-driven
output: openspec/changes/add-auth/proposal.md
---

## Dependencies
- [x] (none - this is a root artifact)

## Next Steps
After creating this artifact, you can work on: design, specs

---

[原始模板內容...]
```

**原因：** 簡單的字串串接，無模板引擎依賴，分離度清楚。

### 5. 狀態輸出格式

```markdown
## Change: add-auth (spec-driven)

| Artifact | Status | Output |
|----------|--------|--------|
| proposal | done | proposal.md |
| specs | ready | specs/*.md |
| design | blocked (needs: proposal) | design.md |
| tasks | blocked (needs: specs, design) | tasks.md |
```

**原因：** Markdown 表格在終端與文件中都易讀。符合 CLI 輸出風格。

## 檔案結構

```
src/core/artifact-graph/
├── index.ts              # 新增匯出
├── template.ts           # 新增：模板載入
├── context.ts            # 新增：ChangeContext 載入
└── instructions.ts       # 新增：豐富與格式化
```

## 風險 / 權衡

**依賴 restructure-schema-directories：**
- 本提案需先完成 schema 重構
- 緩解：明確紀錄依賴，按順序實作

**無模板引擎：**
- 優點：零依賴、簡潔程式碼
- 缺點：表達能力有限
- 緩解：現用例只需靜態模板與標頭注入

## 遷移計劃

無需遷移，新增功能。

## 未解決問題

無。