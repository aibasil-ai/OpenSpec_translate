# improve-validate-error-messages

## Why

開發者在解決驗證失敗時常感困難，因為當前的錯誤訊息缺乏具體可行的指引。常見問題包括：缺少 delta、缺少必要章節，以及格式錯誤的 scenarios 被靜默忽略。若無清晰的修正步驟，使用者無法快速修正結構或格式，導致挫折感及重工。改進錯誤訊息，加入具體修正方法、檔案/章節提示與推薦指令，將大幅縮短達成成功驗證的時間並提升 OpenSpec 的易用性。

## What Changes

- 驗證錯誤必須包含具體的修正步驟（需要更改內容及位置）。
- 「No deltas found」錯誤必須引導使用者建立含適當 delta 標頭的 `specs/` 目錄，並建議除錯指令。
- 缺少必要章節（Spec：Purpose/Requirements；Change：Why/What Changes）必須包含預期標頭名稱及簡易範例骨架。
- 可能格式錯誤的 scenarios（使用項目符號的 WHEN/THEN/AND）必須發出針對性警告，說明應使用 `#### Scenario:` 格式並展示轉換範本。
- 所有報告的問題必須包含來源檔案路徑及結構化位置（例如 `deltas[0].requirements[0]`）。
- 非 JSON 輸出在無效時應以簡短「下一步驟」頁尾做結束。

## Impact

- 受影響 CLI：validate
- 受影響程式碼：
  - `src/commands/validate.ts`
  - `src/core/validation/validator.ts`
  - `src/core/validation/constants.ts`
  - `src/core/parsers/*`（新增包覆錯誤以提供更豐富上下文）