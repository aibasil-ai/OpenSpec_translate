# 開發容器設置

此目錄包含用於 OpenSpec 開發的 VS Code 開發容器配置。

## 內含內容

- **Node.js 20 LTS** (>=20.19.0) - TypeScript/JavaScript 執行環境
- **pnpm** - 快速且節省磁碟空間的套件管理工具
- **Git + GitHub CLI** - 版本控制工具
- **VS Code 擴充套件**：
  - ESLint 與 Prettier 用於程式碼品質
  - Vitest Explorer 用於執行測試
  - GitLens 強化 git 整合
  - Error Lens 行內錯誤高亮
  - Code Spell Checker
  - Path IntelliSense

## 使用方式

### 初次設定

1. **安裝前置需求**（在您的本機）：
   - [VS Code](https://code.visualstudio.com/)
   - [Docker Desktop](https://www.docker.com/products/docker-desktop)
   - [Dev Containers 擴充套件](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

2. **在容器中開啟**：
   - 在 VS Code 中開啟此專案
   - 您會看到通知：「資料夾包含開發容器配置檔」
   - 點選「重新在容器中開啟」

   或者

   - 開啟指令面板 (`Cmd/Ctrl+Shift+P`)
   - 輸入「Dev Containers: Reopen in Container」
   - 按下 Enter

3. **等待設定完成**：
   - 容器會建立（首次需幾分鐘）
   - `pnpm install` 會透過 `postCreateCommand` 自動執行
   - 所有擴充套件會自動安裝

### 日常開發

設定完成後，容器會保留您的開發環境：

```bash
# 執行開發建置
pnpm run dev

# 在開發環境執行 CLI
pnpm run dev:cli

# 執行測試
pnpm test

# 以監看模式執行測試
pnpm test:watch

# 建置專案
pnpm run build
```

### SSH 金鑰

您的 SSH 金鑰會以唯讀方式從 `~/.ssh` 掛載，因此 git 操作可與 GitHub/GitLab 無縫運作。

### 重建容器

若您修改 `.devcontainer/devcontainer.json`：
- 開啟指令面板 → 「Dev Containers: Rebuild Container」

## 優點

- 無需在本機安裝 Node.js 或 pnpm
- 團隊成員間開發環境一致
- 與本機其他 Node.js 專案隔離
- 所有相依與工具皆容器化
- 新開發者快速上手

## 疑難排解

**容器無法建置：**
- 確認 Docker Desktop 正在執行
- 檢查 Docker 記憶體分配足夠（建議 4GB 以上）

**擴充套件未出現：**
- 重建容器：「Dev Containers: Rebuild Container」

**權限問題：**
- 容器以非 root 的 `node` 使用者執行
- 容器建立的檔案屬於該使用者