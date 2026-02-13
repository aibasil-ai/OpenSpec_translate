## 前置條件

- [x] 0.1 先實作 `add-per-change-schema-metadata`（用於自動偵測 schema）

## 1. Schema 格式

- [x] 1.1 新增 `ApplyPhaseSchema` Zod schema 至 `src/core/artifact-graph/types.ts`
- [x] 1.2 更新 `SchemaYamlSchema`，加入可選的 `apply` 欄位
- [x] 1.3 匯出 `ApplyPhase` 型別

## 2. 更新既有的 Schema

- [x] 2.1 在 `schemas/spec-driven/schema.yaml` 新增 `apply` 區塊
- [x] 2.2 在 `schemas/tdd/schema.yaml` 新增 `apply` 區塊

## 3. 重構 generateApplyInstructions

- [x] 3.1 透過 `resolveSchema(schemaName)` 載入 schema
- [x] 3.2 讀取 `apply.requires` 以判定必須的 artifact
- [x] 3.3 動態檢查 artifact 是否存在（而非硬編路徑）
- [x] 3.4 使用 `apply.tracks` 追蹤進度（若為 null 則跳過）
- [x] 3.5 使用 `apply.instruction` 作為指示文字
- [x] 3.6 根據 schema 中所有存在的 artifact 建立 `contextFiles`

## 4. 處理後備方案

- [x] 4.1 若 schema 無 `apply` 區塊，則要求所有 artifacts 必須存在
- [x] 4.2 預設指示為：「所有 artifacts 均完成。請繼續進行實作。」

## 5. 測試

- [x] 5.1 測試 spec-driven schema 的 apply instructions
- [x] 5.2 測試 tdd schema 的 apply instructions
- [x] 5.3 測試 schema 無 apply 區塊時的 fallback 行為
- [x] 5.4 測試缺少必須 artifacts 時的阻擋狀態