## 為什麼

隨著每次變更的結構元資料（請參考 `add-per-change-schema-metadata`）到位，代理人現在可以建立使用不同工作流程結構的變更。然而，代理人的技能仍然硬編碼為 `spec-driven` 藝術品，並未向使用者提供結構選擇的功能。

## 變更內容

**範圍：實驗性藝品工作流程代理人技能**

**依賴項：** `add-per-change-schema-metadata`（必須先實作完成）

- 更新 `openspec-new-change` 技能，提示使用者選擇結構
- 更新 `openspec-continue-change` 技能，以支援任意結構的藝品
- 更新 `openspec-apply-change` 技能，處理結構特定的任務架構
- 新增結構描述，幫助使用者選擇合適的工作流程

## 功能

### 修改的功能
- `cli-artifact-workflow`：代理人技能支援動態結構選擇

## 影響

- **受影響程式碼**：`src/core/templates/skill-templates.ts`
- **使用者體驗**：使用者在開啟變更時，可以選擇 TDD、spec-driven 或未來的工作流程
- **代理人行為**：技能從結構讀取藝品清單，而非硬編碼
- **向後相容性**：若使用者不做選擇，預設仍為 `spec-driven`