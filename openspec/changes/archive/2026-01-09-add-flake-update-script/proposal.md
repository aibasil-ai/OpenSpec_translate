## 為什麼

維護 Nix flake 需要在發布新版本或更新依賴時手動更新版本號和依賴雜湊。這很容易出錯，且需要維護者理解 Nix 的內部運作。自動化此流程能確保一致性，並降低發布的障礙。

## 變更內容

- 新增 `scripts/update-flake.sh`，自動更新 flake.nix 的版本和依賴雜湊
- 新增 `scripts/README.md`，記錄所有維護腳本使用說明
- 腳本會從 package.json 抽取版本，並自動判定正確的 pnpm 依賴雜湊

## 功能

### 新增功能
- `flake-update-script`：維護 flake.nix 的自動化腳本

### 已修改功能
- 無

## 影響範圍

- **新增檔案**：`scripts/update-flake.sh`、`scripts/README.md`
- **維護者工作流程**：版本更新時需執行 `./scripts/update-flake.sh`
- **依賴需求**：腳本需要 Node.js（已有依賴）及 Nix（供使用 Nix 的維護者使用）