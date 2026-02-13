# 實作任務

## 1. 更新 OpenCode 配置器
- [x] 1.1 在 OpenCode 檔案前置資料中新增 `$ARGUMENTS` 佔位符（符合提案模式）
- [x] 1.2 格式化為 `<ChangeId>\n  $ARGUMENTS\n</ChangeId>` 或類似結構以利辨識
- [x] 1.3 確保 `updateExisting` 會重寫檔案前置資料/內容，使 `$ARGUMENTS` 在執行 `openspec update` 後仍保留

## 2. 更新斜線指令範本
- [x] 2.1 修改封存步驟，當透過 `$ARGUMENTS` 提供變更 ID 時進行驗證
- [x] 2.2 保持向下相容性—若未提供參數，允許從上下文推斷
- [x] 2.3 新增步驟，在封存前利用 `openspec list` 驗證變更 ID 是否存在

## 3. 更新文件
- [x] 3.1 更新 AGENTS.md 中封存範例，展示參數用法
- [x] 3.2 記錄 OpenCode 現支援 `/openspec:archive <change-id>` 指令