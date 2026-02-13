## 為什麼

ArtifactGraph（Slice 1）和 InstructionLoader（Slice 3）提供了基於 artifact 的工作流程管理的程式接口。用戶目前沒有 CLI 介面來：
- 查看某個變更的 artifact 完成狀態
- 發現哪些 artifacts 已準備好可創建
- 獲取創建 artifacts 的豐富指令
- 使用適當驗證創建新變更

本提案新增 CLI 指令，將 artifact 工作流程功能暴露給用戶和代理。

## 變更內容

- **新增**：`openspec status --change <id>` 顯示 artifact 完成狀態
- **新增**：`openspec next --change <id>` 顯示已準備好創建的 artifacts
- **新增**：`openspec instructions <artifact> --change <id>` 輸出豐富的模板指令
- **新增**：`openspec templates [--schema <name>]` 顯示解析後的模板路徑
- **新增**：`openspec new change <name>` 創建新的變更目錄

所有指令均為頂層指令，提供流暢的用戶體驗。這些指令整合現有核心模組：
- 使用 instruction-loader 的 `loadChangeContext()`、`formatChangeStatus()`、`generateInstructions()`
- 使用 artifact-graph 的 `ArtifactGraph`、`detectCompleted()`
- 使用 change-utils 的 `createChange()`、`validateChangeName()`

**實驗性隔離**：所有指令實現在單一文件（`src/commands/artifact-workflow.ts`）中，若功能不佳可方便移除。說明文本標示為實驗性功能。

## 影響範圍

- 受影響的規格：新增 `cli-artifact-workflow` 功能
- 受影響的程式碼：
  - `src/cli/index.ts` - 註冊新指令
  - `src/commands/artifact-workflow.ts` - 新指令實作
- 不影響現有指令或規格
- 建立於完成的 Slice 1、2 和 3 實作基礎之上