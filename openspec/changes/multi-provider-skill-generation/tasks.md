## 1. 擴充 AIToolOption 介面

- [x] 1.1 在 `src/core/config.ts` 中的 `AIToolOption` 介面加入 `skillsDir?: string` 欄位

## 2. 在 AI_TOOLS 加入 skillsDir

- [x] 2.1 在 Claude Code 工具項目新增 `skillsDir: '.claude'`
- [x] 2.2 在 Cursor 工具項目新增 `skillsDir: '.cursor'`
- [x] 2.3 在 Windsurf 工具項目新增 `skillsDir: '.windsurf'`
- [x] 2.4 為其他支援 Agent Skills 規格的工具（codex、opencode、roocode、kilocode、gemini、factory、github-copilot）新增 skillsDir

## 3. 建立指令生成類型

- [x] 3.1 建立 `src/core/command-generation/types.ts`，定義 `CommandContent` 介面
- [x] 3.2 在 types.ts 中新增 `ToolCommandAdapter` 介面
- [x] 3.3 從模組索引匯出類型

## 4. 實作工具指令轉接器

- [x] 4.1 建立 `src/core/command-generation/adapters/claude.ts`，實作 Claude 前置欄位格式
- [x] 4.2 建立 `src/core/command-generation/adapters/cursor.ts`，實作 Cursor 前置欄位格式
- [x] 4.3 建立 `src/core/command-generation/adapters/windsurf.ts`，實作 Windsurf 前置欄位格式
- [x] 4.4 如有適用，建立共用 YAML 格式化邏輯的基底轉接器或工具函式

## 5. 建立指令轉接器登錄

- [x] 5.1 建立 `src/core/command-generation/registry.ts`，實作 `CommandAdapterRegistry` 類別
- [x] 5.2 在靜態初始化中註冊 Claude、Cursor、Windsurf 轉接器
- [x] 5.3 新增 `get(toolId)` 與 `getAll()` 方法

## 6. 建立指令產生器

- [x] 6.1 建立 `src/core/command-generation/generator.ts`，提供 `generateCommand()` 函式
- [x] 6.2 新增批次產生指令的 `generateCommands()` 函式
- [x] 6.3 建立模組索引 `src/core/command-generation/index.ts`，匯出公開 API

## 7. 更新 artifact-experimental-setup 指令

- [x] 7.1 在 `src/commands/artifact-workflow.ts` 的指令中新增必填選項 `--tool <tool-id>`
- [x] 7.2 新增驗證：`--tool` 參數為必填，缺少時顯示錯誤並列出有效工具清單
- [x] 7.3 新增驗證：工具必須存在於 AI_TOOLS
- [x] 7.4 新增驗證：工具必須有設定 skillsDir
- [x] 7.5 將原先硬編碼的 `.claude` 技能路徑改為使用 `tool.skillsDir`
- [x] 7.6 將硬編碼指令生成部分改為使用 `CommandAdapterRegistry.get()` 與 `generateCommands()`
- [x] 7.7 缺少轉接器時優雅處理（跳過指令並顯示提示訊息）
- [x] 7.8 更新輸出訊息顯示目標工具名稱與路徑資訊

## 8. 測試

- [x] 8.1 為 `CommandContent` 與 `ToolCommandAdapter` 介面合約新增單元測試
- [x] 8.2 為 Claude 轉接器（路徑與前置欄位格式）新增單元測試
- [x] 8.3 為 Cursor 轉接器（路徑與前置欄位格式）新增單元測試
- [x] 8.4 為 `CommandAdapterRegistry.get()` 及缺少轉接器情況新增單元測試
- [x] 8.5 新增 `--tool` 參數驗證整合測試
- [x] 8.6 驗證跨平台路徑處理全程使用 `path.join()`