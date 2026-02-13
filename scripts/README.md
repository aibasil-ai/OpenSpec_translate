# OpenSpec 腳本

OpenSpec 維護與開發的實用腳本。

## update-flake.sh

自動更新 `flake.nix` 中 pnpm 依賴的雜湊值。

**使用時機**：更新依賴後（`pnpm install`、`pnpm update`）。

**用法**：
```bash
./scripts/update-flake.sh
```

**功能說明**：
1. 讀取 `package.json` 中的版本（由 `flake.nix` 動態使用）
2. 自動判斷正確的 pnpm 依賴雜湊值
3. 更新 `flake.nix` 中的雜湊值
4. 驗證建置成功

**範例流程**：
```bash
# 更新依賴後
pnpm install
./scripts/update-flake.sh
git add flake.nix
git commit -m "chore: update flake.nix dependency hash"
```

## postinstall.js

套件安裝完成後執行的後置安裝腳本。

## pack-version-check.mjs

發布前驗證套件版本一致性的腳本。