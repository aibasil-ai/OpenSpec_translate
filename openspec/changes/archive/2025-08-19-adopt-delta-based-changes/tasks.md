# 實作任務

## 1. 更新規範
- [x] 1.1 使用差異(delta)方式更新 openspec-conventions 規範
- [x] 1.2 新增以標題為基礎的需求識別
- [x] 1.3 定義 ADDED/MODIFIED/REMOVED/RENAMED 區段
- [x] 1.4 文件化標準輸出符號（+ ~ - →）
- [x] 1.5 使用差異(delta)方式更新 openspec/README.md
- [x] 1.6 更新範例以使用 delta 格式

## 2. 更新 Diff 指令
- [ ] 2.1 使用需求層級比較方式更新 cli-diff 規範
- [ ] 2.2 解析規範為需求層級結構
- [ ] 2.3 套用 delta 以產生未來狀態
- [ ] 2.4 實作並排比較視圖（僅顯示變更）
- [ ] 2.5 新增需求層級比較測試
- [ ] 2.6 新增並排視圖格式測試

## 3. 更新 Archive 指令
- [x] 3.1 使用 delta 處理行為更新 cli-archive 規範
- [x] 3.2 實作需求區塊提取器，精確保持標題（`### Requirement: [名稱]`）並包含完整內容（含場景）
- [x] 3.3 實作標題正規化匹配（僅 trim，區分大小寫）
- [x] 3.4 解析 delta 區段 (ADDED/MODIFIED/REMOVED/RENAMED)
- [x] 3.5 目標規範不存在時建立新規範
  - [x] 3.5.1 自動產生最小骨架：`# [規範名稱] Specification`、`## Purpose` 預留區、`## Requirements`
  - [x] 3.5.2 非存在規範僅允許 ADDED 操作；若有 MODIFIED/REMOVED/RENAMED 則中止
- [x] 3.6 按次序套用變更：RENAMED → REMOVED → MODIFIED → ADDED
- [x] 3.7 驗證與衝突檢查
  - [x] 3.7.1 MODIFIED/REMOVED 需求（經過重新命名映射後）必須存在
  - [x] 3.7.2 ADDED 需求在（重新命名後）不得已存在
  - [x] 3.7.3 RENAMED FROM 標題必須存在；TO 標題不得存在（含與 ADDED 衝突）
  - [x] 3.7.4 所有操作後規範中不得有重複標題
  - [x] 3.7.5 檢測跨區段衝突（如同一需求出現在 MODIFIED 與 REMOVED）
  - [x] 3.7.6 若存在重新命名，MODIFIED 需參照新標題
- [x] 3.8 原子性更新
  - [x] 3.8.1 先驗證所有 delta；於記憶體中分別暫存更新結果
  - [x] 3.8.2 每個規範單次寫檔；任一驗證失敗即中止整體操作（不做部分寫入）
- [x] 3.9 輸出與錯誤訊息
  - [x] 3.9.1 每規範作業量顯示符號：`+` 已新增，`~` 已修改，`-` 已移除，`→` 已重新命名
  - [x] 3.9.2 可選擇性顯示所有規範總計摘要行
  - [x] 3.9.3 標準錯誤訊息格式：`[spec] [operation] failed for header "### Requirement: X" — reason`；失敗時結尾顯示 `Aborted. No files were changed.`
- [x] 3.10 等幂行為（v1）：遇前置條件失敗（例如 ADDED 已存在）則中止，不實作無變動檢測
- [x] 3.11 測試
  - [x] 3.11.1 標題正規化行為（僅 trim）匹配測試
  - [x] 3.11.2 套用順序正確性測試（RENAMED → REMOVED → MODIFIED → ADDED）
  - [x] 3.11.3 驗證邊界情況測試（缺標題、重複、重新命名衝突、衝突區段）
  - [x] 3.11.4 重新命名與修改交互作用（MODIFIED 使用新標題）
  - [x] 3.11.5 透過骨架建立新規範測試
  - [x] 3.11.6 多規範混合操作，驗證與寫入彼此獨立測試

## 備註
- Archive 指令為重要關鍵路徑—必須穩定可靠運作
- 所有新變更皆須以 delta 格式呈現
- 標題正規化：normalize(header) = trim(header)
- Diff 指令僅顯示改變的需求並以並排方式比較