## 為什麼

目前，使用者必須透過指定每個 ID 逐一驗證變更和規格。這在以下情況造成摩擦：
- 團隊想在發布前驗證所有變更/規格
- 開發人員需要確保多個相關變更間的一致性
- 使用者執行驗證指令時未帶參數，卻收到錯誤而非實用指引
- 子指令結構使使用者需事先知道要驗證的是變更或規格

## 變更內容

- 新增全域頂層 `validate` 指令，提供直覺式旗標（--all、--changes、--specs）
- 增強現有的 `change validate` 和 `spec validate`，支援互動式選擇（向後相容）
- 預設在無引數時啟用互動式選擇
- 支援直接驗證項目：`openspec validate <item>`，並自動判斷類型

## 影響範圍

- 新增規格：cli-validate
- 需增強規格：cli-change、cli-spec（以維持向後相容）
- 受影響程式碼：src/cli/index.ts、src/commands/validate.ts（新增）、src/commands/spec.ts、src/commands/change.ts