# 初始化 TypeScript 專案

## 為什麼
OpenSpec 專案需要一個適當的 TypeScript 基礎來建構最小化的 CLI，協助開發人員設定 OpenSpec 檔案結構並保持 AI 指令的更新。

## 變更內容
- 建立帶有 ESM 模組的 TypeScript 專案配置（package.json、tsconfig.json）
- 設置 CLI 實作的基本目錄結構
- 配置建置腳本與開發工具
- 新增 CLI 開發所需的基本相依套件
- 建立 Node.js/TypeScript 專案專用的 .gitignore
- 將最低 Node.js 版本設定為 20.19.0，以支援原生 ESM

## 影響範圍
- 受影響規格：無（初始專案設定）
- 受影響程式碼：無（全新專案）
- 新增目錄：src/、dist/、node_modules/
- 新增檔案：package.json、tsconfig.json、.gitignore、build.js