## 背景

內建的 schema 目前是以 TypeScript 物件形式內嵌：

```typescript
// src/core/artifact-graph/builtin-schemas.ts
export const SPEC_DRIVEN_SCHEMA: SchemaYaml = {
  name: 'spec-driven',
  version: 1,
  artifacts: [...]
};
```

這種方式無法支援與 schema 同處一處放置模板。指令載入器（Slice 3）需要模板，最乾淨的做法是使用自包含的 schema 目錄。

## 目標 / 非目標

**目標：**
- 將 schema 設為自包含的目錄（schema.yaml + templates/）
- 透過 XDG 資料目錄做使用者覆寫
- 簡單的兩層解析（使用者 → package 內建）
- 模板與 schema 共置

**非目標：**
- 共享模板後備（有意避免複雜度）
- 執行時 schema 編譯
- schema 繼承

## 決策

### 1. 目錄結構

每個 schema 為一個包含 `schema.yaml` 與 `templates/` 的目錄：

```
<package>/schemas/
├── spec-driven/
│   ├── schema.yaml
│   └── templates/
│       ├── proposal.md
│       ├── design.md
│       ├── spec.md
│       └── tasks.md
└── tdd/
    ├── schema.yaml
    └── templates/
        ├── spec.md
        ├── test.md
        ├── implementation.md
        └── docs.md
```

**原因：** 像 Helm charts 一樣自包含。無跨 schema 依賴。每個 schema 擁有自己的模板。

### 2. 解析順序（兩層）

```
1. ${XDG_DATA_HOME}/openspec/schemas/<name>/schema.yaml   # 使用者覆寫
2. <package>/schemas/<name>/schema.yaml                    # 內建
3. 未找到則錯誤
```

**原因：** 簡單直覺。使用者可覆寫整個 schema 目錄或其中部份。

### 3. schema.yaml 中的模板路徑

`template` 欄位相對於 schema 的 `templates/` 目錄：

```yaml
# schemas/spec-driven/schema.yaml
artifacts:
  - id: proposal
    template: "proposal.md"  # → schemas/spec-driven/templates/proposal.md
```

**原因：** 路徑相對 schema，不是全球通用模板目錄。

### 4. 透過 `import.meta.url` 解析 package 目錄

```typescript
function getPackageSchemasDir(): string {
  const currentFile = fileURLToPath(import.meta.url);
  // 從 src/core/artifact-graph/ 導回 package 根目錄
  return path.join(path.dirname(currentFile), '..', '..', '..', 'schemas');
}
```

**原因：** 適用於 ESM，無硬編碼路徑。

### 5. 保持 schema.yaml 格式不變

YAML 格式維持不變 — 只有儲存位置變更：

```yaml
name: spec-driven
version: 1
description: Specification-driven development
artifacts:
  - id: proposal
    generates: "proposal.md"
    template: "proposal.md"
    requires: []
```

**原因：** 不破壞既有 schema 格式。只從 TS 物件改為 YAML 檔。

## 遷移方案

1. 在 package 根目錄建立 `schemas/` 目錄
2. 將 `SPEC_DRIVEN_SCHEMA` 轉為 `schemas/spec-driven/schema.yaml`
3. 將 `TDD_SCHEMA` 轉為 `schemas/tdd/schema.yaml`
4. 更新 `resolveSchema()` 改從資料夾讀取
5. 移除 `builtin-schemas.ts`
6. 更新 `listSchemas()` 改為掃描資料夾

## 風險 / 權衡

**執行時讀取檔案：**
- 先前 schemas 為記憶體物件
- 現需讀取 YAML 檔
- 緩解：schemas 體積小，每次操作只讀取一次

**套件發佈：**
- 必須確保 `schemas/` 目錄包含在 npm 套件中
- 在 package.json 的 `files` 裡加入

## 尚未解決的問題

無。