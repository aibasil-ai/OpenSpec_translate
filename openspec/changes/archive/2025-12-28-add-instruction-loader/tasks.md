# Tasks

## Implementation Tasks

- [x] 創建 `instruction-loader` 規範於 `openspec/specs/instruction-loader/spec.md`
- [x] 實作 `loadTemplate` 函式以從 schema 目錄載入範本
- [x] 實作 `loadChangeContext` 函式以結合圖與完成狀態
- [x] 實作 `generateInstructions` 函式以以變更上下文豐富範本
- [x] 實作 `formatChangeStatus` 函式以呈現易讀的狀態輸出
- [x] 從 `src/core/artifact-graph/index.ts` 匯出新函式
- [x] 在 `test/core/artifact-graph/instruction-loader.test.ts` 新增完整測試
- [x] 驗證建置成功通過
- [x] 驗證所有測試皆通過