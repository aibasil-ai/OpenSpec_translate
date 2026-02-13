## 背景

OpenSpec 目前從兩個位置解析 schema：
1. 使用者覆寫：`~/.local/share/openspec/schemas/<name>/`
2. 套件內建：`<npm-package>/schemas/<name>/`

此變更新增第三個、優先級最高的層級：專案內 schema，路徑為 `./openspec/schemas/<name>/`。

`src/core/artifact-graph/resolver.ts` 中的 resolver 函式目前沒有接收 `projectRoot` 參數，因為使用者與套件路徑都是絕對路徑。為支援專案內 schema，我們需要將專案根目錄上下文傳入 resolver。

## 目標 / 非目標

**目標：**
- 啟用版本控制的自訂工作流程 schema
- 允許團隊以 git 分享 schema，免除每台機器設定
- 維持既有 resolver API 向後相容
- 整合專案設定 `config.yaml` 中的 `schema` 欄位（配合專案設定變更）

**非目標：**
- 不實作 schema 繼承或 `extends` 關鍵字
- 不支援範本層級覆寫（部分 fork）
- 不新增 schema 管理 CLI 指令(`openspec schema copy/which/diff/reset`)
- 不檢查專案內 schema 名稱與內建 schema 衝突（shadowing 是刻意的）

## 決策

### 決策 1：resolver 函式加入可選的 `projectRoot` 參數

**選擇：** 在 resolver 函式中加入可選參數 `projectRoot?: string`，而非內部使用 `process.cwd()`。

**考量替代方案：**
- 直接在內部呼叫 `process.cwd()`：API 更簡單但行為隱含，較難測試，且不符現有程式碼設計
- 建立獨立的專案-aware 函式：避免破壞現有 API，但造成調用更麻煩，需要呼叫端組合使用

**理由：** 程式碼庫的慣例是 CLI 指令從 `process.cwd()` 取得專案根目錄，再傳給需要的函式。加入可選參數保持向後相容且明確、可測試。

**影響函式：**
```typescript
getSchemaDir(name: string, projectRoot?: string): string | null
listSchemas(projectRoot?: string): string[]
listSchemasWithInfo(projectRoot?: string): SchemaInfo[]
resolveSchema(name: string, projectRoot?: string): SchemaYaml
```

### 決策 2：解析順序為 專案 → 使用者 → 套件

**選擇：** 專案內 schema 優先，其次是使用者覆寫，最後是套件內建。

**理由：**
- 專案內代表團隊的意圖（版本控管且共享），應優先
- 使用者覆寫方便個人實驗，不影響團隊
- 套件內建為預設備援

```
1. ./openspec/schemas/<name>/              # 專案內（最高優先）
2. ~/.local/share/openspec/schemas/<name>/ # 使用者覆寫
3. <npm-package>/schemas/<name>/           # 套件內建（最低）
```

### 決策 3：新增 `getProjectSchemasDir()` 輔助函式

**選擇：** 建立函式取得專案 schema 目錄路徑。

```typescript
function getProjectSchemasDir(projectRoot: string): string {
  return path.join(projectRoot, 'openspec', 'schemas');
}
```

**理由：** 承襲既有 `getPackageSchemasDir()`、`getUserSchemasDir()` 模式。集中管理路徑邏輯。

### 決策 4：擴充 `SchemaInfo.source` 型別新增 `'project'`

**選擇：** 將來源型別從 `'package' | 'user'` 增加為 `'project' | 'user' | 'package'`。

**理由：** 使用者介面與消費端需要辨識專案內 schema 以供顯示（例如 `schemasCommand` 指令）。

### 決策 5：不特別處理同名 schema 衝突

**選擇：** 若專案內 schema 名稱與內建相同（例如 `spec-driven`），由專案內版本取得優先，不警告、不錯誤。

**理由：** 這是刻意的陰影遮蔽（shadowing），方便團隊自訂並維持 familiar 名稱。

## 風險 / 折衷

### 風險：專案內 schema 覆蓋內建可能造成混淆

團隊在 `openspec/schemas/spec-driven/` 自訂，可能打破預期的內建行為。

**緩解：** `openspec schemas` 指令會顯示 schema 來源，如 `spec-driven (project)` 與 `spec-driven (package)`，提醒使用者區別。

### 風險：呼叫端可能遺漏 `projectRoot` 參數

若忘記傳入，找不到專案內 schema。

**緩解措施：**
- 逐步修正需要支援專案 schema 的呼叫點
- `projectRoot` 未傳則維持舊有使用者+套件解析，無意外中斷

### 折衷：`projectRoot` 參數設為可選

維持向後相容，但部分路徑可能跳過專案解析。

**接受原因：** 向後相容優先，主入口（CLI）必會傳入 `projectRoot`。

## 實作方向

1. **更新 `resolver.ts`：**
   - 新增 `getProjectSchemasDir(projectRoot: string)` 函式
   - 修改 `getSchemaDir()`，若有 `projectRoot` 則優先檢查專案路徑
   - 修改 `listSchemas()`，若有 `projectRoot` 則也包含專案 schema
   - 修改 `listSchemasWithInfo()`，專案 schema 來源標示為 `'project'`
   - 更新 `SchemaInfo` 類型將 `'project'` 加入 source 聯合

2. **修改 `artifact-workflow.ts`：**
   - 更新 `schemasCommand` 傳遞 `projectRoot`
   - 顯示 schema 來源標籤（project/user/package）

3. **其他呼叫端：**
   - 檢查並更新需支援專案 schema 的呼叫，加入 `projectRoot`
   - `config.yaml` schema 解析已擁有 `projectRoot`，可直接利用