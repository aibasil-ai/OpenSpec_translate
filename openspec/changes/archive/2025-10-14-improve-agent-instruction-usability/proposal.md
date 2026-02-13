## 為什麼
代理人因為必要的 Markdown 範本與格式規則被埋藏在文件中段，導致建議書格式容易出錯。重新組織 `openspec/AGENTS.md`，加入顯眼的快速參考和內嵌範例，將幫助助理無需猜測地遵循流程。

## 變更內容
- 重新結構 `openspec/AGENTS.md`，將檔案格式與架構範本置於頂層快速參考區，置於工作流程文字說明之前。
- 在工作流程步驟中，同步嵌入可複製/貼上的 `proposal.md`、`tasks.md`、`design.md` 與規範差異(spec delta)範本，以及內聯範例。
- 新增預先驗證檢查清單，強調執行 `openspec validate` 前最常見的格式錯誤。
- 內容劃分為初學者與進階章節，分階段釋放複雜度，同時保持進階指導可讀。

## 影響範圍
- 受影響的規範： `specs/docs-agent-instructions`
- 受影響的程式碼： `openspec/AGENTS.md`、`docs/`