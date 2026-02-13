# 實作任務

## 1. 核心實作
- [x] 1.1 建立包含清單邏輯的 `src/core/list.ts`
  - [x] 1.1.1 實作目錄掃描（排除 archive/）
  - [x] 1.1.2 實作從 tasks.md 檔案計算任務數量
  - [x] 1.1.3 以簡易表格格式化輸出
- [x] 1.2 在 `src/cli/index.ts` 中新增 list 指令至 CLI
  - [x] 1.2.1 註冊 `openspec list` 指令
  - [x] 1.2.2 連接到 list.ts 的實作

## 2. 錯誤處理
- [x] 2.1 處理缺少 openspec/changes/ 目錄的狀況
- [x] 2.2 處理 changes 中缺少 tasks.md 檔案的狀況
- [x] 2.3 處理 changes 目錄為空的狀況

## 3. 測試
- [x] 3.1 新增清單功能的測試
  - [x] 3.1.1 測試多個 changes
  - [x] 3.1.2 測試已完成的 changes
  - [x] 3.1.3 測試無 changes
  - [x] 3.1.4 測試錯誤情境

## 4. 文件
- [x] 4.1 在 CLI 幫助文字中更新 list 指令說明
- [x] 4.2 如適用，將 list 指令新增至 README