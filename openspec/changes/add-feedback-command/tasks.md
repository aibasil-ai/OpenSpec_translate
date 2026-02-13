## 1. 反饋命令

- [x] 1.1 建立 `src/commands/feedback.ts` 並實作指令
- [x] 1.2 使用適合平台的命令（Unix/macOS 用 `which`，Windows 用 `where`）檢查 `gh` CLI 是否可用
- [x] 1.3 以 `gh auth status` 檢查 GitHub 授權狀態
- [x] 1.4 使用 `execFileSync` 執行 `gh issue create`，並用格式化的標題與內容避免 shell 注入
- [x] 1.5 顯示 `gh` CLI 回傳的議題網址
- [x] 1.6 在 `src/cli/index.ts` 註冊 `feedback <message>` 指令
- [x] 1.7 確保跨平台相容性（macOS、Linux、Windows）

## 2. Shell 補全

- [x] 2.1 將 `feedback` 指令加入指令註冊表
- [x] 2.2 重新生成所有 shell 的補全腳本

## 3. 反饋技能

- [x] 3.1 在 `skill-templates.ts` 建立反饋技能範本
- [x] 3.2 文件記錄上下文收集流程
- [x] 3.3 文件記錄匿名化規則
- [x] 3.4 文件記錄使用者確認流程

## 4. 測試

- [x] 4.1 為反饋指令新增單元測試（模擬 `gh` 子程序呼叫）
- [x] 4.2 新增完整反饋流程的整合測試（模擬 `gh` CLI）
- [x] 4.3 測試缺少 `gh` CLI 的錯誤處理
- [x] 4.4 測試未驗證 `gh` 會話的錯誤處理
- [x] 4.5 測試跨平台 `gh` CLI 偵測（驗證 Unix 用 `which`，Windows 用 `where`）
- [x] 4.6 測試平台元資料是否包含 Windows (win32) 正確值