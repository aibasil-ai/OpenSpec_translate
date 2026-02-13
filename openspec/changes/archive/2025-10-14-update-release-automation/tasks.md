## 1. 釋出工作流程自動化
- [x] 1.1 新增 `.github/workflows/release.yml`，該檔案在推送至 `main` 分支時執行，設置 pnpm 與 Node 20，安裝相依套件，並調用 `changesets/action@v1`，帶入參數 `publish: pnpm run release`。
- [x] 1.2 設定此 action 以 `createGithubReleases: true`，並記錄所需的密鑰（`NPM_TOKEN`，預設 `GITHUB_TOKEN`）以及建議的併發保護措施。
- [x] 1.3 使用 `act` 或模擬推送測試此工作流程，確認當存在 changesets 時 Action 能自動開啟釋出 PR，且在釋出 PR 合併後能成功發佈。

## 2. 套件發佈腳本
- [x] 2.1 在 `package.json` 中新增一個 `release` 指令，用以建置專案並透過 pnpm 執行 `changeset publish`。
- [x] 2.2 確保該指令尊重現有的 `prepare` / `prepublishOnly` hook，避免重複建置，並在需要時更新文件或腳本以配合調整。

## 3. 文件及恢復步驟
- [x] 3.1 更新維護者文件（例如 README 或 `/docs`），詳述端對端的自動釋出流程，明確移除不再需要的手動標籤/釋出步驟，並說明 changesets 如何驅動釋出 PR。
- [x] 3.2 記錄發佈失敗時的備援步驟（重新執行工作流程、手動發佈）以及當無待處理 changesets 時需截發布熱修的流程。