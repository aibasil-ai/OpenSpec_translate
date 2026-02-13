## 1. 更新解析器類型及輔助函式

- [x] 1.1 更新 `SchemaInfo.source` 類型，在 `src/core/artifact-graph/resolver.ts` 中包含 `'project'`
- [x] 1.2 新增 `getProjectSchemasDir(projectRoot: string): string` 函式

## 2. 更新 Schema 解析函式

- [x] 2.1 更新 `getSchemaDir(name, projectRoot?)`，當提供 `projectRoot` 時優先檢查專案本地目錄
- [x] 2.2 更新 `resolveSchema(name, projectRoot?)`，傳遞 `projectRoot` 至 `getSchemaDir`
- [x] 2.3 更新 `listSchemas(projectRoot?)`，包含專案本地 schemas
- [x] 2.4 更新 `listSchemasWithInfo(projectRoot?)`，包含 `source: 'project'` 的專案 schemas

## 3. 更新 CLI 指令

- [x] 3.1 更新 `schemasCommand`，傳遞 `projectRoot` 並於輸出中顯示來源標籤

## 4. 更新調用端

- [x] 4.1 審核並更新需要支援專案本地 schema 的調用端，改為傳遞 `projectRoot`

## 5. 測試

- [x] 5.1 新增 `getProjectSchemasDir()` 單元測試
- [x] 5.2 新增專案本地 schema 解析優先權單元測試
- [x] 5.3 新增相容舊版（無 `projectRoot` 即僅含使用者及套件層級）單元測試
- [x] 5.4 新增含專案 schemas 的 `listSchemas()` 單元測試
- [x] 5.5 新增含 `source: 'project'` 的 `listSchemasWithInfo()` 單元測試
- [x] 5.6 新增包含本地 schema 的暫時專案整合測試