## 1. 核心指令實作

- [x] 1.1 建立 `src/commands/artifact-workflow.ts`，包含所有指令
- [x] 1.2 實作 `status` 指令並輸出文字
- [x] 1.3 實作 `next` 指令並輸出文字
- [x] 1.4 實作 `instructions` 指令並輸出文字
- [x] 1.5 實作 `templates` 指令並輸出文字
- [x] 1.6 實作 `new change` 子指令，使用 createChange()

## 2. CLI 註冊

- [x] 2.1 在 `src/cli/index.ts` 註冊 `status` 指令
- [x] 2.2 在 `src/cli/index.ts` 註冊 `next` 指令
- [x] 2.3 在 `src/cli/index.ts` 註冊 `instructions` 指令
- [x] 2.4 在 `src/cli/index.ts` 註冊 `templates` 指令
- [x] 2.5 註冊 `new` 指令群組及 `change` 子指令

## 3. 輸出格式

- [x] 3.1 所有指令加上 `--json` 標記支援
- [x] 3.2 新增色彩標示狀態指示器（完成/準備好/阻塞）
- [x] 3.3 載入作業顯示進度指示器（spinner）
- [x] 3.4 支援 `--no-color` 標記關閉色彩顯示

## 4. 錯誤處理

- [x] 4.1 缺少 `--change` 參數時給予友善錯誤提示
- [x] 4.2 未知變更名稱時列出可用變更清單
- [x] 4.3 未知 artifact 名稱時給予有效選項清單
- [x] 4.4 處理 schema 解析錯誤

## 5. 選項與標記

- [x] 5.1 新增 `--schema` 選項以支援自訂 schema 選擇
- [x] 5.2 `new change` 指令新增 `--description` 選項
- [x] 5.3 確保選項符合既有 CLI 用法模式

## 6. 測試

- [x] 6.1 新增各指令的冒煙測試
- [x] 6.2 測試錯誤狀況（缺少變更、未知 artifact）
- [x] 6.3 測試 JSON 輸出格式
- [x] 6.4 測試不同 schema 的使用

## 7. 文件

- [x] 7.1 為所有指令加入說明文字，註記為「實驗性功能」
- [ ] 7.2 更新 AGENTS.md，加入新指令（存檔後進行）