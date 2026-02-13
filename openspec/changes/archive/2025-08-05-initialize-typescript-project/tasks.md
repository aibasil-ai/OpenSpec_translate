# 任務

## 1. 專案設定
- [x] 1.1 建立 package.json，包含專案資訊、腳本與 ESM 設定
- [x] 1.2 使用 tsconfig.json 配置 TypeScript 以輸出 ESM
- [x] 1.3 新增 Node.js/TypeScript 專用 .gitignore
- [x] 1.4 設定 Node.js 執行環境要求為 >=20.19.0

## 2. 目錄結構
- [x] 2.1 建立 src/ 目錄存放原始碼
- [x] 2.2 建立 src/cli/ 用於 CLI 指令
- [x] 2.3 建立 src/core/ 用於核心 OpenSpec 邏輯
- [x] 2.4 建立 src/utils/ 用於共用工具函式

## 3. 建置設定
- [x] 3.1 建立 build.js 用於原生 TypeScript 編譯
- [x] 3.2 配置開發腳本（build、dev）
- [x] 3.3 設定套件進入點與 ESM 匯出
- [x] 3.4 配置 ESM 解析檔案副檔名的正確處理

## 4. 初始相依套件
- [x] 4.1 添加 TypeScript 為開發相依套件
- [x] 4.2 添加 commander 作為 CLI 框架
- [x] 4.3 添加 @inquirer/prompts 用於使用者互動
- [x] 4.4 添加必要的型別定義