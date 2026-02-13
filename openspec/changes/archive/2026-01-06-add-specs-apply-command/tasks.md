## 任務

### 核心實作

- [x] 從 `ArchiveCommand` 中提取規範套用邏輯至 `src/core/specs-apply.ts`
  - 將 `buildUpdatedSpec()`、`findSpecUpdates()`、`writeUpdatedSpec()` 移至共用模組
  - 保持 `ArchiveCommand` 從新模組匯入
  - 確保所有驗證邏輯完整保留

### 技能範本

- [x] 在 `src/core/templates/skill-templates.ts` 中新增 `getSyncSpecsSkillTemplate()` 函數
  - 技能名稱：`openspec-sync-specs`
  - 說明：同步差異規範至主要規範
  - **代理人驅動**：指示代理人讀取差異內容並直接編輯主要規範

- [x] 在 `skill-templates.ts` 中新增 `/opsx:sync` 斜線指令範本
  - 以技能範本格式對應斜線指令格式
  - **代理人驅動**：無 CLI 指令，由代理人完成合併

### 註冊

- [x] 在管理技能中註冊技能（透過 `artifact-experimental-setup`）
  - 將技能加入清單並附上適當的元數據
  - 確保在設定輸出中顯示

### 設計決策

**為何採用代理人驅動而非 CLI 驅動？**

程式化合併以需求層級細節運作：
- MODIFIED 必須複製全部場景，而非僅變動的部分
- 代理人若遺漏某場景，該場景會被刪除
- 差異規範會因複製內容膨脹

代理人驅動的優勢：
- 代理人可執行部分更新（新增場景不須複製其他場景）
- 差異反映 *意圖*，非整批取代
- 更靈活且自然的編輯流程
- Archive 仍使用程式化合併（用於最終變更）