# 專案設定

## 摘要

新增 `openspec/config.yaml` ，支援專案層級的設定。這讓團隊能在不必分支 schema 的狀況下，透過加入上下文與規則來調整 OpenSpec 行為，並注入到產物生成流程中。

## 動機

目前，要客製 OpenSpec 必須分支整個 schema：
- 即使只新增一條規則也必須複製所有檔案
- OpenSpec 升級時無法輕易同步更新
- 造成簡單定制時的高門檻

大多數使用者不需改變工作流程結構，他們需要的是：
- 提供專案上下文（技術棧、慣例、限制）
- 為特定產物加入規則（需求、格式偏好等）

## 設計決策

### 雙路徑模型

OpenSpec 的客製化分為兩條不同路徑：

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   設定（本次變更）              分支（project-local-schemas）      │
│   ─────────────────────         ────────────────────────────    │
│                                                                 │
│   使用預設 schema              從零建立專屬 schema              │
│   + 加入上下文                 + 全權控制                        │
│   + 加入規則                                                    │
│                                                                 │
│   openspec/config.yaml        openspec/schemas/my-flow/         │
│                                                                 │
│   ✓ 簡單                    ✓ 完全控制                          │
│   ✓ 可獲得更新              ✗ 需自行維護                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 設定 Schema

```yaml
# openspec/config.yaml

# 必填：使用哪個工作流程 schema
schema: spec-driven

# 選填：注入所有產物提示的專案上下文
context: |
  Tech stack: TypeScript, React, Node.js, PostgreSQL
  API style: RESTful, documented in docs/api-conventions.md
  Testing: Jest + React Testing Library
  We value backwards compatibility for all public APIs

# 選填：每個產物的附加規則
rules:
  proposal:
    - Include rollback plan
    - Identify affected teams and notify in #platform-changes
  specs:
    - Use Given/When/Then format
    - Reference existing patterns before inventing new ones
  tasks:
    - Each task should be completable in < 2 hours
    - Include acceptance criteria
```

### Config 中不包含的內容

為保持模型簡潔，以下項目刻意排除：

| 功能        | 決策              | 理由                                  |
|-------------|-------------------|-------------------------------------|
| `skip: [artifact]` | 不支援         | 結構性變更應在分支路徑處理            |
| `add: [{...}]`     | 不支援         | 結構性變更應在分支路徑處理            |
| `extends: base`    | 不支援         | 無繼承功能，分支即為完全複製           |
| `context: ./file.md` | 暫不支援      | 先用字串，必要時日後再擴充檔案參考     |

### 欄位定義

#### `schema`（必填）

指定使用的工作流程 schema，取值可為：
- 內建名稱：`spec-driven`、`tdd`
- 專案本地 schema 名稱：`my-workflow`（需要配合 project-local-schemas）

此為預設 schema，用於：
- 未指定 `--schema` 旗標的新變更
- 在無 `.openspec.yaml` 變更元資料的指令執行時

#### `context`（選填）

字串類型的專案上下文，會注入所有產物提示中。

常見用途：
- 技術棧說明
- 慣例與風格指南連結
- 團隊限制或偏好
- 域特定領域知識

#### `rules`（選填）

以產物 ID 為鍵的規則集合，疊加於 schema 內建指引上。

```yaml
rules:
  <artifact-id>:
    - 規則 1
    - 規則 2
```

規則只會注入對應產物的提示中，不會影響全部產物。

### 注入格式

生成產物指令時會產生：

```xml
<context>
Tech stack: TypeScript, React, Node.js, PostgreSQL
API style: RESTful, documented in docs/api-conventions.md
...
</context>

<rules>
- Include rollback plan
- Identify affected teams and notify in #platform-changes
</rules>

<template>
[Schema 內建的模板內容]
</template>
```

上下文會出現在所有產物提示中，規則只會對應產物出現。

### 設定建立策略

**為何整合進 `artifact-experimental-setup`？**

此功能主攻**實驗性工作流程使用者**，決定在實驗安裝階段建立設定（而非獨立命令）是因：

**理由：**
1. **單一入口** — 使用者設置實驗功能時正處於「配置模式」
2. **語境時機** — 在設定工作流程時自然設定專案預設
3. **避免過早介面暴露** — 功能穩定前不提供獨立 `openspec config init` 命令
4. **實驗範圍** — 設定保持實驗性功能，非穩定 API
5. **漸進揭露** — 使用者可跳過，改日手動新增

**未來演進路徑：**

```
今日（實驗功能）
  openspec artifact-experimental-setup
    → 提示建立 config
    → 建立 .claude/skills/
    → 建立 openspec/config.yaml

未來（功能成熟）
  openspec init
    → 提示建立 config
    → 建立 openspec/ 目錄
    → 建立 openspec/config.yaml

  + 獨立命令
    openspec config init
    openspec config validate
    openspec config set <key> <value>
```

**為何為選填？**

設定是**疊加性質，非必要條件**：
- OpenSpec 無設定時使用預設
- 使用者可在設置時跳過，稍後手動加上
- 團隊可從簡至繁逐步加入設定
- 無設定檔案即代表套預設，皆正常使用

**設計原則：**
系統永不強制要求有設定，但想客製時可輕鬆建立。

## 範圍

### 包含項目

**核心設定系統：**
- 用 Zod 定義 `ProjectConfig` 類型
- 新增 `readProjectConfig()` 讀取函式，包含錯誤處理
- 指令生成中注入上下文（所有產物）
- 指令生成中注入規則（針對產物）
- schema 解決優先採用 config 中的 `schema` 欄位
- 更新 `openspec new change` 以使用 config 中的 schema 當預設

**設定建立（實驗安裝）：**
- 擴增 `artifact-experimental-setup` 命令，支援選擇性建立設定
- 互動式提示選擇 schema（附說明）
- 互動式提示輸入專案上下文（多行可跳過）
- 互動式提示輸入產物規則（可跳過）
- 建立後立即驗證設定
- 提供清晰跳過選項
- 顯示產生的設定檔位置與使用示例

### 不包含項目

- `skip` / `add` 的結構變更（此類變更請走分支路徑）
- 使用檔案路徑參考的 context（暫只支持字串，未來可能添加）
- 全域使用者設定（XDG 等）
- 與標準 `openspec init` 整合（將於實驗期結束時加入）
- 獨立 `openspec config init` 命令（未來可能添加）
- `openspec config validate` 命令（未來可能添加）
- 設定編輯／更新命令（目前用戶直接編輯 YAML）

## 使用者體驗

### 設定建立（實驗工作流程）

使用者執行實驗工作流程設定時，會被提示是否建立 config：

```bash
$ openspec artifact-experimental-setup

Setting up experimental artifact workflow...

✓ Created .claude/skills/openspec-explore/SKILL.md
✓ Created .claude/skills/openspec-new-change/SKILL.md
✓ Created .claude/skills/openspec-continue-change/SKILL.md
✓ Created .claude/skills/openspec-apply-change/SKILL.md
✓ Created .claude/skills/openspec-ff-change/SKILL.md
✓ Created .claude/skills/openspec-sync-specs/SKILL.md
✓ Created .claude/skills/openspec-archive-change/SKILL.md

✓ Created .claude/commands/opsx/explore.md
✓ Created .claude/commands/opsx/new.md
✓ Created .claude/commands/opsx/continue.md
✓ Created .claude/commands/opsx/apply.md
✓ Created .claude/commands/opsx/ff.md
✓ Created .claude/commands/opsx/sync.md
✓ Created .claude/commands/opsx/archive.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 專案設定（選填）

設定 OpenSpec 工作流程預設。

? 建立 openspec/config.yaml？ (Y/n) Y

? 新變更預設使用哪個 schema？
  ❯ spec-driven (proposal → specs → design → tasks)
    tdd (spec → tests → implementation → docs)

? 加入專案上下文？（選填）
  專案上下文會在建立產物時提供給 AI。
  範例：技術棧、慣例、風格指南、領域知識

  按 Enter 跳過，或輸入／貼上內容：
  │ Tech stack: TypeScript, React, Node.js, PostgreSQL
  │ API style: RESTful, documented in docs/api-conventions.md
  │ Testing: Jest + React Testing Library
  │ We value backwards compatibility for all public APIs
  │
  [完成請按 Enter]

? 加入每個產物的規則？（選填） (Y/n) Y

  哪些產物要有自訂規則？
  [空白鍵選取，完成請按 Enter]
  ◯ proposal
  ◉ specs
  ◯ design
  ◯ tasks

? specs 產物的規則：
  每行輸入一條規則，空行結束輸入：
  │ Use Given/When/Then format for scenarios
  │ Reference existing patterns before inventing new ones
  │
  [空行結束]

✓ 建立 openspec/config.yaml

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🎉 設定完成！

📖 設定檔位置：openspec/config.yaml
   • 預設 schema：spec-driven
   • 已加入上下文：（4 行）
   • 規則：1 個產物已設定

使用說明：
  • 新變更預設使用 'spec-driven' schema
  • 上下文注入所有產物指令
  • 規則套用於指定產物

與團隊分享設定：
  git add openspec/config.yaml .claude/
  git commit -m "Setup OpenSpec experimental workflow with project config"

[後續實驗設定的輸出...]
```

**主要 UX 決策：**

1. **於設定流程中提示** — 使用者本來就在配置實驗功能狀態，時機適合
2. **每步皆可跳過** — 清楚跳過選項，無強制配置
3. **引導式提示** — schema 描述、上下文範例、產物選取清單
4. **立即驗證** — 建立後即驗證，錯誤即時反饋
5. **清晰輸出說明** — 告知建立內容及影響

### 手動創建設定

使用者也可以手動新建或跳過安裝後手動新增：

```bash
# 手動建立 config 檔案
cat > openspec/config.yaml << 'EOF'
schema: spec-driven

context: |
  Tech stack: TypeScript, React, Node.js
  We follow REST conventions documented in docs/api.md
  All changes require backwards compatibility consideration

rules:
  proposal:
    - Must include rollback plan
    - Must identify affected teams
  specs:
    - Use Given/When/Then format
EOF
```

### 對工作流程的影響

建立設定後，實驗工作流程將有以下變化：

**1. 預設 Schema 自動帶入**

```bash
# 沒有 config 前，要指定 schema
/opsx:new my-feature --schema spec-driven

# 設定 config 後，自動帶 schema
/opsx:new my-feature
# 自動使用 config 內的 spec-driven

# 仍可用 flag 覆寫
/opsx:new my-feature --schema tdd
# 使用 tdd，忽略設定
```

**2. 上下文注入（所有產物）**

```bash
# 查詢產物指令
openspec instructions proposal --change my-feature

# 輸出包含專案上下文：
<context>
Tech stack: TypeScript, React, Node.js, PostgreSQL
API style: RESTful, documented in docs/api-conventions.md
Testing: Jest + React Testing Library
We value backwards compatibility for all public APIs
</context>

<template>
[Schema 的 proposal 模板]
</template>
```

上下文會注入所有產物指令中（proposal、specs、design、tasks 等）。

**3. 規則注入（特定產物）**

```bash
# 查詢有規則的產物指令
openspec instructions specs --change my-feature

# 輸出含指定產物規則：
<context>
[專案上下文]
</context>

<rules>
- Use Given/When/Then format for scenarios
- Reference existing patterns before inventing new ones
</rules>

<template>
[Schema 的 specs 模板]
</template>
```

規則只出現在設定的產物中，未設定規則的產物（如 design、tasks）不會有 `<rules>` 區塊。

```bash
openspec instructions design --change my-feature
# 輸出只有 <context> 跟 <template> ，無 <rules>
```

### 團隊共享

```bash
# 提交設定
git add openspec/config.yaml
git commit -m "Add project config with context and rules"

# 全隊均可同步享有相同上下文及規則
```

## 實作說明

### 需修改／新增檔案

| 檔案                         | 內容說明                                           |
|------------------------------|----------------------------------------------------|
| `src/core/project-config.ts`  | **新增檔案**：型別定義、解析、讀取及驗證輔助                 |
| `src/core/artifact-graph/instruction-loader.ts` | 注入上下文（所有產物）、規則（特定產物）               |
| `src/utils/change-utils.ts`    | 在 `createChange()` 中以 config schema 作為預設           |
| `src/utils/change-metadata.ts` | 更新 `resolveSchemaForChange()`，改為優先抓 config          |
| `src/commands/artifact-workflow.ts` | 擴充 `artifactExperimentalSetupCommand()`，新增設定建立互動流程 |
| `src/core/config-prompts.ts`   | **新增檔案**：設定建立的重用互動式提示模組                     |

### 設定檔位置

固定為專案根目錄下的 `./openspec/config.yaml`，不支援全域或 XDG 設定以簡化處理。

### 解決序優先順序更新

從高至低為：

```
1. --schema CLI 參數                 # 明確覆寫
2. 變更目錄中的 .openspec.yaml      # 針對變更的綁定設定
3. openspec/config.yaml 中 schema   # 專案預設（新增）
4. "spec-driven"                   # 硬編碼預設
```

### 驗證規則

- `schema` 必須是已存在的 schema 名稱
- `context` 必須為字串
- `rules` 必須為物件，鍵為字串(產物 ID)，值為字串陣列
- `rules` 中未知產物 ID 警告（允許前向相容）

### 實驗安裝整合

**`src/commands/artifact-workflow.ts` 中 `artifactExperimentalSetupCommand()` 變更流程大致為：**

1. 顯示區塊標頭：
   ```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   📋 專案設定（選填）
   設定 OpenSpec 工作流程預設。
   ```

2. 提示是否建立 config：
   - 是／否，預設是「是」
   - 否則跳過整個設定流程並顯示後續說明
   - 是時跳入詳細提示

3. Schema 選擇提示：
   - 透過 `listSchemasWithInfo()` 列出 schema 名稱與說明
   - 預設選擇第一個 schema（通常是 spec-driven）

4. 輸入專案上下文：
   - 多行輸入或編輯器（若有支援）
   - 顯示範例（技術棧、慣例、風格指南）
   - 可留空跳過

5. 是否新增產物規則提示：
   - 是／否，預設否（因規則較少用）
   - 是時，顯示 checkbox 列表供選擇產物
   - 針對每個選擇的產物，逐行輸入多條規則，空行結束

6. 建立並驗證設定：
   - 組成 `ProjectConfig` 物件
   - 用 Zod 驗證
   - 用 YAML 寫入 `openspec/config.yaml`
   - 失敗時顯示錯誤並詢問是否重試或跳過

7. 顯示成功摘要：
   - 設定檔路徑
   - 用到的 schema、上下文行數、規則產物數
   - 使用說明與建議 git commit

**錯誤處理示例：**

- 選到不存在的 schema → 顯示可用清單並嘗試模糊搜尋提示
- 上下文過大（>50KB）→ 拒絕並要求減量
- 規則參考不存在的產物 → 警告但允許繼續
- 寫檔失敗 → 顯示錯誤訊息建議手動建立
- 同名設定已存在 → 提示跳過設定步驟
- 使用者按 Ctrl+C → 顯示取消訊息，繼續建立技能與命令

**若設定檔已存在時：**

```bash
$ openspec artifact-experimental-setup

[技能與指令建立完成...]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 專案設定

ℹ️  openspec/config.yaml 已存在，跳過設定建立。

   如需更新設定，請手動編輯 openspec/config.yaml 或：
   1. 刪除 openspec/config.yaml
   2. 再次執行 openspec artifact-experimental-setup

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[後續設定輸出...]
```

避免誤覆寫使用者設定。

**實作方式：**

建立獨立模組 `src/core/config-prompts.ts`：

```typescript
export interface ConfigPromptResult {
  createConfig: boolean;
  schema?: string;
  context?: string;
  rules?: Record<string, string[]>;
}

export async function promptForConfig(): Promise<ConfigPromptResult> {
  // 透過 inquirer 或類似工具提示
  // 回傳結構化結果供後端建立設定檔用
  // Ctrl+C 會丟出 ExitPromptError，呼叫處處理
}
```

**在 setup 命令捕捉 Ctrl+C：**

```typescript
try {
  const configResult = await promptForConfig();
  if (configResult.createConfig) {
    writeConfigFile(configResult);
    console.log('✓ Created openspec/config.yaml');
  }
} catch (error) {
  if (error.name === 'ExitPromptError') {
    console.log('\nℹ️  Config creation cancelled');
    console.log('   Skills and commands already created');
    console.log('   Run setup again to create config later');
    // 非致命錯誤，繼續執行後續
  } else {
    throw error;
  }
}
```

讓提示模組獨立、重用、可測試。

### 依賴

**互動式提示工具可選：**

1. **@inquirer/prompts**（推薦）
   - 現代、tree-shakeable、TypeScript 支援良好
   - 可單獨引入 `input`, `confirm`, `checkbox`, `editor` 等提示
   - OpenSpec 可能已使用，可輕量加值

2. 傳統 **inquirer**
   - 生態成熟，功能完整
   - 體積較大

**所需提示類型：**
- `confirm`：建立設定？加入規則？
- `select`：schema 選擇帶描述
- `editor` 或多行 `input`：專案上下文
- `checkbox`：產物規則選擇
- `input`（多次）：規則逐行輸入

**無額外依賴方案：**

使用 Node 內建 `readline` 實作，缺點為使用者體驗較差，需自行實作方塊選取等功能。

**建議使用 `@inquirer/prompts` 確保良好 UX，因為設定流程只需執行一次。**

### YAML 序列化

設定建立需將物件轉為 YAML：

- 使用套件：`yaml` （OpenSpec 已有依賴）
- 用 `yaml.stringify()` 寫出，保留多行字串（`|` 標記）
- 格式設定：2 空白縮排，非必要不加引號

範例：

```typescript
import { stringify } from 'yaml';

const config = {
  schema: 'spec-driven',
  context: 'Multi-line\ncontext\nhere',
  rules: { proposal: ['Rule 1', 'Rule 2'] }
};

const yamlContent = stringify(config, {
  indent: 2,
  defaultStringType: 'QUOTE_DOUBLE',
  defaultKeyType: 'PLAIN',
});
// 多行字串自動轉為 | 標記格式
```

## 測試考量

**核心功能測試：**
- 使用完整欄位（schema、context、rules）建立設定並解析
- 建立最簡設定（只有 schema）並解析
- 驗證上下文出現在所有產物指令中
- 驗證規則只出現在指定產物指令中
- 驗證 config schema 作為新變更預設
- 驗證 CLI `--schema` 參數可覆寫 config
- 驗證變更的 `.openspec.yaml` 可覆寫 config
- 缺少設定時能正常降級到預設
- YAML 無效語法時出警告而非崩潰
- schema 欄位不合法時顯示警告並列出有效 schema
- rules 中未知產物 ID 警告但不終止流程

**schema 解析優先順序測試：**
- 測試四層優先順序依序是否正確生效

**上下文與規則注入測試：**
- 驗證輸出格式
- 驗證多行維持且無轉義問題
- 空上下文或規則不產生標籤

**實驗安裝測試：**
- 跳過設定建立
- 建立最簡設定
- 建立完整設定
- schema 選擇測試
- 多行上下文測試
- 規則輸入及產物選擇測試
- 驗證建立時的錯誤處理
- 寫檔失敗的錯誤處理
- 可解析產生的設定檔
- 成功摘要輸出

**邊界情況測試：**
- 已存在但空白的設定檔
- 接受 `.yml` 副檔名
- 同時存在 `.yaml` 和 `.yml` 時優先 `.yaml`
- 上下文含 YAML 特殊字元的處理
- 規則含空字串的濾除或警告
- 引用不存在的 schema 之錯誤及提示
- 子目錄非 root 放置 config 不被找到

**相容性測試：**
- 無設定檔的既有專案可正常使用
- 有 `.openspec.yaml` 元資料的變更可正常覆寫設定
- 新增 config 不影響既有進行中變更

**整合測試：**
- 建立 config → 新增變更 → 驗證 schema 用法
- 建立 config → 讀指令 → 驗證上下文注入
- 建立 config → 讀指令 → 驗證規則注入
- 修改 config → 驗證變化即時反映（無快取）
- 執行 `artifact-experimental-setup` → 建立 config → 新增變更 → 驗證流程

## 相關變更

- **project-local-schemas**：支援 `schema: my-workflow` 指向專案內本地 schema


## 附錄：完整設定 Schema

```typescript
import { z } from 'zod';

// Zod schema 同時作為執行時驗證與文件型別
// 類型由 schema 自動推斷以確保型別安全
export const ProjectConfigSchema = z.object({
  // 必填：使用哪個工作流程 schema（如 "spec-driven", "tdd" 或本地 schema 名稱）
  schema: z.string().min(1).describe('The workflow schema to use (e.g., "spec-driven", "tdd")'),

  // 選填：專案上下文，將注入所有產物指令中
  // 最大長度限制為 50KB（解析時強制）
  context: z.string().optional().describe('Project context injected into all artifact instructions'),

  // 選填：每個產物的規則，疊加於 schema 內建指引
  rules: z.record(
    z.string(),           // 產物 ID
    z.array(z.string())   // 規則字串陣列
  ).optional().describe('Per-artifact rules, keyed by artifact ID'),
});

export type ProjectConfig = z.infer<typeof ProjectConfigSchema>;

// 註：解析時使用 safeParse()，能抵抗錯誤欄位，
// 只警告不阻止其他欄位讀取
```

## 附錄：視覺化摘要

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   使用者提供：                                                │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ openspec/config.yaml                                    │   │
│   │                                                         │   │
│   │ schema: spec-driven                                     │   │
│   │ context: "We use React, TypeScript..."                  │   │
│   │ rules:                                                  │   │
│   │   proposal: [...]                                       │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ OpenSpec 合併：                                        │   │
│   │                                                         │   │
│   │   Schema (spec-driven)                                  │   │
│   │   + 使用者上下文                                       │   │
│   │   + 使用者規則                                         │   │
│   │   ─────────────────────────                             │   │
│   │   = 強化的指令                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ Agent 看到（以 proposal 產物為例）：                   │   │
│   │                                                         │   │
│   │ <context>                                               │   │
│   │ We use React, TypeScript...                             │   │
│   │ </context>                                              │   │
│   │                                                         │   │
│   │ <rules>                                                 │   │
│   │ - Include rollback plan                                 │   │
│   │ - Identify affected teams                               │   │
│   │ </rules>                                                │   │
│   │                                                         │   │
│   │ <template>                                              │   │
│   │ [內建 proposal 模板]                                    │   │
│   │ </template>                                             │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```