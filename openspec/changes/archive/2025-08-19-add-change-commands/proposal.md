# 變更：新增具有 JSON 輸出功能的變更指令

## 為什麼

OpenSpec 的變更提案目前只能以 Markdown 檔案檢視，造成與規格一樣的程式化存取限制。此外，現有的 `openspec list` 指令僅列出變更，與新版資源導向的指令架構不一致。

## 有哪些變更

- **cli-change：** 新增管理變更提案的指令，包含 `show`、`list` 與 `validate` 子指令
- **cli-list：** 為舊版 list 指令新增停用通知，引導使用者改用新的變更列表指令

## 影響範圍

- **受影響規格**：cli-list（修改以新增停用通知）
- **受影響程式碼**：
  - src/cli/index.ts（註冊新指令）
  - src/core/list.ts（新增停用通知）