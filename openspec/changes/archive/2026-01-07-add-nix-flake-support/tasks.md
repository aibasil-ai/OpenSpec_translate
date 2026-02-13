## 1. 建立 Flake 結構

- [x] 1.1 在儲存庫根目錄建立 flake.nix
- [x] 1.2 定義輸入（僅 nixpkgs，無 flake-utils）
- [x] 1.3 設定 supportedSystems 清單（4 個平台）
- [x] 1.4 建立 forAllSystems 輔助函數

## 2. 配置套件建構

- [x] 2.1 使用 stdenv.mkDerivation 與 finalAttrs 模式設定
- [x] 2.2 使用 fetchPnpmDeps 配置 pnpmDeps
- [x] 2.3 設定 pnpm = pnpm_9 與 fetcherVersion = 3
- [x] 2.4 加入佔位用雜湊（全為零）
- [x] 2.5 配置 nativeBuildInputs（nodejs_20，hooks，pnpm_9）
- [x] 2.6 設定 dontNpmPrune = true

## 3. 定義建構階段

- [x] 3.1 加入 buildPhase 與 runHook preBuild
- [x] 3.2 加入 pnpm run build 指令
- [x] 3.3 加入 runHook postBuild

## 4. 配置安裝

- [x] 4.1 使用 npmInstallHook 自動處理安裝
- [x] 4.2 確認二進位檔安裝至 $out/bin/openspec

## 5. 新增元資料

- [x] 5.1 設定 meta.description
- [x] 5.2 設定 meta.homepage
- [x] 5.3 設定 meta.license（MIT）
- [x] 5.4 設定 meta.mainProgram = "openspec"

## 6. 配置應用程式入口點

- [x] 6.1 使用 forAllSystems 新增 apps 輸出
- [x] 6.2 設定預設應用程式為 openspec 二進位檔
- [x] 6.3 測試 nix run 功能正常

## 7. 新增開發環境 Shell

- [x] 7.1 使用 forAllSystems 新增 devShells 輸出
- [x] 7.2 在 buildInputs 加入 nodejs_20 與 pnpm_9
- [x] 7.3 加入 shellHook，顯示歡迎訊息與使用說明

## 8. 取得正確的依賴關係雜湊

- [x] 8.1 執行 nix build 以觸發雜湊不匹配錯誤
- [x] 8.2 從錯誤訊息複製正確的雜湊值
- [x] 8.3 更新 flake.nix 中 pnpmDeps.hash
- [x] 8.4 確認建構成功

## 9. 測試

- [x] 9.1 在 x86_64-linux 測試 `nix build`
- [x] 9.2 測試 `nix run . -- --version` 是否正常
- [x] 9.3 測試 `nix develop` 是否提供正確環境
- [ ] 9.4 若有 macOS，於 macOS 進行測試
- [ ] 9.5 合併至 main 後，測試 `nix run github:Fission-AI/OpenSpec -- init`

## 10. 文件

- [x] 10.1 在 README 新增 Nix 安裝說明
- [x] 10.2 README 中包含常見 Nix 工作流程範例指令