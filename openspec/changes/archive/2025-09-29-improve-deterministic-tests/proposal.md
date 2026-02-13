# 更改：改善測試決定性（與 Repo 狀態隔離）

## 問題

部分單元測試（如 ChangeCommand.show/validate）透過 `process.cwd()` 和 `openspec/changes` 讀取即時的倉庫狀態。這會造成測試結果依賴實際存在的目錄，及 `fs.readdir` 返回的順序不同，導致跨環境成功/失敗不穩定。

觀察到的症狀：
- 測試偶爾選到部分或無關的變更資料夾。
- 當撿到錯置的變更目錄時，常見 `proposal.md` 缺失錯誤。
- 環境/沙箱差異會影響 `readdir` 順序及工作行為。

## 目標

- 使測試具決定性且封閉性良好。
- 移除對真實倉庫內容及目錄排序的依賴。
- 保持終端用戶的執行行為不變。

## 非目標

- 引入重型框架或複雜測試框架。
- 重新設計 CLI 行為或更改用戶預設路徑。

## 方法

1) 測試本地夾具根目錄
- 每個觸及檔案系統搜尋的測試套件，建立暫存目錄：
  - `openspec/changes/sample-change/proposal.md`
  - `openspec/changes/sample-change/specs/sample/spec.md`
- `beforeAll`：執行 `process.chdir(tmpRoot)`；`afterAll`：還原原本的 cwd。
- 使用固定 `changeName = 'sample-change'`；移除對 `readdir` 順序的依賴。

2) 選用的輕量 DI（僅需時）
- 允許 `ChangeCommand`（及類似結構）在建構時接受可選的 `root` 路徑參數（預設為 `process.cwd()`），用於路徑解析。
- 測試明確傳入暫存根目錄；生產程式碼維持不變。

3) 強化搜尋輔助函式（安全增強）
- 更新 `getActiveChangeIds()` / `getActiveChanges()` 僅包含有 `proposal.md`（可加選至少一個 `specs/*/spec.md`）的資料夾。
- 避免不完整或錯置的變更資料夾被誤判為有效。

## 理由

- 小而聚焦的更改，消除測試不穩定而不影響用戶工作流程。
- 暫存夾具為廣泛使用且快速的測試方案。
- 可選建構參數提供最低限度 DI，避免全域 stub，維持程式碼簡潔。

## 風險與緩解

- 風險：測試忘記還原 `process.cwd()`。
  - 緩解：新增 `afterAll` 強制還原 cwd；在有改動的測試中 `afterEach` 中重置 `process.exitCode`。
- 風險：DI root 使用錯誤導致行為分歧。
  - 緩解：預設為 `process.cwd()`，僅由測試傳入自訂路徑。

## 驗收準則

- 之前依賴 repo 狀態的測試：
  - 建立並使用暫存夾具根目錄。
  - 執行時不讀取真實的 `openspec/changes`。
  - 不受目錄排序或錯置資料夾影響，一致通過。
- 對終端用戶 CLI 行為無影響（路徑預設仍為 cwd）。

## 發布計畫

- 第 1 階段：將使用 `ChangeCommand.show/validate` 的測試套件轉換為隔離夾具；本地與 CI 確認穩定。
- 第 2 階段：將同樣模式應用至剩餘涉及檔案搜尋的測試（`list`、`show`、`validate`、`diff`）。
- 第 3 階段（選擇性）：若第 1 階段不足，再引入建構參數 `root` 及搜尋強化。