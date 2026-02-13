# 移除 Diff 指令

## 問題

`openspec diff` 指令為 OpenSpec CLI 增添不必要的複雜度，原因如下：

1. **功能重複**：`openspec show` 指令已經透過結構化 JSON 輸出與 Markdown 呈現完整地展示變更內容  
2. **維護負擔**：diff 指令依賴額外的套件 (jest-diff) 且程式碼較為複雜（約227行）  
3. **價值有限**：開發者可用既有工具取得更佳的 diff 視覺化效果：  
   - 版本控管的檔案變更使用 Git diff  
   - 建議用 `show` 指令檢視結構化變更內容  
   - 可使用標準 diff 工具做檔案直接比對  
4. **與動詞-名詞規則不符**：該指令未遵循其他指令逐漸轉型的動詞優先順序  
   
## 解決方案

完全移除 `openspec diff` 指令，並引導用戶使用更合適的替代方案：

1. **檢視變更內容**：使用 `openspec show <change-name>`，提供以下功能：  
   - 使用 `--json` 旗標產生結構化 JSON 輸出  
   - Markdown 呈現人類可讀格式  
   - `--deltas-only` 僅顯示差異部分  
   - 完整規格內容視覺化  

2. **檔案差異比較**：使用標準工具：  
   - 使用 Git diff 進行版本比較  
   - 系統 diff 工具做檔案對檔案比較  
   - IDE 內建 diff 檢視器進行視覺差異比對  

## 好處

- **降低複雜度**：刪除約 227 行程式碼及 jest-diff 依賴  
- **用戶體驗更清晰**：引導用戶直接使用權威的 `show` 指令檢視變更  
- **維護工作減少**：命令少了，維護測試負擔降低  
- **對齊架構設計**：去除冗餘功能，聚焦核心 OpenSpec 工作流程  

## 實作細節

### 移除檔案
- `/src/core/diff.ts` - diff 指令完整實作碼  
- `/openspec/specs/cli-diff/spec.md` - diff 指令規格說明  

### 更新檔案
- `/src/cli/index.ts` - 移除 diff 指令註冊（第 8 行、84-96 行）  
- `/package.json` - 移除 jest-diff 依賴  
- `/README.md` - 移除 diff 指令相關文件  
- `/openspec/README.md` - 移除 diff 指令引用  
- 其他所有文件中提及 `openspec diff` 的部分  

### 使用者遷移指南

使用者目前如在用 `openspec diff` 指令建議切換為：

```bash
# 之前
openspec diff add-feature

# 之後 - 查看變更建議
openspec show add-feature

# 之後 - 僅查看差異部分
openspec show add-feature --json --deltas-only

# 之後 - 使用 git 進行檔案比較
git diff openspec/specs openspec/changes/add-feature/specs
```

## 風險

- **用戶使用習慣被打斷**：現有用戶或以此指令作為日常，可能受到影響  
  - 緩解方式：提供清楚的遷移指南及公告淘汰期間  
- **視覺 diff 失去彩色統一格式顯示**  
  - 緩解方式：建議用戶改用 git diff 或其他第三方工具查看視覺差異  

## 成功指標

- 成功移除且無破壞性依賴  
- 文件已更新符合新流程  
- 測試通過且無 diff 指令相關錯誤  
- 套件大小因移除 jest-diff 而減少