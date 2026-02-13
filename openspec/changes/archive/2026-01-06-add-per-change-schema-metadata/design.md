## 背景

實驗性 artifact workflow 支援多種 schema（`spec-driven`、`tdd`），但每次執行命令時都必須傳入 schema 選擇，造成 agent 與使用者操作上的摩擦。

我們需要一個輕量的 metadata 檔案來持久化每個 change 的 schema 選擇。

## 目標 / 非目標

**目標：**
- 在建立 change 時儲存 schema 選擇一次
- 在實驗性 workflow 命令中自動偵測 schema
- 保持向後相容性（無 metadata 則使用預設）
- 使用 Zod schema 驗證 metadata

**非目標：**
- 遷移既有 change（它們使用預設）
- 擴充至舊有命令
- 儲存除 schema 之外的額外 metadata（目前保持最簡）

## 決策

### 決策：Zod Schema 設計

metadata 檔案（`.openspec.yaml`）將使用以下 Zod schema 進行驗證：

```typescript
// src/core/artifact-graph/types.ts (或新檔案 metadata.ts)

import { z } from 'zod';
import { listSchemas } from './resolver.js';

/**
 * 用於儲存於 .openspec.yaml 的 per-change metadata schema
 */
export const ChangeMetadataSchema = z.object({
  // 必填：該 change 使用的 workflow schema
  schema: z.string().min(1, { message: 'schema is required' }).refine(
    (val) => listSchemas().includes(val),
    (val) => ({ message: `Unknown schema '${val}'. Available: ${listSchemas().join(', ')}` })
  ),

  // 選填：建立時間戳記（ISO 日期字串）
  created: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, {
    message: 'created must be YYYY-MM-DD format'
  }).optional(),
});

export type ChangeMetadata = z.infer<typeof ChangeMetadataSchema>;
```

**理由：**
- `schema` 必填且執行解析時會檢查是否包含於可用 schemas
- `created` 為選填欄位，使用 ISO 日期格式以保持一致性
- 欄位數量最少，未來可擴充而不破壞既有檔案
- 符合現有程式碼庫模式（參考 `ArtifactSchema`、`SchemaYamlSchema`）

### 決策：檔案位置與格式

**位置：** `openspec/changes/<name>/.openspec.yaml`

**格式：**
```yaml
schema: tdd
created: 2025-01-05
```

**考慮過的替代方案：**
- `change.yaml` - 較不隱藏，但會讓目錄變亂
- `proposal.md` 的 frontmatter - 依賴 proposal 是否存在
- `openspec.json` - YAML 與現有 schema 檔案格式一致

### 決策：讀寫函式

```typescript
// src/utils/change-metadata.ts

import * as fs from 'node:fs';
import * as path from 'node:path';
import * as yaml from 'yaml';
import { ChangeMetadataSchema, type ChangeMetadata } from '../core/artifact-graph/types.js';

const METADATA_FILENAME = '.openspec.yaml';

export function writeChangeMetadata(
  changeDir: string,
  metadata: ChangeMetadata
): void {
  // 寫入前先驗證
  const validated = ChangeMetadataSchema.parse(metadata);
  const content = yaml.stringify(validated);
  fs.writeFileSync(path.join(changeDir, METADATA_FILENAME), content);
}

export function readChangeMetadata(
  changeDir: string
): ChangeMetadata | null {
  const metaPath = path.join(changeDir, METADATA_FILENAME);

  if (!fs.existsSync(metaPath)) {
    return null;
  }

  const content = fs.readFileSync(metaPath, 'utf-8');
  const parsed = yaml.parse(content);

  // 驗證並回傳（驗證失敗會拋出 ZodError）
  return ChangeMetadataSchema.parse(parsed);
}
```

### 決策：Schema 解析優先順序

判斷使用哪個 schema 時：

1. **明確的 `--schema` 旗標**（最高優先 - 使用者覆蓋）
2. **`.openspec.yaml` metadata**（持久化設定）
3. **預設 `spec-driven`**（最後 fallback）

```typescript
function resolveSchemaForChange(
  changeDir: string,
  explicitSchema?: string
): string {
  if (explicitSchema) return explicitSchema;

  const metadata = readChangeMetadata(changeDir);
  if (metadata?.schema) return metadata.schema;

  return 'spec-driven';
}
```

## 風險 / 取捨

- **每個 change 新增一個檔案** → 開銷極小且為隱藏檔
- **依賴 YAML 解析套件** → 已經使用 `yaml` 套件於 schema 檔案
- **讀取時驗證 schema** → 資料異常時會清楚且即時錯誤

## 遷移計畫

無需遷移：
- 既有沒有 `.openspec.yaml` 的 change 仍正常運作（使用預設）
- 新建 change（`openspec new change --schema X`）會產生 metadata 檔案

## 未決問題

- `openspec new change` 未指定 schema 時，是否互動式提示用戶？（目前傾向不，直接使用預設）