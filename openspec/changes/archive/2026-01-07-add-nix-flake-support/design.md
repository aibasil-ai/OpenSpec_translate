## 背景

OpenSpec 是一個使用 pnpm 管理相依關係的 TypeScript CLI 工具。專案需要 Node.js ≥20.19.0。Nix 使用其自身的建構系統，需要了解如何擷取依賴並可重複構建專案。

Nix 生態系對於 Node.js / pnpm 專案的包裝有其特定模式，與傳統的 npm 生態有所不同。

## 目標

- 讓 OpenSpec 能夠直接透過 `nix run github:Fission-AI/OpenSpec` 執行
- 支援所有主流平台（Linux x86 / ARM，macOS x86 / ARM）
- 使用現有的 pnpm-lock.yaml 以確保可重複建構
- 為 Nix 使用者提供開發環境

## 非目標

- 取代既有的 npm / pnpm 發佈工作流程
- 發佈至 nixpkgs（可作為後續獨立工作）
- 支援 Windows（Nix 無法原生執行於 Windows）

## 決策

### 使用 stdenv.mkDerivation 取代 buildNpmPackage

**決策**：使用 `stdenv.mkDerivation` 搭配 pnpm hooks 來包裝 OpenSpec。

**理由**：nixpkgs 中的 zigbee2mqtt 套件示範了目前 pnpm 專案的最佳實踐。使用 `buildNpmPackage` 搭配 pnpm 需要複雜配置，而 `mkDerivation` 搭配適當 hooks 則更簡潔且支援度更佳。

**考慮過的替代方案**：使用 `buildNpmPackage` 並設定 `npmConfigHook = pkgs.pnpmConfigHook`，這是較舊的模式，會在依賴擷取上產生問題。

### 使用 fetchPnpmDeps 並明確指定 pnpm 版本

**決策**：採用 `pkgs.fetchPnpmDeps`，並設定 `pnpm = pkgs.pnpm_9` 以及 `fetcherVersion = 3`。

**理由**：
- pnpm 鎖定檔版本 9.0 需要 fetcherVersion 3
- 明確使用 pnpm_9 可確保擷取與建構的一致性
- 此為 nixpkgs 中處理 pnpm 專案的官方文件推薦作法

### 不使用 flake-utils，採用純 Nix 實作多平台支持

**決策**：透過純 Nix 的 `nixpkgs.lib.genAttrs` 來實作多平台支援。

**理由**：依用戶要求避免額外相依，且 `genAttrs` 模式簡單且在 Nix 社群中廣泛被理解。

### Node.js 固定使用 20 版而非最新版本

**決策**：將 Node.js 固定為 `nodejs_20`，以契合 package.json 中的 engines 要求。

**理由**：確保與開發環境與 npm 套件需求保持一致，避免新版 Node 可能造成的相容性問題。

## 重要實作細節

### 相依性雜湊管理

每當相依改變時，需更新 `pnpmDeps.hash` 欄位。流程如下：
1. 先將 hash 設成假的值（全為零）
2. 執行 `nix build`
3. Nix 會因為實際 hash 不符而失敗並提示正確 hash
4. 更新 flake.nix 裡的正確 hash

此為固定輸出 derivation 的標準工作流程。

### 建構輸入

所需 nativeBuildInputs：
- `nodejs_20` - 執行環境
- `npmHooks.npmInstallHook` - 負責安裝階段
- `pnpmConfigHook` - 設定 pnpm 環境
- `pnpm_9` - pnpm 執行檔

`dontNpmPrune = true` 參數很重要，確保建構後保留全部相依。

## 風險 / 權衡

**[風險]** 相依改變時需更新 hash → **緩解**：清楚記錄此流程，且 Nix 的錯誤訊息會提供正確 hash。

**[風險]** Nix 建構可能落後於 npm 版本 → **緩解**：可接受；若需要最新版本，Nix 使用者仍可使用 npm。

**[權衡]** 需額外維護 hash 更新 → **好處**：為 Nix 生態系使用者帶來更佳體驗。

## 遷移計畫

1. 新增 flake.nix 至程式碼庫
2. 在多平台測試建構（可使用 GitHub Actions 及 Nix）
3. 更新 README，加入 Nix 安裝說明
4. 可選擇加入 CI 以提前偵測 hash 不匹配問題

無破壞性改動，純新增。

## 未決問題

- 是否加入自動 hash 更新到 CI？（可考慮使用 nix-update-script）
- 驗證完成後是否提交此包到 nixpkgs？（可另行討論）
- 是否支援 flake 中的舊版 Node.js？（可能不支援，維持 package.json 要求）