## 新增需求
### 需求：Parser 必須接受 CRLF 變更提案
Parser 必須接受 CRLF 變更提案且不需手動編輯。

#### 情境：驗證 CRLF 變更
- **假設** 一個變更提案以 CRLF 換行符儲存
- **當** 開發者在該提案上執行 openspec validate
- **則** 驗證成功且不產生章節錯誤