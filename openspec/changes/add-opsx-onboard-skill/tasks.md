## 1. 新增技能模板

- [x] 1.1 在 `src/core/templates/skill-templates.ts` 新增 `getOnboardSkillTemplate()` 函式，內容包含完整的入門指導文本，涵蓋所有階段（飛行前準備、歡迎、任務選擇、探索示範、變更創建、提案、規格、設計、任務、套用、歸檔、回顧）
- [x] 1.2 包含程式碼庫分析指示，用於建議起始任務（TODO/FIXME、缺少錯誤處理、缺少測試、type:any、console.log、缺少驗證）
- [x] 1.3 包含旁白模式指令（解釋 → 執行 → 展示 → 在關鍵過渡階段暫停）
- [x] 1.4 包含範圍護欄說明，用以引導使用者避開過於龐大的任務
- [x] 1.5 包含優雅退出處理指令（使用者中途停止、使用者單純需要指令參考）

## 2. 新增指令模板

- [x] 2.1 在 `src/core/templates/skill-templates.ts` 新增 `getOpsxOnboardCommandTemplate()` 函式，回傳包含與技能相同指導內容的 CommandTemplate

## 3. 註冊模板

- [x] 3.1 在 `src/core/shared/skill-generation.ts` 的 `getSkillTemplates()` 陣列中新增入門技能，`dirName` 為 `openspec-onboard`
- [x] 3.2 在 `src/core/shared/skill-generation.ts` 的 `getCommandTemplates()` 陣列中新增入門指令，`id` 為 `onboard`

## 4. 驗證

- [x] 4.1 執行 `pnpm run build`，確保 TypeScript 編譯通過
- [x] 4.2 在測試目錄執行 `openspec init` 測試技能生成，並確認入門技能/指令檔案已生成