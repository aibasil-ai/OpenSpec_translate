## 1. 建立 Schema 目錄

- [ ] 1.1 在套件根目錄建立 `schemas/` 目錄
- [ ] 1.2 從 `SPEC_DRIVEN_SCHEMA` 建立 `schemas/spec-driven/schema.yaml`
- [ ] 1.3 在 `schemas/spec-driven/templates/` 建立範本佔位檔
- [ ] 1.4 從 `TDD_SCHEMA` 建立 `schemas/tdd/schema.yaml`
- [ ] 1.5 在 `schemas/tdd/templates/` 建立範本佔位檔

## 2. 更新 Schema 解析

- [ ] 2.1 新增使用 `import.meta.url` 的 `getPackageSchemasDir()` 函式
- [ ] 2.2 新增 `getSchemaDir(name)` 用來解析 schema 目錄路徑
- [ ] 2.3 更新 `resolveSchema()` 讓其能從目錄結構載入
- [ ] 2.4 更新 `listSchemas()` 改由掃描目錄而非物件鍵
- [ ] 2.5 新增使用者覆寫解析的測試
- [ ] 2.6 新增內建備援的測試

## 3. 清理作業

- [ ] 3.1 移除 `builtin-schemas.ts`
- [ ] 3.2 更新 `index.ts` 的匯出（移除 `BUILTIN_SCHEMAS`、`SPEC_DRIVEN_SCHEMA` 與 `TDD_SCHEMA`）
- [ ] 3.3 更新匯入已移除匯出的程式碼

## 4. 套件發行設定

- [ ] 4.1 在 `package.json` 的 `files` 陣列中加入 `schemas/`
- [ ] 4.2 確認 schemas 已包含在編譯發行包內

## 5. 修正範本路徑

- [ ] 5.1 更新 `schema.yaml` 檔案內的 `template` 欄位（移除 `templates/` 前綴）
- [ ] 5.2 確保範本路徑相對於 schema 的 templates 目錄