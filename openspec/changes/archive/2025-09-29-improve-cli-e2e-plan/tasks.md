## 1. 階段 1 – 穩定本地 Spawn 覆蓋範圍
- [x] 1.1 新增 `test/helpers/run-cli.ts`，確保建置執行一次且以非 TTY 預設設定執行 `node dist/cli/index.js`；並更新 `vitest.setup.ts` 以重複使用共用的建置步驟。
- [x] 1.2 使用最小的測試夾具集（`tmp-init` 或複製）為 `test/cli-e2e` 進行初始化，涵蓋 help/version、一個順利通過的 `validate`，以及透過新助手進行具代表性的錯誤流程。
- [x] 1.3 將現有最有價值的 CLI 執行測試（例如 validate）轉移到 `runCLI`，並於本提案中總結階段 1 的覆蓋範圍，作為下一階段的基礎。

## 2. 階段 2 – 擴展跨 Shell 驗證
- [x] 2.1 在 spawn 測試套件中測試兩個進入點（`node dist/cli/index.js` 與 `bin/openspec.js`），並新增 shell/作業系統環境診斷資訊。
- [x] 2.2 擴展 GitHub Actions，在 Linux/macOS 上的 bash 工作以及 Windows 上的 `pwsh` 工作中執行 spawn 測試套件；捕捉 shell/作業系統診斷資訊，並記錄後續針對其他 shell 的追蹤事項。