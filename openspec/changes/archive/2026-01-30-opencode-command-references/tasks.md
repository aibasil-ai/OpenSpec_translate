## 1. 實作

- [x] 1.1 建立 `src/utils/command-references.ts` 並實作 `transformToHyphenCommands()` 函式  
- [x] 1.2 從 `src/utils/index.ts` 匯出 `transformToHyphenCommands`  
- [x] 1.3 更新 `src/core/shared/skill-generation.ts` 的 `generateSkillContent()`，新增可選的 `transformInstructions` 回呼參數  
- [x] 1.4 更新 `src/core/command-generation/adapters/opencode.ts` OpenCode 適配器，對內容使用 `transformToHyphenCommands()`  
- [x] 1.5 更新 `init.ts`，在為 OpenCode 產生技能時傳入轉換器  
- [x] 1.6 更新 `update.ts`，在為 OpenCode 產生技能時傳入轉換器  

## 2. 測試

- [x] 2.1 建立 `test/utils/command-references.test.ts`，撰寫 `transformToHyphenCommands()` 的單元測試  
- [x] 2.2 在 `test/core/command-generation/adapters.test.ts` 新增 OpenCode 主體轉換的測試  
- [x] 2.3 在 `test/core/shared/skill-generation.test.ts` 新增轉換器回呼的測試  

## 3. 驗證

- [x] 3.1 執行 `npx vitest run test/utils/command-references.test.ts test/core/command-generation/adapters.test.ts test/core/shared/skill-generation.test.ts`，確保測試通過  
- [x] 3.2 執行 `pnpm run build`，確保無 TypeScript 錯誤  
- [x] 3.3 在臨時資料夾執行 `openspec init --tools opencode` 並驗證：  
  - `.opencode/command/` 中的指令檔包含 `/opsx-` 參考（非 `/opsx:`）  
  - `.opencode/skills/` 中的技能檔包含 `/opsx-` 參考（非 `/opsx:`）