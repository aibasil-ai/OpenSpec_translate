# 安裝

## 先決條件

- **Node.js 20.19.0 或更高版本** — 檢查您的版本：`node --version`

## 套件管理器

### npm

```bash
npm install -g @fission-ai/openspec@latest
```

### pnpm

```bash
pnpm add -g @fission-ai/openspec@latest
```

### yarn

```bash
yarn global add @fission-ai/openspec@latest
```

### bun

```bash
bun add -g @fission-ai/openspec@latest
```

## Nix

直接執行 OpenSpec，無需安裝：

```bash
nix run github:Fission-AI/OpenSpec -- init
```

或安裝到您的環境設定檔：

```bash
nix profile install github:Fission-AI/OpenSpec
```

或在您的 `flake.nix` 開發環境中新增：

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    openspec.url = "github:Fission-AI/OpenSpec";
  };

  outputs = { nixpkgs, openspec, ... }: {
    devShells.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.mkShell {
      buildInputs = [ openspec.packages.x86_64-linux.default ];
    };
  };
}
```

## 驗證安裝

```bash
openspec --version
```

## 下一步

安裝完成後，在您的專案中初始化 OpenSpec：

```bash
cd your-project
openspec init
```

請參閱 [快速開始](getting-started.md) 取得完整教學。