## 為什麼

我們想將 `spec-driven` 重新命名為 `openspec-default`，以更好地反映它是標準／預設的工作流程。然而，直接重新命名會破壞現有專案中 `openspec/config.yaml` 裡的 `schema: spec-driven` 設定。增加別名支援能讓兩者名稱互通，實現平滑過渡而不會有破壞性改變。

## 變更內容

- 在 schema 解析器中新增 schema 別名解析功能
- `openspec-default` 及 `spec-driven` 將同時解析到同一個 schema
- 物理目錄仍維持 `schemas/spec-driven/`（或可改名為 `schemas/openspec-default/`，且 `spec-driven` 作為別名）
- 所有 CLI 指令與設定檔都可接受任一名稱
- 不需變更既有使用者設定

## 功能

### 新增功能

- `schema-aliases`：支援 schema 名稱別名，讓多個名稱能解析至相同的 schema 目錄

### 修改功能

<!-- 沒有改變既有的規格層行為－這是純粹的新增內容 -->

## 影響面

- `src/core/artifact-graph/resolver.ts` - 新增別名解析邏輯
- `schemas/` 目錄 - 可選擇將 `spec-driven` 改名為 `openspec-default`
- 文件：改為推薦使用 `openspec-default`，並註明 `spec-driven` 仍然有效
- 預設 schema 常數：將 `DEFAULT_SCHEMA` 改為 `openspec-default`