# 實作任務

## 1. 更新指令實作
- [x] 1.1 建立 `src/core/update.ts` 並新增 `UpdateCommand` 類別
- [x] 1.2 檢查 `openspec` 目錄是否存在 (使用 `FileSystemUtils.directoryExists`)
- [x] 1.3 使用 `FileSystemUtils.writeFile` 把 `readmeTemplate` 寫入 `openspec/README.md`
- [x] 1.4 使用標記與 `FileSystemUtils.updateFileWithMarkers` 及 `TemplateManager.getClaudeTemplate()` 更新 `CLAUDE.md`
- [x] 1.5 顯示 ASCII 安全的成功訊息：`Updated OpenSpec instructions`

## 2. CLI 整合
- [x] 2.1 在 `src/cli/index.ts` 註冊 `update` 指令
- [x] 2.2 新增指令描述：`Update OpenSpec instruction files`
- [x] 2.3 使用 `ora().fail(...)` 處理錯誤並返回錯誤碼 1（遺失 `openspec` 目錄、寫檔錯誤）

## 3. 測試
- [x] 3.1 驗證 `openspec/README.md` 完全被最新範本取代
- [x] 3.2 驗證 `CLAUDE.md` 的 OpenSpec 區塊更新正確，且不改動標記外的使用者內容
- [x] 3.3 驗證指令可重複執行不重複新增標記（冪等性）
- [x] 3.4 驗證缺少 `openspec` 目錄時顯示友善錯誤訊息
- [x] 3.5 驗證成功訊息能於純 ASCII 終端機正確顯示