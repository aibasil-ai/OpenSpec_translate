## 為什麼
最近針對 `openspec` 指令的跨 shell 回歸測試發現，現有的單元／整合測試並未涵蓋封裝後的 CLI 或 shell 特定行為。先前嘗試使用 Vitest 的 spawn 測試因為將 e2e 覆蓋與 `pnpm pack` 安裝綁定，導致在受限網路環境下安裝失敗而停滯。吸取這些經驗後，我們現在需要一個被核准、用於重整工作的計畫。

## 變更內容
- 採用階段性策略，先以輕量化的測試夾具和共用的 `runCLI` 輔助函式，穩定直接 spawn 執行建置好的 CLI (`node dist/cli/index.js`) 的測試。
- Spawn 測試架構穩定後擴大覆蓋範圍，初期測試矩陣聚焦於 Linux/macOS 的 bash 任務及 Windows 的 `pwsh`，同時測試直接呼叫 `node dist/cli/index.js` 和 bin shim，使用非 TTY 預設並捕捉診斷輸出。
- 將封包／安裝驗證視為可選的 CI 防護措施：當執行環境具備存取 registry 權限時，執行簡單的 pnpm pack → install → 煙霧測試流程；否則視為超出範圍並完成剩餘的硬化事項。
- 完成剩下跨 shell 的硬化項目：確保 `.gitattributes` 涵蓋封裝資源、CI 階段強制設定 CLI shim 可執行權限、完成尚未處理的 SIGINT 改善。

## 影響
- 測試：新增 `test/cli-e2e` spawn 測試套件，建立共享的 `runCLI` 輔助函式，並根據需要調整 `vitest.setup.ts`。
- 工具鏈：更新 GitHub Actions 工作流程，包含上述輕量化矩陣，並於可用網路環境中（選擇性）新增封包安裝檢查。
- 文件：在本計畫書內（或相關規格中）標註階段進度及任何限制，確保未來階段有明確上下文。

### 第一階段狀態
- 共享的 `test/helpers/run-cli.ts` 確保 CLI 封包於 spawn 執行前存在，並強制每次執行使用非 TTY 預設。
- 新增 `test/cli-e2e/basic.test.ts`，涵蓋 `--help`、`--version`、成功執行 `validate --all --json`，以及對於未知項目的錯誤路徑，並使用 `tmp-init` 測試夾具副本。
- 原有頂層 `validate` 執行測試改用 `runCLI`，避免手動使用 `execSync`，同時保持其測試夾具撰寫方式。
- CI 矩陣基礎架構已就緒（Linux/macOS 使用 bash，Windows 使用 pwsh），確保 spawn 測試套件能在支援的 shell 上以相同方式執行輔助函式。