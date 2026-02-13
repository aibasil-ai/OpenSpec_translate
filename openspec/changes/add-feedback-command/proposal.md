## 為什麼

使用者與代理人需要一個簡單的方法，能直接從 CLI 提交對 OpenSpec 的回饋。目前尚無能收集使用者回饋、功能請求或錯誤回報，並能進行後續對話的機制。使用 GitHub Issues 讓我們能追蹤回饋、透過 GitHub 認證防止垃圾訊息，並能主動聯繫使用者。

## 變更內容

- 新增 `openspec feedback <message>` CLI 指令
- 利用 `gh` CLI 進行 GitHub 認證與議題建立
- 新增 `/feedback` 技能，提供代理人輔助回饋及上下文增強
- 確保跨平台相容（macOS、Linux、Windows）

## 影響範圍

- 受影響規格：新增 `cli-feedback` 功能
- 受影響程式碼：
  - `src/cli/index.ts` - 註冊 feedback 指令
  - `src/commands/feedback.ts` - 使用 `gh` CLI 的指令實作
  - `src/core/templates/skill-templates.ts` - Feedback 技能範本
  - `src/core/completions/command-registry.ts` - Shell 補全
- 外部相依：需要安裝並完成認證的 `gh` CLI