# 設計：Spec 指令

## 架構決策

### 指令階層
我們選擇了子指令模式（`spec show`、`spec list`、`spec validate`），以：
- 將相關功能群組在共同的名稱空間下
- 允許未來擴充且不會擾亂頂層 CLI
- 與計畫中的 `change` 指令結構保持一致

### JSON Schema 結構
spec JSON schema 遵循以下結構：
```typescript
{
  version: string,        // Schema 版本以維持相容性
  format: "spec",         // 標示此文件為 spec 文件
  sourcePath: string,     // 原始 markdown 檔案路徑
  id: string,             // 從檔名取得的 Spec 識別碼
  title: string,          // 可讀的標題
  overview?: string,      // 選擇性摘要區塊
  requirements: Array<{
    id: string,
    text: string,
    scenarios: Array<{
      id: string,
      text: string
    }>
  }>
}
```

**理由：**
- 需求陣列採用扁平結構（相較於巢狀物件）以便利迭代
- 場景巢狀於需求內以維持關聯性
- metadata 欄位（version、format、sourcePath）方便工具整合

### 解析器架構
- **以 Markdown 為主**：解析 markdown 標題，而非自訂語法
- **串流解析**：逐行處理提升大型檔案效能
- **嚴格標題階層**：強制 ##/###/#### 結構以維持一致性

### 驗證策略
- **解析時驗證**：解析期間捕捉結構問題
- **Schema 驗證**：使用 Zod 進行執行時型別檢查
- **獨立驗證指令**：可在不解析或轉換的狀況下執行驗證