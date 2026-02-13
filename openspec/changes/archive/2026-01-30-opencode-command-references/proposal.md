## 為什麼

OpenCode 使用連字號命令語法（`/opsx-new`），但我們的範本包含冒號型參考（`/opsx:new`）。這導致產生的命令檔案與技能檔案中，參考的命令語法不符合實際呼叫語法，造成 AI 與使用者的混淆。

## 變更內容

- 建立共享轉換工具（`transformToHyphenCommands`）以將 `/opsx:` 轉換為 `/opsx-`
- 更新 OpenCode 命令適配器，使其使用此工具轉換主體文字
- 為 `generateSkillContent()` 新增可選的 `transformInstructions` 回呼參數
- 更新 `init.ts` 與 `update.ts`，在產生 OpenCode 技能時傳遞該轉換器

## 能力

### 新能能力

無 — 這是錯誤修正，非新增能力。

### 修改能力

無 — 無規範層級行為改變。這是 OpenCode 適配器與技能產生實作的修正，並未更動外部需求或介面。

## 影響範圍

- **程式碼**：  
  - `src/utils/command-references.ts`（新檔案）  
  - `src/utils/index.ts`（匯出）  
  - `src/core/shared/skill-generation.ts`（新增回呼參數）  
  - `src/core/command-generation/adapters/opencode.ts`（使用轉換器）  
  - `src/core/init.ts`（產生 OpenCode 技能時傳入轉換器）  
  - `src/core/update.ts`（產生 OpenCode 技能時傳入轉換器）
- **使用者**：OpenCode 使用者在產生的命令與技能檔案中，皆可看到正確的 `/opsx-` 命令參考
- **其他工具**：無影響 — 轉換只應用於 OpenCode