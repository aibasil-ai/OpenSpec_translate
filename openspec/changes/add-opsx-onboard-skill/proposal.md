## 為什麼

執行 `openspec init` 的使用者會得到檔案，但沒有明確的路徑去實際使用系統。這中間存在一個落差：「我已經設定好 OpenSpec」和「我了解整個工作流程」之間。有一個入門技能，可以帶領使用者完成他們在實際程式碼庫上的第一個完整變更週期，透過實作教導整個工作流程。

## 變更內容

- 新增 `/opsx:onboard` 技能，指導使用者完成他們的第一個 OpenSpec 變更
- 新增對應的斜線指令模板以供編輯器整合使用
- 該技能會：
  - 分析使用者的程式碼庫，建議適合範圍的初學任務
  - 引導完成完整工作流程（探索 → 新增 → 提案 → 規範 → 設計 → 任務 → 套用 → 存檔）
  - 在流程進行時，提供步驟說明旁白
  - 最終在使用者程式碼庫中產生真實且已實作的變更

## 功能能力

### 新增能力
- `opsx-onboard-skill`：入門技能，透過旁白與程式碼庫感知任務建議，帶領使用者完成第一個完整的 OpenSpec 工作流程週期

### 修改能力
<!-- 無現有規格被修改 - 僅為新增功能 -->

## 影響範圍

- `src/core/templates/skill-templates.ts`：新增 `getOnboardSkillTemplate()` 與 `getOpsxOnboardCommandTemplate()` 函式
- `src/core/shared/skill-generation.ts`：在 `getSkillTemplates()` 與 `getCommandTemplates()` 中註冊新的技能和指令模板
- 執行 `openspec init` 或 `openspec update` 的使用者將會自動產生新的技能與指令檔案