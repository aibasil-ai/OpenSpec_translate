## 為什麼

在 NixOS 或使用 Nix 套件管理器的 OpenSpec 使用者，無法輕鬆在不透過 npm 的情況下安裝或執行 OpenSpec。加入 Nix flake 使 OpenSpec 成為 Nix 生態系中的一等公民，讓使用者能執行 `nix run github:Fission-AI/OpenSpec -- init` 或以聲明方式將 OpenSpec 加入開發環境。

## 有哪些改變

- 在專案根目錄新增支援多平台（x86_64-linux、aarch64-linux、x86_64-darwin、aarch64-darwin）的 `flake.nix`
- 套件使用 pnpm 進行依賴管理（符合現有開發工作流程）
- 支援直接透過 `nix run` 執行及以 `nix profile install` 安裝
- 提供供 Nix 使用者執行的開發環境 shell

## 功能

### 新增功能
- `nix-flake-support`：OpenSpec 的 Nix flake 建構與執行設定

### 修改功能
- 無

## 影響

- **新增檔案**：專案根目錄增加 `flake.nix`
- **文件**：應新增 Nix 使用者的安裝說明
- **CI/CD**：可選擇性加入 flake 檢查至 CI 流程
- **維護**：當依賴變更時需更新 pnpmDeps 的雜湊值