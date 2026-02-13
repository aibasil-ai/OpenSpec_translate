## 為什麼

目前，內建的 schemas 是以 TypeScript 物件形式嵌入在 `builtin-schemas.ts` 中。這種方式對 schema 有效，但無法支援同地模板（co-located templates）。為了啟用自包含的 schema 套件（schema 與模板一起），我們需要將 schemas 重構為目錄結構。

## 變更內容

- **重大變更（內部）：** 將內建 schema 從嵌入的 TS 物件移至實際的目錄結構
- Schema 變成包含 `schema.yaml` 與 `templates/` 的目錄
- 更新 `resolveSchema()` 以從目錄結構載入
- 移除 `builtin-schemas.ts`（由基於檔案的 schema 取代）
- 更新解析邏輯，先檢查使用者目錄 → 套件目錄

## 影響

- 受影響規格：`artifact-graph`（schema 解析變更）
- 受影響程式碼：
  - 移除 `src/core/artifact-graph/builtin-schemas.ts`
  - 更新 `src/core/artifact-graph/resolver.ts`
  - 新增套件根目錄下的 `schemas/` 目錄
- 無外部 API 變動（解析仍回傳 `SchemaYaml`）