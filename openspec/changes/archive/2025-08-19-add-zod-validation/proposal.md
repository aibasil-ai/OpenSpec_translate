# 變更：新增 Zod 於執行時驗證

## 為什麼

雖然 spec 與 change 指令可輸出 JSON，但目前僅執行基本結構檢查，缺乏嚴格的執行時驗證。這可能導致無效的 spec 或 change 被處理、缺少必要欄位時導致的靜默失敗，以及不夠明確的錯誤訊息。

## 變更內容

- 強化現有的 `spec validate` 與 `change validate` 指令，加入嚴格的 Zod 驗證
- 在 archive 指令加入驗證，確保變更有效後才執行
- 在 diff 指令加入驗證，確保變更格式正確
- 提供以 JSON 格式輸出的詳細驗證報告
- 新增 `--strict` 模式，遇到警告即失敗

## 影響範圍

- **受影響的 spec**：cli-spec、cli-change、cli-archive、cli-diff
- **受影響的程式碼**：
  - src/commands/spec.ts（強化 validate 子指令）
  - src/commands/change.ts（強化 validate 子指令）
  - src/core/archive.ts（新增預先驗證）
  - src/core/diff.ts（新增驗證檢查）