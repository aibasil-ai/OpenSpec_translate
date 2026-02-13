# ci-nix-validation 規範

## 目的

在 CI 中驗證 Nix flake 建置與維護腳本，以確保 Nix 使用者能可靠地安裝並使用 OpenSpec。透過測試每個 pull request 及 push 到 main 的建置與 update-flake.sh 腳本，防止 Nix 支援功能的回歸。

## 要求

### 要求：Nix Flake 建置驗證

CI 系統應在每次 pull request 及 push 到 main 時驗證 Nix flake 成功建置。

#### 情境：成功建置 flake

- **當** 有 pull request 或 push 到 main
- **則** CI 應執行 `nix build`，並確認完成且退出碼為 0
- **且** 建置輸出應包含 openspec 執行檔

#### 情境：flake 建置失敗

- **當** Nix flake 配置出錯
- **則** CI 任務應失敗並回傳非零退出碼
- **且** CI 應阻止該 pull request 合併

#### 情境：多平台支援檢查

- **當** flake 宣告支援多個系統
- **則** CI 應驗證至少在 Linux（x86_64-linux）上能成功建置該 flake

### 要求：更新腳本驗證

CI 系統應驗證 update-flake.sh 腳本能成功執行並產生有效輸出。

#### 情境：更新腳本執行

- **當** CI 執行更新腳本驗證
- **則** 腳本應無錯誤地執行完成
- **且** 腳本應正確讀取 package.json 的版本號
- **且** 腳本應驗證 flake.nix 使用來自 package.json 的動態版本

#### 情境：使用模擬雜湊值的更新腳本

- **當** 在 CI 驗證更新腳本
- **則** 腳本應能偵測並擷取正確的 pnpm 依賴雜湊值
- **且** flake.nix 應更新為有效的 sha256 雜湊值

### 要求：CI 任務整合

Nix 驗證任務應整合進現有 GitHub Actions 工作流程，並作為合併的必要條件。

#### 情境：PR 合併條件

- **當** 建立 pull request
- **則** Nix 驗證任務應列入必要檢查
- **且** PR 在 Nix 驗證未通過前不可合併

#### 情境：任務執行觸發

- **當** 代碼推送到 pull request 或推送到 main，或手動觸發時
- **則** Nix 驗證任務應自動執行

### 要求：本地測試支援

CI 工作流程應可使用 `act` 工具在本地測試，以加速開發迭代。

#### 情境：使用 act 本地執行 CI

- **當** 開發者使用 act 執行 Nix 驗證工作流程
- **則** 工作流程應在本地 Docker 環境執行
- **且** 開發者能在不推送至 GitHub 的情況下獲得 Nix 建置狀態回饋

#### 情境：act 配置相容性

- **當** 設計工作流程
- **則** 應使用符合 `act` 標準的 GitHub Actions 語法
- **且** 任何 Nix 相關的設定應適用於 act Docker 環境

### 要求：CI 中的 Nix 安裝

CI 環境應在驗證前正確安裝並配置 Nix。

#### 情境：Nix 安裝步驟

- **當** Nix 驗證任務開始
- **則** 應使用官方 Nix 安裝器或 determinatesystems/nix-installer-action 安裝 Nix
- **且** Nix 安裝應被快取以供後續使用，提高效能

#### 情境：CI Nix 配置

- **當** CI 中安裝 Nix
- **則** 應配置以適用於 GitHub Actions 環境
- **且** 啟用實驗性功能（flake、nix-command）

### 要求：CI 效能優化

應優化 Nix 驗證以減少 CI 執行時間的影響。

#### 情境：可接受的執行時間

- **當** Nix 驗證任務執行
- **則** 在乾淨環境下應於 5 分鐘內完成
- **且** 透過快取，後續執行應於 3 分鐘內完成

#### 情境：平行執行

- **當** 多個 CI 任務同時執行
- **則** Nix 驗證任務應與其他驗證任務（測試、lint）平行執行
- **且** 不應阻塞其他獨立檢查