## 為什麼
目前的流程要求維護者手動合併 Changesets PR、切標籤以及草擬 GitHub 發行版本。npm 發佈則在 GitHub 發行版本發布後由現有工作流程執行。這些人工介入的步驟（版本控制、標籤、發行說明）會讓流程變慢，也會有 npm、標籤與變更記錄內容不同步的風險。

## 變更內容
- 在推送到 `main` 分支時，使用單一的 `changesets/action`，用來開啟／更新版本 PR，或者在發布 PR 合併時，自動使用儲存庫密鑰執行我們的發佈命令。
- 新增一個 `release` 指令，可先建置後執行 `changeset publish`，讓 action 負責版本升級、變更記錄提交、npm 發佈和 GitHub 發行版本的整個流程。
- 啟用 `createGithubReleases: true`，讓 GitHub 發行版本在發佈後能根據 changeset 資料立即建立。
- 文件說明自動化流程、所需的密鑰、安全機制及復原步驟（回滾、緊急修補）。

## 兩階段部署（兩個 PR）
1) 階段一 — 乾跑（不發佈）
   - 更新現有的 `release-prepare.yml`，串接 `changesets/action`，並設定 `createGithubReleases: true`，發佈命令設成空操作（例如：`echo 'dry run'`）。
   - 保留 `.github/workflows/release-publish.yml` 不變，避免在驗證版本 PR 行為和權限正確期間，發布流程產生變動。
   - 新增儲存庫防護條件（`if: github.repository == 'Fission-AI/OpenSpec'`）和併發群組以保險起見。

2) 階段二 — 啟用發佈並合併工作流程
   - 在 `package.json` 新增 `"release": "pnpm run build && pnpm exec changeset publish"`。
   - 調整 `release-prepare.yml` 使用 `with: publish: pnpm run release`，並設定環境變數 `NPM_TOKEN: \${{ secrets.NPM_TOKEN }}`，同時保留預設的 `GITHUB_TOKEN`。
   - 移除 `.github/workflows/release-publish.yml`，避免重複發佈。發佈現在改在版本 PR 合併後執行。

## 安全機制
- 併發控制：在工作流程中設定 `concurrency: { group: release-\${{ github.ref }}, cancel-in-progress: false }`，使發佈作業串行執行。
- 儲存庫及分支限制：只在上游 `main` 分支執行發佈邏輯（`if: github.repository == 'Fission-AI/OpenSpec' && github.ref == 'refs/heads/main'`）。
- 權限設定：確保有 `contents: write` 和 `pull-requests: write` 權限以開啟及更新版本 PR；`packages: read` 權限為選用。

## 回滾與緊急修補
- 回滾：還原發行 PR 合併（同時還原版本升級與變更記錄）；若已建立標籤或 GitHub 發行版本，請刪除對應標籤與發行版本；必要時執行 npm 版號除役（例如：`npm deprecate @fission-ai/openspec@x.y.z 'reason'`）。
- 緊急修補（無待處理的 changesets）：為修補新增 changeset 並合併發佈 PR；緊急情況下可手動升級發佈，但須以後續 changeset 版本同步校正。

## 所需密鑰
- 具備 `@fission-ai` scope 發佈權限的 `NPM_TOKEN`。
- 預設提供由 GitHub 的 `GITHUB_TOKEN`，用於開啟／更新版本 PR 與創建 GitHub 發行版本。

## 維護者流程變更說明
| 步驟 | 現行流程 | 未來流程 |
| --- | --- | --- |
| 準備發行 | 合併 changeset PR，手動草擬發行說明和標籤 | 合併發行 PR；action 自動更新版本及變更記錄 |
| npm 發佈套件 | GitHub 發行版本發布後自動執行 | 由 action 呼叫 `changeset publish` 自動完成 |
| GitHub 發行版本 | 手動草擬並與變更記錄同步 | 由 action 依據 changeset 資料自動建立 |
| 文件／流程 | 手動標籤及發布步驟說明 | 文件描述自動化流程與回復及修補方式 |

## 影響範圍
- 自動化：重用 `.github/workflows/release-prepare.yml`（階段 1 為乾跑，階段 2 為發佈），並於階段 2 移除 `.github/workflows/release-publish.yml`。
- 套件設定：在 `package.json` 新增 `release` 指令。
- 文件：更新 README 或 `/docs` 說明自動化流程、密鑰、安全機制和回復步驟。

## 驗收標準
- 階段 1：推送到 `main` 會開啟／更新版本 PR；合併時，action 的發佈步驟為空操作；不會執行 npm 發佈；日誌確認行為正確；GitHub 發行建立功能已串接但未觸發（因無實際發佈）。
- 階段 2：推送到 `main` 從 action 執行 `pnpm run release`；npm 套件成功發佈；GitHub 發行版本自動建立；`.github/workflows/release-publish.yml` 被移除；不會重複發佈。