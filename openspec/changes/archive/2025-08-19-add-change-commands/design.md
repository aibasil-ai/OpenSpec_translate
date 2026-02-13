# 設計：變更指令

## 架構決策

### 指令結構
與 spec 指令類似，我們使用子指令 (`change show`、`change list`、`change validate`) 來達成：
- 與 spec 指令模式保持一致
- 明確職責分離
- 未來擴充變更管理功能的可能性

### 變更的 JSON Schema
```typescript
{
  version: string,           // 架構版本
  format: "change",          // 識別為變更文件
  sourcePath: string,        // 原始 markdown 檔案路徑
  id: string,                // 變更識別碼
  title: string,             // 變更標題
  why: string,               // 動機說明區塊
  whatChanges: Array<{
    type: "ADDED" | "MODIFIED" | "REMOVED" | "RENAMED",
    deltas: Array<{
      specId: string,
      description: string,
      requirements?: Array<Requirement>  // 僅限 ADDED/MODIFIED 使用
    }>
  }>
}
```

**設計理由：**
- 以操作類型分組 deltas，組織更清晰
- requirements 欄位為選用（僅對 ADDED/MODIFIED 有意義）
- 重用 spec 指令的 RequirementSchema 以保持一致性

### 變更操作
**四種操作類型：**
1. **ADDED**：新增規格需求
2. **MODIFIED**：修改現有規格需求
3. **REMOVED**：刪除需求
4. **RENAMED**：規格識別碼變更

**設計選擇：** 採用明確操作類型而非 diff 比對，因為：
- 在 markdown 中更具可讀性
- 明確表達意圖
- 方便驗證及工具支援

### 對 Spec 指令的依賴
- **共享結構**：重用 RequirementSchema 和 ScenarioSchema
- **實作順序**：必須先完成 spec 指令的實作
- **共用解析工具**：共享 markdown 解析邏輯

### 舊有相容性
- 保持現有 `list` 指令功能，並提供棄用警告
- 移轉路徑：`list` → `change list`，功能等同
- 逐步過渡以避免影響現有工作流程