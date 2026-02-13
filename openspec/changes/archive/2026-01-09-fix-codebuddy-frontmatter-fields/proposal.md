## 為什麼

CodeBuddy 斜線指令配置器目前使用的 frontmatter 欄位與其他工具不一致。它使用 `category` 和 `tags` 欄位（類似 Crush），但應該使用 `argument-hint` 欄位（如 Factory、Auggie 和 Codex）以達到更好的一致性。此外，`proposal` 指令完全缺少 frontmatter 欄位。經過檢視 CodeBuddy 官方文件後，正確格式應該使用 `description` 和 `argument-hint` 欄位，且 `argument-hint` 參數格式應為中括號。

## 變更內容

- 將 CodeBuddy frontmatter 中的 `category` 和 `tags` 欄位替換為 `argument-hint` 欄位
- 為 `proposal` 指令新增遺漏的 frontmatter 欄位
- 使用正確的中括號格式表示 `argument-hint` 參數（例如 `[change-id]`）
- 確保與 CodeBuddy 官方文件保持一致

## 影響範圍

- 影響規格：cli-init、cli-update
- 影響程式碼：`src/core/configurators/slash/codebuddy.ts`
- CodeBuddy 使用者將會在斜線指令中看到正確格式的參數提示