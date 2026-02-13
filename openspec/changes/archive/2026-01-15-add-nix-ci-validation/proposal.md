# 新增 Nix CI 驗證

## 為何

專案近期新增了 Nix flake 支援（flake.nix）以及自動更新腳本（scripts/update-flake.sh），讓 Nix 使用者能夠安裝 OpenSpec。然而，目前沒有 CI 驗證機制確認這些 Nix 相關產物在專案演進過程中持續可用，這會帶來潛在風險，可能會不小心合併破壞性的改動而未被察覺。

## 變更內容

- 新增 GitHub Actions 工作流程工作，驗證 Nix flake 是否能成功建置
- 驗證 update-flake.sh 腳本執行無錯誤
- 測試環境為 Linux（Nix 支援最廣泛的平台）
- 若 Nix 建置或更新腳本失敗則 CI 失敗
- 支援開發者使用 `act` 進行本地測試

## 影響範圍

- 影響規格：新增功能 `ci-nix-validation`
- 影響程式碼：`.github/workflows/ci.yml`（新增工作）
- 影響基礎架構：需在安裝 Nix 的 GitHub Actions runner 上執行
- 好處：防止 Nix 支援功能的回歸，提升 Nix 使用者信心
- 折衷：增加約 2-3 分鐘的 CI 執行時間