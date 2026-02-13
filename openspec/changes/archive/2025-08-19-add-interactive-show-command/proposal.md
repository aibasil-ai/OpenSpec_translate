## 原因

使用者經常需要查看變更與規格，但必須事先知道自己是在查看變更還是規格。目前子指令架構（`change show`、`spec show`）在以下情境造成摩擦：
- 使用者想快速查看項目卻要記得其類型
- 探索程式碼庫時必須在不同的 show 指令間切換
- 未帶參數的 show 指令會返回錯誤，而非提供有用的指引

## 變更內容

- 新增頂層 `show` 指令，用於顯示變更或規格，具備智慧型選擇能力
- 支援直接顯示項目：`openspec show <item>` 自動判別類型
- 未帶參數時進入互動式選擇
- 強化現有 `change show` 與 `spec show` ，支援互動選擇（向後相容）
- 保留所有既有格式選項（--json、--deltas-only、--requirements 等）

## 影響

- 新增規格：cli-show
- 需強化規格：cli-change、cli-spec（維持向後相容）
- 受影響程式碼：src/cli/index.ts、src/commands/show.ts（新增）、src/commands/spec.ts、src/commands/change.ts