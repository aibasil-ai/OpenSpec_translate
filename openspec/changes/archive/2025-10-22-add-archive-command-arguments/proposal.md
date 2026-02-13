# 新增歸檔指令參數

## 為什麼
`/openspec:archive` 斜線指令目前不支援參數，導致 AI 必須從對話上下文推斷要歸檔的變更，或是列出全部變更讓使用者選擇。這樣在上下文不明或存在多個變更時，容易發生錯誤提案被歸檔的安全風險。用戶期望能夠明確指定變更 ID，與 CLI 指令 `openspec archive <id>` 的行為一致。

## 變更內容
- 在 OpenCode 的歸檔斜線指令前置設定中新增 `$ARGUMENTS` 佔位符（與 proposal 指令的既有慣例相同）
- 更新歸檔指令模板步驟，當提供參數時驗證特定的變更 ID
- 備註：Codex、GitHub Copilot 和 Amazon Q 已有 `$ARGUMENTS` 支援歸檔；Claude、Cursor、Windsurf、Kilocode 則不支援參數

## 影響範圍
- 受影響的規格文件：`cli-update`（斜線指令產生邏輯）
- 受影響的程式碼：
  - `src/core/configurators/slash/opencode.ts`（於歸檔前置設定新增 `$ARGUMENTS`）
  - `src/core/templates/slash-command-templates.ts`（歸檔模板步驟新增參數驗證）
- 是否破壞相容性：否 — 此為新增功能，使指令更安全
- 使用者影響：是 — OpenCode 使用者可透過參數傳入變更 ID，格式為 `/openspec:archive <change-id>`