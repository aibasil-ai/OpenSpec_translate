# Implementation Tasks

## 1. Add Nix Installation to CI

- [x] 1.1 研究 GitHub Actions 的 Nix 安裝選項（nix-installer-action 與手動安裝）
- [x] 1.2 在 `.github/workflows/ci.yml` 新增 Nix 安裝步驟
- [x] 1.3 配置 Nix 啟用實驗功能（flakes、nix-command）
- [x] 1.4 新增 Nix 儲存快取以提升 CI 效能

## 2. Create Nix Build Validation Job

- [x] 2.1 在 `.github/workflows/ci.yml` 新增 `nix-flake-validate` 工作
- [x] 2.2 實作具適當錯誤處理的 `nix build` 步驟
- [x] 2.3 新增驗證步驟確認二進位檔存在建置輸出中
- [x] 2.4 新增二進位檔執行測試步驟（`nix run . -- --version`）

## 3. Add Update Script Validation

- [x] 3.1 新增工作步驟以乾跑或測試模式執行 `scripts/update-flake.sh`
- [x] 3.2 驗證腳本執行無錯誤
- [x] 3.3 驗證從 `package.json` 正確擷取版本號
- [x] 3.4 驗證 `flake.nix` 依正確格式（版本與雜湊）更新

## 4. Configure Job Dependencies and Requirements

- [x] 4.1 設定 Nix 驗證工作於 pull_request 和 push 事件觸發
- [x] 4.2 將 Nix 驗證加入必要檢查清單
- [x] 4.3 設定該工作可與現有測試/格式檢查工作平行執行
- [x] 4.4 設定適當逾時時間（5-10 分鐘）

## 5. Test with act Locally

- [x] 5.1 如果尚未安裝，於本機安裝 act
- [x] 5.2 使用 `act pull_request` 測試 Nix 驗證工作
- [x] 5.3 驗證 act 能執行含有 Nix 安裝的工作流程
- [x] 5.4 文件化在 `.actrc` 或 README 中所需的 act 特定配置

## 6. Documentation and Finalization

- [x] 6.1 新增關於 Nix CI 驗證的相關文件於 README 或 CONTRIBUTING.md
- [x] 6.2 文件化如何用 act 在本機測試 CI
- [ ] 6.3 如有需要，更新 CI 徽章或狀態指示器
- [ ] 6.4 透過建立測試 PR 進行端對端測試

## 7. Archive Change

- [x] 7.1 合併並驗證後，在 `openspec/specs/ci-nix-validation/spec.md` 建立新規範檔案
- [x] 7.2 將變更資料夾移至 `openspec/changes/archive/[date]-add-nix-ci-validation/`
- [x] 7.3 執行 `openspec validate --strict` 確認封存變更通過驗證