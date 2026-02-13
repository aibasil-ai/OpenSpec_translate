# 採用未來狀態儲存來處理 OpenSpec 變更

## 為什麼

目前將規格變更以差異檔案（`.spec.md.diff`）方式儲存，對人類與 AI 均造成困擾。帶有 `+` 與 `-` 前綴的差異語法使規格難以閱讀，AI 工具在理解未來狀態時對此格式感到困難，且 GitHub 無法在不同資料夾的當前與預期規格之間呈現良好的比較視圖。

## 變更內容

- 將儲存方式從差異檔（`patches/[capability]/spec.md.diff`）改為儲存完整的未來狀態規格檔（`specs/[capability]/spec.md`）
- 更新所有文件以反映新的儲存格式
- 將現有的 `add-init-command` 變更遷移至新格式
- 新增 `openspec-conventions` 能力用以記錄這些慣例

## 影響

- 受影響的規格：新增 `openspec-conventions` 能力
- 受影響的程式碼：
  - openspec/README.md （第 85-108 行）
  - docs/PRD.md （第 376-382 行、778-783 行）
  - docs/openspec-walkthrough.md （第 58-62 行、112-126 行）
  - openspec/changes/add-init-command/ （需進行遷移）