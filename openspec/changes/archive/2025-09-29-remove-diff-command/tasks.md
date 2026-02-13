# 移除 Diff 指令 - 任務清單

## 1. 移除核心實作
- [x] 刪除 `/src/core/diff.ts`
- [x] 從 `/src/cli/index.ts` 移除 DiffCommand 的引入
- [x] 從 CLI 中移除 diff 指令的註冊

## 2. 移除規格文件
- [x] 刪除 `/openspec/specs/cli-diff/spec.md`
- [x] 如有需要，將規格文件存檔作為歷史參考

## 3. 更新依賴
- [x] 從 package.json 依賴中移除 jest-diff
- [x] 執行 pnpm install 更新鎖檔

## 4. 更新文件
- [x] 更新主要 README.md，移除 diff 指令相關內容
- [x] 更新 openspec/README.md，將 diff 指令從指令列表移除
- [x] 若 CLAUDE.md 範本提及 diff 指令，則做相應修改
- [x] 更新任何使用 diff 指令的示例工作流程

## 5. 更新相關檔案
- [x] 搜尋並更新所有剩餘的「openspec diff」相關引用，包括：
  - 範本檔案
  - 測試檔案（如果存在 diff 指令的測試）
  - 存檔文件
  - 變更提案文件

## 7. 測試
- [x] 確保移除後所有測試均通過
- [x] 驗證 CLI 幫助文字不再顯示 diff 指令
- [x] 測試 show 指令能提供相應的替代功能

## 8. 替代工作流程文件化
- [x] 說明如何使用 `openspec show` 來檢視變更
- [x] 說明如何使用 git diff 進行檔案比較
- [x] 在幫助文檔或文件中新增遷移指南