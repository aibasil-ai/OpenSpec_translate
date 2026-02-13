# Init 指令的實作任務

## 1. 核心基礎架構
- [x] 1.1 建立 src/utils/file-system.ts，提供目錄/檔案建立工具
- [x] 1.2 建立 src/core/templates/index.ts 管理樣板
- [x] 1.3 建立 src/core/init.ts，含主要初始化邏輯
- [x] 1.4 建立 src/core/config.ts 進行配置管理

## 2. 樣板檔案
- [x] 2.1 建立 src/core/templates/readme-template.ts，內含 OpenSpec README 內容
- [x] 2.2 建立 src/core/templates/project-template.ts，提供可客製化的 project.md
- [x] 2.3 建立 src/core/templates/claude-template.ts，包含帶標記的 CLAUDE.md 內容

## 3. AI 工具配置器
- [x] 3.1 建立 src/core/configurators/base.ts，定義 ToolConfigurator 介面
- [x] 3.2 建立 src/core/configurators/claude.ts，實作 Claude Code 配置
- [x] 3.3 建立 src/core/configurators/registry.ts 註冊工具
- [x] 3.4 實作基於標記的檔案更新以維護既有設定

## 4. Init 指令實作
- [x] 4.1 在 src/cli/index.ts 使用 Commander 新增 init 指令
- [x] 4.2 實作 AI 工具多選互動提示 (Claude Code 可用，其他「即將推出」)，至少須選擇一項
- [x] 4.3 新增現有 OpenSpec 目錄的驗證與友善錯誤訊息
- [x] 4.4 實作目錄結構建立
- [x] 4.5 以樣板與標記生成檔案

## 5. 使用者體驗
- [x] 5.1 增加彩色終端輸出提升使用者體驗
- [x] 5.2 實作進度指示 (步驟 1/3，2/3，3/3)
- [x] 5.3 提供成功訊息與後續可行動步驟（編輯 project.md，建立第一個變更）
- [x] 5.4 新增錯誤處理與易懂提示

## 6. 測試與文件
- [x] 6.1 為檔案系統工具新增單元測試
- [x] 6.2 為標記式檔案更新新增單元測試
- [x] 6.3 為 init 指令新增整合測試
- [x] 6.4 更新 package.json，設定正確的 bin
- [x] 6.5 進行完整 CLI 指令的端對端測試