# 工作項目：統一變更狀態模型

## 第一階段：修復 Artifact 工作流程偵測

- [x] 更新 `artifact-workflow.ts` 中的 `validateChangeExists()`，改為檢查目錄是否存在，而非使用 `getActiveChangeIds()`
- [x] 更新錯誤訊息，列出所有變更目錄（不只含 proposal.md 的目錄）
- [x] 新增針對 `openspec status --change <scaffolded-change>` 的測試
- [x] 新增針對 `openspec next --change <scaffolded-change>` 的測試
- [x] 新增針對 `openspec instructions proposal --change <scaffolded-change>` 的測試

## 第二階段：修正 View 指令

- [x] 更新 `view.ts` 中的 `getChangesData()`，回傳三類變更：草稿 (draft)、進行中 (active)、已完成 (completed)
- [x] 修正完成判斷邏輯：`total === 0` 應視為草稿，不是已完成
- [x] 在儀表板渲染中新增「草稿變更 (Draft Changes)」區塊
- [x] 更新摘要，包含草稿數量
- [x] 新增測試，確認草稿變更在 View 中正確顯示

## 第三階段：清理與驗證

- [x] 清理測試變更資料（`test-workflow`、`test-workflow-2`）
- [x] 執行完整測試套件
- [x] 手動測試：`openspec new change foo && openspec status --change foo`
- [x] 手動測試：`openspec new change foo && openspec view` 應在草稿中看到 foo
- [x] 使用 `openspec validate unify-change-state-model --strict` 進行驗證