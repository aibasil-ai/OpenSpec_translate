# 設計：專案設定

## 背景

OpenSpec 現行有固定的 Schema 解析優先順序：
1. CLI 參數 `--schema`
2. 變更目錄中的 `.openspec.yaml`
3. 預設硬編碼值 `"spec-driven"`

這迫使想要針對專案級別做輕量客製化的使用者必須 fork 整個 schema，即使只是簡單的額外注入技術棧上下文或為特定 artifact 增加規則也不得不如此。

提案導入 `openspec/config.yaml` 作為一層介於預設 schema 與完整 fork 之間的輕量客製化層級。此設定允許團隊：
- 設定預設的 schema
- 將專案上下文注入所有 artifact
- 新增針對單一 artifact 的規則

**限制：**
- 不可破壞現有無 config 方案的行為
- 必須保持「設定」(configure，本提案) 與「fork」(project-local-schemas) 清楚分離
- 設定只限專案級別（不支援全域或使用者級設定）

**主要利害關係者：**
- 需要輕量客製化但不想 fork schema 的 OpenSpec 使用者
- 透過設定檔共用作業流程慣例的團隊

## 目標／非目標

**目標：**
- 使用 Zod schema 解析並載入 `openspec/config.yaml`
- 將 config 的 `schema` 欄位作為 schema 解析的預設值
- 注入 `context` 到所有 artifact 指示中
- 只注入 `rules` 到相符的 artifact 指示中
- 優雅處理缺失或錯誤的設定（回退到預設值）

**非目標：**
- schema 的結構變動（`skip`、`add`、繼承），這些屬於 fork 路徑
- `context` 支援檔案參考（`context: ./file.md`），先從字串開始
- 使用者全域設定（XDG 資料夾等）
- 設定管理指令（`openspec config init`），目前人工建立即可
- 舊系統遷移（無舊設定可遷移）

## 決策

### 1. 設定檔格式：YAML vs JSON

**決策：** 採用 YAML 格式（副檔名 `.yaml`，支援 `.yml` 別名）

**理由：**
- YAML 自然支援多行字串（`context: |`）
- 內容需包含大量文件說明，YAML 易讀
- 與變更中的 `.openspec.yaml` 一致
- 可使用現有 `yaml` 函式庫輕鬆解析

**替代方案考慮：**
- JSON：語法嚴謹但多行字串不友善
- TOML：大部分使用者不熟悉

### 2. 設定檔位置：專案根目錄 vs openspec/ 目錄

**決策：** 使用 `./openspec/config.yaml`（放在 openspec 目錄內）

**理由：**
- 與 `openspec/schemas/`（專案本地 schema）同目錄，更易統一管理
- 保持專案根目錄整潔
- 自然符合 OpenSpec 設定的命名空間
- 類似其它工具結構（如 `.github/`）

**替代方案考慮：**
- `./openspec.config.yaml` 放根目錄：根目錄污染、歸屬不明
- XDG 全域設定資料夾：不在此範圍，尚未支援全域設定

### 3. 注入上下文：XML 標籤 vs Markdown 區段

**決策：** 使用 XML 標籤 `<context>` 與 `<rules>`

**理由：**
- 明確且不與 Markdown 語法衝突的區隔標記
- Agent 容易解析結構
- 與程式碼庫現有用於特殊區段的慣例一致

**範例：**
```xml
<context>
Tech stack: TypeScript, React
</context>

<rules>
- Include rollback plan
</rules>

<template>
## Summary
...
</template>
```

**替代方案考慮：**
- Markdown 標題：與 template 內容衝突
- 註解：Agent 不易識別

### 4. Schema 解析順序：插入位置

**決策：** 將 config 的 `schema` 欄位置於變更元資料與硬編碼預設中間

**新解析順序：**
1. CLI `--schema` 參數（明確覆蓋）
2. 變更目錄中的 `.openspec.yaml`（特定變更綁定）
3. **`openspec/config.yaml` 的 schema 欄位**（新增，專案預設）
4. 硬編碼預設 `"spec-driven"`

**理由：**
- 保留 CLI 與變更層級的最高優先順序（最具體者優先）
- 讓 config 成為「專案預設」
- 向下相容（無舊設定衝突）

### 5. 規則驗證：嚴格 vs 寬容

**決策：** 對未知 artifact ID 警告但不錯誤

**理由：**
- 預留未來 schema 新 artifact 擴充，不會讓舊設定中斷
- 開發者體驗：拼字錯誤會警告但不會阻斷流程
- 使用者可以漸進修正

**範例：**
```yaml
rules:
  proposal: [...]
  testplan: [...]  # Schema 無此 artifact，顯示 WARN 但不錯誤
```

### 6. 錯誤處理：設定解析失敗

**決策：** 記錄警告並使用預設，指令不中斷

**理由：**
- 配置文法錯誤不應影響整個 OpenSpec 運作
- 允許使用者漸進修正設定
- 指令在設定開發中仍可使用

**警告訊息範例：**
```
⚠️  Failed to parse openspec/config.yaml: [錯誤細節]
    Falling back to default schema (spec-driven)
```

## 實作計畫

### 階段 1：核心類型與讀取

**檔案：`src/core/project-config.ts`（新增）**

```typescript
import { z } from 'zod';
import { readFileSync, existsSync } from 'fs';
import path from 'path';
import { parse as parseYaml } from 'yaml';
import { findProjectRoot } from '../utils/path-utils';

/**
 * ProjectConfig 的 Zod schema
 * 
 * 目的：
 * 1. 文件說明 - 明確定義設定檔結構
 * 2. 型別安全 - TypeScript 從 schema 推斷型別
 * 3. 執行時驗證 - 使用 safeParse() 逐欄位驗證
 * 
 * 選用 Zod 而非手動驗證：
 * - 一目了然瞭解 OpenSpec 資料介面
 * - 單一邏輯維護型別與驗證
 * - 與其它 OpenSpec schema 保持一致風格
 */
export const ProjectConfigSchema = z.object({
  schema: z.string().min(1).describe('欲使用的工作流程 schema（如 "spec-driven", "tdd"）'),
  context: z.string().optional().describe('注入所有 artifact 指示的專案上下文'),
  rules: z.record(
    z.string(),
    z.array(z.string())
  ).optional().describe('以 artifact ID 為鍵的單一 artifact 規則'),
});

export type ProjectConfig = z.infer<typeof ProjectConfigSchema>;

const MAX_CONTEXT_SIZE = 50 * 1024; // 限制 50KB

/**
 * 從專案根目錄讀取並解析 openspec/config.yaml
 * 採用容錯解析 - 逐欄位用 Zod safeParse 验证
 * 無檔案時回傳 null
 * 欄位錯誤時僅警告並回傳部分設定
 */
export function readProjectConfig(): ProjectConfig | null {
  const projectRoot = findProjectRoot();
  if (!projectRoot) return null;

  // 嘗試 .yaml 與 .yml，優先 .yaml
  let configPath = path.join(projectRoot, 'openspec', 'config.yaml');
  if (!existsSync(configPath)) {
    configPath = path.join(projectRoot, 'openspec', 'config.yml');
    if (!existsSync(configPath)) {
      return null; // 無設定檔可接受
    }
  }

  try {
    const content = readFileSync(configPath, 'utf-8');
    const raw = parseYaml(content);

    if (!raw || typeof raw !== 'object') {
      console.warn(`⚠️  openspec/config.yaml 內容非有效 YAML 物件`);
      return null;
    }

    const config: Partial<ProjectConfig> = {};

    // 解析 schema 欄位
    const schemaField = z.string().min(1);
    const schemaResult = schemaField.safeParse((raw as any).schema);
    if (schemaResult.success) {
      config.schema = schemaResult.data;
    } else if ((raw as any).schema !== undefined) {
      console.warn(`⚠️  config 中 'schema' 欄位無效（必須為非空字串）`);
    }

    // 解析 context 欄位與大小限制
    if ((raw as any).context !== undefined) {
      const contextField = z.string();
      const contextResult = contextField.safeParse((raw as any).context);

      if (contextResult.success) {
        const contextSize = Buffer.byteLength(contextResult.data, 'utf-8');
        if (contextSize > MAX_CONTEXT_SIZE) {
          console.warn(
            `⚠️  context 過大 (${(contextSize / 1024).toFixed(1)}KB，限制: ${MAX_CONTEXT_SIZE / 1024}KB)`
          );
          console.warn(`   忽略 context 欄位`);
        } else {
          config.context = contextResult.data;
        }
      } else {
        console.warn(`⚠️  config 中 'context' 欄位無效（必須為字串）`);
      }
    }

    // 解析 rules 欄位
    if ((raw as any).rules !== undefined) {
      const rulesRaw = (raw as any).rules;
      const rulesField = z.record(z.string(), z.array(z.string()));

      if (typeof rulesRaw === 'object' && !Array.isArray(rulesRaw)) {
        const parsedRules: Record<string, string[]> = {};
        let hasValidRules = false;

        for (const [artifactId, rules] of Object.entries(rulesRaw)) {
          const rulesArrayResult = z.array(z.string()).safeParse(rules);

          if (rulesArrayResult.success) {
            const validRules = rulesArrayResult.data.filter(r => r.length > 0);
            if (validRules.length > 0) {
              parsedRules[artifactId] = validRules;
              hasValidRules = true;
            }
            if (validRules.length < rulesArrayResult.data.length) {
              console.warn(
                `⚠️  '${artifactId}' 的部分規則為空字串，已忽略`
              );
            }
          } else {
            console.warn(
              `⚠️  '${artifactId}' 的 rules 必須是字串陣列，該 artifact 規則被忽略`
            );
          }
        }

        if (hasValidRules) {
          config.rules = parsedRules;
        }
      } else {
        console.warn(`⚠️  config 中 'rules' 欄位無效（必須為物件）`);
      }
    }

    // 即使部份欄位失敗，仍回傳部分設定或 null
    return Object.keys(config).length > 0 ? (config as ProjectConfig) : null;

  } catch (error) {
    console.warn(`⚠️  解析 openspec/config.yaml 失敗:`, error);
    return null;
  }
}

/**
 * 驗證 rules 中 artifact IDs 是否在 schema artifact 集合中
 * 載入指令時呼叫（schema 已知時）
 * 回傳未知 artifact ID 的警告訊息陣列
 */
export function validateConfigRules(
  rules: Record<string, string[]>,
  validArtifactIds: Set<string>,
  schemaName: string
): string[] {
  const warnings: string[] = [];

  for (const artifactId of Object.keys(rules)) {
    if (!validArtifactIds.has(artifactId)) {
      const validIds = Array.from(validArtifactIds).sort().join(', ');
      warnings.push(
        `規則包含未知 artifact ID: "${artifactId}"。` +
        ` schema "${schemaName}" 允許的 ID 有：${validIds}`
      );
    }
  }

  return warnings;
}

/**
 * 當使用者指定不存在的 schema 時，提示可用方案名
 * 使用簡易模糊比對（Levenshtein 距離）
 */
export function suggestSchemas(
  invalidSchemaName: string,
  availableSchemas: { name: string; isBuiltIn: boolean }[]
): string {
  function levenshtein(a: string, b: string): number {
    const matrix: number[][] = [];
    for (let i = 0; i <= b.length; i++) {
      matrix[i] = [i];
    }
    for (let j = 0; j <= a.length; j++) {
      matrix[0][j] = j;
    }
    for (let i = 1; i <= b.length; i++) {
      for (let j = 1; j <= a.length; j++) {
        if (b.charAt(i - 1) === a.charAt(j - 1)) {
          matrix[i][j] = matrix[i - 1][j - 1];
        } else {
          matrix[i][j] = Math.min(
            matrix[i - 1][j - 1] + 1,
            matrix[i][j - 1] + 1,
            matrix[i - 1][j] + 1
          );
        }
      }
    }
    return matrix[b.length][a.length];
  }

  const suggestions = availableSchemas
    .map(s => ({ ...s, distance: levenshtein(invalidSchemaName, s.name) }))
    .filter(s => s.distance <= 3)
    .sort((a, b) => a.distance - b.distance)
    .slice(0, 3);

  const builtIn = availableSchemas.filter(s => s.isBuiltIn).map(s => s.name);
  const projectLocal = availableSchemas.filter(s => !s.isBuiltIn).map(s => s.name);

  let message = `❌ openspec/config.yaml 中找不到 schema '${invalidSchemaName}'\n\n`;

  if (suggestions.length > 0) {
    message += `您是否要找下列其中一個？\n`;
    suggestions.forEach(s => {
      const type = s.isBuiltIn ? '內建' : '專案本地';
      message += `  - ${s.name} (${type})\n`;
    });
    message += '\n';
  }

  message += `可用 schema：\n`;
  if (builtIn.length > 0) {
    message += `  內建：${builtIn.join(', ')}\n`;
  }
  if (projectLocal.length > 0) {
    message += `  專案本地：${projectLocal.join(', ')}\n`;
  } else {
    message += `  專案本地：(未找到)\n`;
  }

  message += `\n修正方法：編輯 openspec/config.yaml，將 'schema: ${invalidSchemaName}' 改為有效的 schema 名稱`;

  return message;
}
```

### 階段 2：Schema 解析

**檔案：`src/utils/change-metadata.ts`**

更新 `resolveSchemaForChange()` 加入 config 檢查：

```typescript
export function resolveSchemaForChange(
  changeName: string,
  cliSchema?: string
): string {
  // 1. CLI 參數最高優先
  if (cliSchema) {
    return cliSchema;
  }

  // 2. 變更目錄的 .openspec.yaml
  const metadata = readChangeMetadata(changeName);
  if (metadata?.schema) {
    return metadata.schema;
  }

  // 3. 專案設定檔 openspec/config.yaml（新加入）
  const projectConfig = readProjectConfig();
  if (projectConfig?.schema) {
    return projectConfig.schema;
  }

  // 4. 預設硬編碼
  return 'spec-driven';
}
```

**檔案：`src/utils/change-utils.ts`**

更新 `createNewChange()` 使用 config 的 schema：

```typescript
export function createNewChange(
  changeName: string,
  schema?: string
): void {
  // 未指定 schema 則優先使用 config，再回退預設
  const resolvedSchema = schema ?? readProjectConfig()?.schema ?? 'spec-driven';

  // 之後的變更建立邏輯
  ...
}
```

### 階段 3：指示注入與驗證

**檔案：`src/core/artifact-graph/instruction-loader.ts`**

更新 `loadInstructions()`，注入 context、rules 並檢查 artifact ID：

```typescript
// Session 緩存，用於避免重複警告
const shownWarnings = new Set<string>();

export function loadInstructions(
  changeName: string,
  artifactId: string
): InstructionOutput {
  const projectConfig = readProjectConfig();

  // 從 schema 載入基本指示
  const baseInstructions = loadSchemaInstructions(changeName, artifactId);
  const schema = getSchemaForChange(changeName); // 假設此函式可用取得 schema

  // 驗證 rules 中 artifact IDs（單次顯示警告）
  if (projectConfig?.rules) {
    const validArtifactIds = new Set(schema.artifacts.map(a => a.id));
    const warnings = validateConfigRules(
      projectConfig.rules,
      validArtifactIds,
      schema.name
    );

    for (const warning of warnings) {
      if (!shownWarnings.has(warning)) {
        console.warn(`⚠️  ${warning}`);
        shownWarnings.add(warning);
      }
    }
  }

  // 建立加強指示（含 XML 區段）
  let enrichedInstruction = '';

  // 注入 context（適用全 artifact）
  if (projectConfig?.context) {
    enrichedInstruction += `<context>\n${projectConfig.context}\n</context>\n\n`;
  }

  // 注入 rules（限對應 artifact）
  const rulesForArtifact = projectConfig?.rules?.[artifactId];
  if (rulesForArtifact && rulesForArtifact.length > 0) {
    enrichedInstruction += `<rules>\n`;
    for (const rule of rulesForArtifact) {
      enrichedInstruction += `- ${rule}\n`;
    }
    enrichedInstruction += `</rules>\n\n`;
  }

  // 加入原始範本內容
  enrichedInstruction += `<template>\n${baseInstructions.template}\n</template>`;

  return {
    ...baseInstructions,
    instruction: enrichedInstruction,
  };
}
```

**關於驗證時機：**  
rules 驗證在指令載入時延後，原因為：
1. 載入 config 時不一定有 schema（循環依賴）
2. 使用時警告能提升使用者體驗
3. 每次會話緩存警告，避免訊息重複

### 階段 4：效能與快取

**為何會多次讀取 config：**

```typescript
// 範例：執行 `openspec instructions proposal --change my-feature`

// 1. 解析 schema（決定使用何 schema）
resolveSchemaForChange('my-feature')
  → readProjectConfig()  // 第一次讀取

// 2. 載入指令（注入 context/rules）
loadInstructions('my-feature', 'proposal')
  → readProjectConfig()  // 第二次讀取

// 產生結果：每條命令約兩次讀取
// 複雜命令時有 3~5 次讀取出現
```

**效能策略：**

首版策略：不做快取，每次用新鮮讀取  
- 實作簡單
- 無須考慮快取失效
- 若讀取速度夠快，問題不大

**效能目標：**
- 典型 config（1KB context，5 個 artifact 規則）：讀取 < 10ms，感受不到影響
- 最大 config（50KB context 上限）：讀取 < 50ms，偶爾讀取可接受

**若效能不足，考慮簡單快取實作：**

```typescript
import { statSync } from 'fs';

let cachedConfig: { mtime: number; config: ProjectConfig | null } | null = null;

export function readProjectConfig(): ProjectConfig | null {
  const projectRoot = findProjectRoot();
  if (!projectRoot) return null;

  const configPath = path.join(projectRoot, 'openspec', 'config.yaml');
  if (!existsSync(configPath)) {
    return null;
  }

  const stats = statSync(configPath);
  const mtime = stats.mtimeMs;

  if (cachedConfig && cachedConfig.mtime === mtime) {
    return cachedConfig.config;
  }

  const config = parseConfigFile(configPath); // 上方函式可抽出共用解析邏輯

  cachedConfig = { mtime, config };
  return config;
}
```

**效能測試任務：** 置於階段 6（測試）  
- 測量一般設定讀取時間（1KB context）
- 測量最大設定讀取時間（50KB context）
- 重複讀取同命令內時間
- 根據結果再決定是否加入快取

## 資料流程

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  使用者執行：openspec instructions proposal --change foo   │
│                                                              │
└────────────────────────────┬─────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────┐
│  resolveSchemaForChange("foo")                               │
│                                                              │
│  1. CLI 參數 無                                                │
│  2. .openspec.yaml 無                                         │
│  3. openspec/config.yaml 有 → 返回 "spec-driven"              │
│                                                              │
└────────────────────────────┬─────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────┐
│  loadInstructions("foo", "proposal")                         │
│                                                              │
│  1. 載入 spec-driven/artifacts/proposal.yaml                 │
│  2. 讀取 openspec/config.yaml                                │
│  3. 建立加強指示：                                          │
│     - <context>...</context>                                 │
│     - <rules>...</rules> (若有 rules.proposal)               │
│     - <template>...</template>                               │
│                                                              │
└────────────────────────────┬─────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────┐
│  回傳新增的 InstructionOutput                                │
│                                                              │
│  Agent 可見專案 context、規則與 schema 範本                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## 風險 / 取捨

**[風險]** 規則 typo 會被忽略（如錯誤的 artifact ID）  
→ **緩解措施：** 驗證並警告未知 artifact ID，不中斷流程，保留擴充性。

**[風險]** context 過大，污染所有 artifact 指示  
→ **緩解措施：** 文件說明建議大小（< 500 字），必要時未來可加 per-artifact context。

**[風險]** YAML 解析錯誤導致命令失敗  
→ **緩解措施：** 捕捉錯誤並警告，回退預設，保持命令可用。

**[風險]** 設定跨命令錯誤快取造成問題  
→ **緩解措施：** V1 不做快取，每次讀取保證最新且一致。

**[取捨]** context 注入所有 artifact  
→ **優點:** 保持跨流程一致的專案知識  
→ **代價:** 無法限定局部作用域（未來可考慮細分）  
→ **未來計畫:** 若有需要，新增類似 `context: { global: "...", proposal: "..." }` 的型式

**[取捨]** 規則以 artifact ID 指定（非人類可讀名稱）  
→ **優點:** 穩定且不易更改的標識符  
→ **代價:** 使用者需知 artifact ID  
→ **緩解措施:** 文件說明常用 artifact ID，並於 `openspec status` 顯示

## 遷移計畫

**不需遷移**－為新功能，無既存狀態。

**部署流程：**
1. 先行部署並可選擇 Feature Flag 方式開啟設定讀取（確保安全）
2. 內部專案測試（本 repo）
3. README 新增使用範例說明
4. 移除 Feature Flag（若有使用）

**回退策略：**
- 設定為附加功能，不影響現有變更
- 若有問題，可透過環境變數停用設定解析
- 使用者刪除設定檔恢復舊行為

## 未決問題

**問：是否支援 context 檔案參考（`context: ./CONTEXT.md`）？**  
**答（延期）：** 先以字串實作，若使用者有需求再擴充，保持 V1 簡潔。

**問：是否支援 `.yml` 副檔名？**  
**答：** 支援讀取 `.yml`，但文件以 `.yaml` 為主，兼容使用者習慣。

**問：若 config 的 schema 指向不存在的 schema，如何處理？**  
**答：** 後續載入 schema 時會失敗，顯示錯誤並提示可用 schema 名稱。

**問：是否要依解析出的 schema 驗證 rules 內的 artifact ID？**  
**答：** 是，作為警告顯示，但不阻止執行，以保未來向下相容。