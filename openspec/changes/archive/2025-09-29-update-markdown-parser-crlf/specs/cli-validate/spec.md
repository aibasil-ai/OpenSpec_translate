## 新增需求
### 需求：解析器應能處理跨平台的行結尾
Markdown 解析器應能正確識別章節，無論行結尾格式為 LF、CRLF 或 CR。

#### 情境：使用 CRLF 行結尾解析所需章節
- **給定** 一份以 CRLF 行結尾儲存的變更提案 markdown
- **且** 文件中包含 `## Why` 與 `## What Changes`
- **當** 執行 `openspec validate <change-id>`
- **則** 驗證應能識別這些章節，且不應產生解析錯誤