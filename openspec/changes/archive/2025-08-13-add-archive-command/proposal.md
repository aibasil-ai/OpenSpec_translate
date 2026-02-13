## 為什麼
需要一個指令能將已完成的變更歸檔到 archive 資料夾並加上適當的日期前綴，遵循 OpenSpec 的慣例。目前需要手動移動並重新命名變更檔案。

## 變更項目
- 新增 `archive` 指令到 CLI，將變更移至 `changes/archive/YYYY-MM-DD-[change-name]/`
- 歸檔前檢查是否有未完成的任務，並提醒使用者
- 支援互動式選擇要歸檔的變更
- 若目標資料夾已存在，禁止歸檔
- 從變更未來狀態的 specs 更新主規格（從 `changes/[name]/specs/` 複製至 `openspec/specs/`）
- 在更新規格前顯示確認提示，列出將被新增/更新的規格
- 支援 `--yes` 旗標以跳過確認，方便自動化使用

## 影響範圍
- 受影響的規格：cli-archive（新增）
- 受影響的程式碼：src/cli/index.ts，src/core/archive.ts（新增）