# 新增 Diff 指令至 OpenSpec CLI

## 為什麼

開發者需要輕鬆查看提案規格變更與現有規格間的差異，而無需手動比較檔案。

## 變更內容

- 新增 `openspec diff [change-name]` 指令，可顯示變更規格與現有規格間的差異
- 比較 `changes/[change-name]/specs/` 目錄下檔案與 `specs/` 中對應檔案
- 以統一格式（unified diff）輸出新增、刪除及修改的行數
- 支援彩色輸出，提高閱讀性

## 影響範圍

- 受影響的規格：新增功能 `cli-diff`
- 受影響的程式碼：
  - `src/cli/index.ts` - 新增 diff 指令
  - `src/core/diff.ts` - 新增差異比較邏輯檔案（約 80 行）