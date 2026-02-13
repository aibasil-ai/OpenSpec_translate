## 為什麼

Slice 1（artifact-graph）提供圖形操作和狀態檢測。Slice 2（change-utils）提供變更創建功能。我們現在需要能夠加載工件模板並用變更特定的上下文豐富它們，以便用戶/代理知道下一步要創建什麼。

## 變更內容

- 新增從 schema 資料夾解析模板的功能（使用自 `restructure-schema-directories` 的結構）
- 新增指令豐富功能，將變更上下文注入模板中
- 新增 CLI 輸出的狀態格式化功能
- 新增 `instruction-loader` 功能模組

## 依賴關係

- 需要先實現 `restructure-schema-directories`（將 schema 作為資料夾，並與模板共存）

## 影響範圍

- 受影響規格：新增 `instruction-loader` 規格
- 受影響程式碼：`src/core/artifact-graph/`（新增檔案）
- 建立於：`artifact-graph`（Slice 1），使用 `ArtifactGraph`、`detectCompleted`、`resolveSchema`