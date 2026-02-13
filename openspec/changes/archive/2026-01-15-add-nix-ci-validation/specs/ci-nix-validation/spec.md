# CI Nix 驗證規範

## 新增需求

### 需求：Nix Flake 建置驗證

CI 系統應該在每次 Pull Request 和 main 分支推送時驗證 Nix flake 是否成功建置。

#### 場景：成功建置 flake

- **當** 發生 Pull Request 或推送至 main 分支
- **則** CI 應執行 `nix build` 並驗證其以退出碼 0 成功完成
- **且** 建置輸出應包含 openspec 執行檔

#### 場景：flake 建置失敗

- **當** Nix flake 設定損毀
- **則** CI 工作應以非零退出碼失敗
- **且** CI 應阻止該 Pull Request 被合併

#### 場景：多平台支援檢查

- **當** flake 宣告支援多個系統
- **則** CI 應至少驗證該 flake 能在 Linux (x86_64-linux) 平台建置成功

### 需求：更新腳本驗證

CI 系統應驗證 update-flake.sh 腳本能夠成功執行並產生有效輸出。

#### 場景：更新腳本執行

- **當** CI 執行更新腳本驗證
- **則** 腳本應無錯誤執行完成
- **且** 腳本應正確從 package.json 擷取版本號
- **且** 腳本應將 flake.nix 更新為正確版本

#### 場景：更新腳本模擬 hash

- **當** 在 CI 中驗證更新腳本
- **則** 腳本應能偵測及擷取正確的 pnpm 相依 hash
- **且** flake.nix 應更新為有效的 sha256 hash

### 需求：CI 作業整合

Nix 驗證作業應整合於現有 GitHub Actions 工作流程中，並作為合併必需檢查。

#### 場景：PR 合併所需條件

- **當** 建立 Pull Request
- **則** Nix 驗證作業應列入必須通過的檢查清單
- **且** 未通過 Nix 驗證前，PR 不得合併

#### 場景：作業執行觸發條件

- **當** 程式碼 push 至 Pull Request 或 push 至 main，或手動觸發
- **則** Nix 驗證作業應自動執行

### 需求：本地測試支援

CI 工作流程應能利用 `act` 工具於本地測試，以加快迭代速度。

#### 場景：使用 act 本地執行 CI

- **當** 開發者使用 act 執行 Nix 驗證工作流程
- **則** 工作流程應於本地 Docker 環境執行
- **且** 開發者應能無須 push 至 GitHub 即收到 Nix 建置狀態回饋

#### 場景：act 設定相容性

- **當** 設計工作流程
- **則** 應使用標準 GitHub Actions 語法，與 act 兼容
- **且** 任何 Nix 特定設定應能在 act Docker 環境中運作

### 需求：CI 中的 Nix 安裝

CI 環境應在執行驗證前，完成 Nix 的正確安裝與配置。

#### 場景：Nix 安裝步驟

- **當** Nix 驗證作業啟動
- **則** 應透過官方 Nix 安裝程式或 determinatesystems/nix-installer-action 安裝 Nix
- **且** Nix 安裝應被快取以提升後續執行效率

#### 場景：CI 中的 Nix 配置

- **當** Nix 在 CI 中安裝完成
- **則** 應配置可正常運作於 GitHub Actions 環境
- **且** 應啟用實驗功能（flake、nix-command）

### 需求：CI 效能優化

Nix 驗證應優化以降低對 CI 執行時間的影響。

#### 場景：可接受執行時間

- **當** 執行 Nix 驗證作業
- **則** 在乾淨環境下應於 5 分鐘內完成
- **且** 使用快取時，後續執行應於 3 分鐘內完成

#### 場景：平行執行

- **當** 多個 CI 作業同時執行
- **則** Nix 驗證應與其他驗證作業（測試、lint）平行執行
- **且** 不得阻塞其他獨立檢查