# OpenSpec 專案總覽

一個簡約的 CLI 工具，協助開發者建立 OpenSpec 檔案結構並保持 AI 指令的更新。AI 工具本身直接操作 Markdown 檔案，處理所有變更管理的複雜性。

## 技術棧
- 語言：TypeScript
- 執行環境：Node.js（≥20.19.0，ESM 模組）
- 套件管理器：pnpm
- CLI 框架：Commander.js
- 使用者互動：@inquirer/prompts
- 發佈方式：npm 套件

## 專案結構
```
src/
├── cli/        # CLI 指令實作
├── core/       # OpenSpec 核心邏輯（範本、結構）
└── utils/      # 共享工具（檔案操作、回滾）

dist/           # 編譯輸出（gitignore）
```

## 慣例
- 啟用 TypeScript 嚴格模式
- 所有非同步操作皆使用 async/await
- 極簡依賴原則
- 清楚分離 CLI、核心邏輯與工具
- AI 友善程式碼，命名具描述性

## 錯誤處理
- 錯誤由 CLI 層級往上冒泡，以便統一顯示訊息
- 使用原生 Error 類型並帶有描述性訊息
- 以適當退出碼結束：0（成功）、1（一般錯誤）、2（使用錯誤）
- 工具函數不使用 try-catch，集中於命令層處理

## 紀錄
- 直接使用 console 方法（不使用日誌函式庫）
- console.log() 用於一般輸出
- console.error() 用於錯誤輸出（輸出至 stderr）
- 初期不設 verbose/debug 模式（保持簡潔）

## 測試策略
- 開發期間透過 `pnpm link` 進行手動測試
- 僅針對關鍵路徑（init、help 指令）做冒煙測試
- 初期無單元測試 — 隨複雜度增加再新增
- 測試指令：`pnpm test:smoke`（未新增時尚未實作）

## 開發流程
- 使用 pnpm 管理所有套件
- 執行 `pnpm run build` 編譯 TypeScript
- 執行 `pnpm run dev` 開發模式
- 使用 `pnpm link` 於本地測試
- 遵循 OpenSpec 本身的變更驅動開發流程