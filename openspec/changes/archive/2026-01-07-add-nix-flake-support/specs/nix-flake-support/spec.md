## 新增需求

### 需求：多平台 Nix flake  
系統 **必須** 提供一個能在多平台建構 OpenSpec 的 Nix flake。

#### 情境：在 Linux x86_64 平台建構  
- **當** 使用者在 x86_64-linux 系統執行 `nix build`  
- **則** 系統成功建構 OpenSpec 套件  
- **且** 套件包含 `openspec` 執行檔

#### 情境：在 macOS ARM 平台建構  
- **當** 使用者在 aarch64-darwin 系統執行 `nix build`  
- **則** 系統成功建構 OpenSpec 套件  
- **且** 套件包含 `openspec` 執行檔

#### 情境：在 Linux ARM 平台建構  
- **當** 使用者在 aarch64-linux 系統執行 `nix build`  
- **則** 系統成功建構 OpenSpec 套件

#### 情境：在 macOS x86_64 平台建構  
- **當** 使用者在 x86_64-darwin 系統執行 `nix build`  
- **則** 系統成功建構 OpenSpec 套件

### 需求：透過 nix run 直接執行  
系統 **必須** 允許使用者直接從 GitHub 使用 `nix run` 執行 OpenSpec 而無須安裝。

#### 情境：從 GitHub 執行 init 指令  
- **當** 使用者執行 `nix run github:Fission-AI/OpenSpec -- init`  
- **則** 系統下載並建構 OpenSpec  
- **且** 執行 `openspec init` 指令

#### 情境：執行任意 OpenSpec 指令  
- **當** 使用者執行 `nix run github:Fission-AI/OpenSpec -- <command> <args>`  
- **則** 系統執行 `openspec <command> <args>`

### 需求：pnpm 套件管理  
系統 **必須** 在 Nix flake 中使用 pnpm 來建構 OpenSpec。

#### 情境：使用 pnpm 抓取相依套件  
- **當** Nix 建構套件時  
- **則** 系統使用 `fetchPnpmDeps` 下載相依套件  
- **且** 使用 pnpm-lock.yaml 確保可重現建構  
- **且** 使用 fetcherVersion 3 支援 lockfile 版本 9.0

#### 情境：使用 pnpm 建構  
- **當** Nix 執行建構階段時  
- **則** 系統執行 `pnpm run build`  
- **且** 產生包含編譯後 TypeScript 的 dist 目錄

### 需求：Node.js 版本相容性  
系統 **必須** 使用 package.json 中 engines 欄位指定的 Node.js 20。

#### 情境：使用正確 Node 版本建構  
- **當** Nix 建構 OpenSpec  
- **則** 系統使用來自 nixpkgs 的 nodejs_20  
- **且** 建構成功且無版本相容性錯誤

### 需求：開發環境 shell  
系統 **必須** 提供供貢獻者使用的 Nix 開發環境 shell。

#### 情境：進入開發 shell  
- **當** 使用者在 OpenSpec 倉庫中執行 `nix develop`  
- **則** 系統提供含 nodejs_20 與 pnpm_9 的 shell  
- **且** 顯示版本歡迎訊息  
- **且** 提供執行 `pnpm install` 的說明

### 需求：正確安裝執行檔  
系統 **必須** 正確安裝 openspec 執行檔。

#### 情境：執行檔在 PATH 中  
- **當** 套件被建構或安裝時  
- **則** `openspec` 執行檔可在 `$out/bin/openspec` 找到  
- **且** 執行檔具可執行權限  
- **且** 安裝後可直接呼叫執行檔而無需完整路徑

#### 情境：執行檔可正常運作  
- **當** 使用者執行安裝的 `openspec` 指令時  
- **則** 系統執行 CLI 入口點  
- **且** 所有子指令能正常運行