# 設計：Nix CI 驗證

## 背景

OpenSpec 最近新增了 Nix flake 支援，讓 Nix 使用者能安裝此工具。包括：
- `flake.nix`：使用 pnpm 取得相依性的 Nix 套件定義
- `scripts/update-flake.sh`：在釋出時自動更新版本與 hash 的自動化腳本

目前的 CI 流程中沒有驗證確保這些 Nix 權杖（artifacts）保持可用。現有 CI 工作流程（`.github/workflows/ci.yml`）在多平台（Linux、macOS、Windows）驗證 Node.js 的建置、測試與靜態檢查，但未驗證 Nix 建置。

**利害關係人**：Nix 使用者、維護者、貢獻者，需要確信 Nix 支援可用。

**限制條件**：
- 必須在 GitHub Actions Linux runner 執行
- CI 執行時間影響盡量低 (<5 分鐘增加)
- 支援使用 `act` 進行本地快速測試
- 必須與現有必須通過的檢查整合

## 目標 / 非目標

**目標**：
- 驗證每次 PR/推送時 `nix build` 能成功通過
- 驗證 `scripts/update-flake.sh` 可無錯誤執行
- 確保 Nix 支援不會默默退步
- 支援使用 `act` 進行本地測試
- 使用快取優化減少 CI 執行時間

**非目標**：
- 測試 macOS（GitHub 托管 macOS runner 較慢且較貴；Nix flake 已宣告支援 macOS）
- 為所有宣告的系統建置（x86_64-linux、aarch64-linux、x86_64-darwin、aarch64-darwin）— 聚焦最常用的平台
- 驗證 Nix flake 品質/樣式（如 nixpkgs-fmt 等）— 需時可後續加入
- 透過 Nix build 執行 OpenSpec 全套測試 — 現有 CI 已涵蓋

## 決策

### 決策 1：採用 DeterminateSystems 的 nix-installer-action

**做什麼**：使用 `determinatesystems/nix-installer-action` 於 CI 中安裝 Nix。

**原因**：
- 由 Nix 專家 Determinate Systems 官方維護的 GitHub Action
- 自動處理 GitHub Actions 環境特殊性
- 包含自動快取設定
- 比直接 curl | sh 安裝更可靠
- 更友善的錯誤訊息與診斷

**考慮的替代方案**：
- 官方 Nix 安裝器 (`curl -L https://nixos.org/nix/install | sh`)：可用但需要手動配置 flakes、快取與 CI 環境
- `cachix/install-nix-action`：流行替代方案，但 determinatesystems 更積極維護且 GHA 整合更佳

### 決策 2：使用 Magic Nix Cache 提升效能

**做什麼**：採用 `determinatesystems/magic-nix-cache-action` 進行自動二進位快取。

**原因**：
- 零設定的 Nix store 快取
- 大幅縮短 CI 時間（從約 5 分鐘降至約 1-2 分鐘）
- 公開倉庫免費
- 自動處理快取鍵

**考慮的替代方案**：
- 手動用 GitHub Actions Cache 快取 Nix store：較複雜，須手動管理快取鍵
- Cachix：優秀工具，但需要帳號與 Token 管理
- 不使用快取：可接受，但開發體驗較差

### 決策 3：分離 Nix 驗證工作

**做什麼**：在 `.github/workflows/ci.yml` 建立獨立的 `nix-validate` 工作，與其他工作平行執行。

**原因**：
- 保持 Nix 驗證與 Node.js 驗證獨立
- 能平行執行，提速 CI
- Nix 特定問題易於除錯
- 可獨立標記為必須檢查

**考慮的替代方案**：
- 將 Nix 步驟加入現有工作：讓 Node.js 和 Nix 驗證耦合，更難維護
- 分離成新的 workflow：對單一工作過度設計，管理必須檢查較困難

### 決策 4：透過執行腳本驗證 update 脚本

**做什麼**：在 CI 驗證中執行 `scripts/update-flake.sh`。

**原因**：
- 確保腳本未因 `package.json` 格式、`nix build` 輸出或相依性變動而故障
- 測試使用者釋出時將經歷的完整工作流程
- 能提早發現錯誤

**實作方案**：
- 以不改變 Git 狀態（或執行後還原）的方式執行腳本
- 驗證腳本返回碼為 0
- 可選：執行後檢查 `flake.nix` 是否包含預期模式

**考慮的替代方案**：
- 模擬或 dry-run 模式：需要大量修改腳本
- 跳過驗證：風險大，腳本錯誤直到釋出才被發現
- 僅於釋出分支執行：無法及早發現開發中問題

### 決策 5：於 pull_request 及 main 分支 push 執行

**做什麼**：設定 Nix 驗證工作於以下事件觸發：
- `pull_request`（任何對 main 的 PR）
- `push`（直接推送到 main）
- `workflow_dispatch`（手動觸發測試）

**原因**：
- 確保合併前驗證問題（pull_request）
- 主分支持續健康（push）
- 允許手動測試不須 PR（workflow_dispatch）

### 決策 6：支援 act 進行本地測試

**做什麼**：確保 workflow 與本地 CI 工具 `act` 相容。

**原因**：
- 加速 CI 變更的迭代速度
- 允許無需推送至 GitHub 即可測試
- 降低 CI 除錯時的提交噪聲

**需求**：
- 使用 GitHub Actions 標準語法
- 記錄 act 相關設定需求
- 測試在 act 的 Docker 容器中能成功安裝 Nix

**限制**：
- act 可能無法完美模擬 GitHub runner，驗證上接近即可

## 風險 / 取捨

### 風險：CI 執行時間增加

**影響**：增加每次 CI 執行約 2-5 分鐘。

**緩解措施**：
- Nix 工作與其他工作平行，不阻塞流程
- 使用 magic-nix-cache 快取，後續執行時間降至 1-2 分鐘
- 設定適當逾時（最多 10 分鐘）

**接受度**：防止 Nix 回歸的效益高於時間成本。

### 風險：CI 中 Nix 安裝失敗

**影響**：短暫性 Nix 安裝失敗會阻礙 PR 合併。

**緩解措施**：
- 使用 determinatesystems action，具重試邏輯
- 監控間歇性失敗，必要時調整
- 撰寫除錯手冊

**接受度**：Nix 安裝於 GHA 一般穩定，風險低。

### 風險：更新腳本改變 Git 狀態

**影響**：執行 `update-flake.sh` 可能更新 `flake.nix`，若 CI 檢驗 Git 狀態會導致失敗。

**緩解措施**：
- 執行後立即還原 `flake.nix`（`git checkout -- flake.nix`）
- 或接受 CI 中暫存狀態為未提交（不影響建置驗證）

**接受度**：腳本驗證重要，須妥善處理此點。

### 風險：act 相容性問題

**影響**：workflow 可能於 act 中不完美運作，因為 Docker 環境差異。

**緩解措施**：
- 文件化已知限制
- 以 GitHub Actions 為主要目標
- act 僅做為輔助本地測試

**接受度**：act 支援為加分選項，非必須。

## 遷移計畫

### 階段 1：新增 Nix 驗證工作（非必須）

1. 新增 `nix-validate` 工作於 `.github/workflows/ci.yml`
2. 設定與現有工作平行執行
3. 初期不標為必須檢查
4. 監控約 1 週以確認穩定性

### 階段 2：設為必須檢查

1. 驗證穩定後加入必須檢查列表
2. 更新 GitHub 分支保護規則
3. 撰寫於 CONTRIBUTING.md 或 README 中

### 回滾計畫

若 Nix 驗證導致問題：
1. 立即移除必須檢查設定（GitHub 設定）
2. 註解或刪除驗證工作（永久停用）
3. 調查修復問題
4. 按階段計劃重新啟用

## 未解問題

- **問**：是否每次 CI 都測試 update-flake.sh，或僅在 package.json、pnpm-lock.yaml 變動時？
  - **答**：為簡易起見每次都測試。腳本執行快（<30秒），且檢測回歸十分重要。

- **問**：是否也要在 macOS 執行驗證？
  - **答**：初期不執行。Linux 驗證已足夠，macOS Runner 較慢且較貴。如有使用者回報 macOS 特有問題，後續再加入。

- **問**：是否應透過 Nix build 跑完整 OpenSpec 測試？
  - **答**：不需要。Nix build 本身已包含 `pnpm test`，現有 CI 亦全面覆蓋測試，Nix 驗證聚焦建置成功。

- **問**：Nix 驗證工作應設定多長逾時？
  - **答**：建議 10 分鐘起跳。快取狀況下預期 1-3 分鐘完成，無快取（首次執行）預估 5-7 分鐘。