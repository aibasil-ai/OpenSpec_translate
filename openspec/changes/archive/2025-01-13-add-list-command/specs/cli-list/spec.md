# List 指令規格

## 目的

`openspec list` 指令應該提供開發者快速瀏覽專案中所有活動修改的概覽，顯示其名稱與任務完成狀態。

## 行為

### 指令執行

當執行 `openspec list`  
則掃描 `openspec/changes/` 目錄下的修改目錄  
並排除 `archive/` 子目錄於結果之外  
且解析每個修改內的 `tasks.md` 文件以計算任務完成情況

### 任務計算

當解析 `tasks.md` 文件時  
則計算符合以下模式的任務數量：  
- 已完成：包含 `- [x]` 的行  
- 未完成：包含 `- [ ]` 的行  
並計算任務總數為完成數與未完成數之和

### 輸出格式

當顯示列表時  
應呈現表格欄位：  
- 修改名稱（目錄名稱）  
- 任務進度（例如 "3/5 tasks" 或 "✓ Complete"）  
- 狀態指示器：  
  - 對於完全完成的修改（所有任務完成），顯示 `✓`  
  - 部分完成則顯示完成比例分數

範例輸出：  
```
Changes:
  add-auth-feature     3/5 tasks
  update-api-docs      ✓ Complete
  fix-validation       0/2 tasks
  add-list-command     1/4 tasks
```

### 空狀態

當沒有任何活動修改存在（只有 archive/ 或 changes/ 目錄為空）  
則顯示訊息：「No active changes found.」

### 錯誤處理

若某修改目錄缺少 `tasks.md` 文件  
則以「No tasks」狀態顯示該修改

若 `openspec/changes/` 目錄不存在  
則顯示錯誤：「No OpenSpec changes directory found. Run 'openspec init' first.」  
並以代碼 1 結束程序

### 排序

為保持一致性，修改應依照名稱字母排序呈現。

## 為什麼

開發者需要快速方式來：  
- 查看正在進行的修改  
- 識別哪些修改已準備好歸檔  
- 了解專案整體演進狀況  
- 不需開啟多個檔案即可掌握全局

此指令以最少的操作即帶來清晰簡潔的可視化，符合 OpenSpec 簡潔明瞭的設計理念。