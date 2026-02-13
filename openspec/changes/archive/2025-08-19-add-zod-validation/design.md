# 設計：Zod 驗證框架

## 架構決策

### 驗證等級
三層次驗證系統：
1. **ERROR（錯誤）**：結構性問題，妨礙解析（必須修正）
2. **WARNING（警告）**：品質問題，建議修正
3. **INFO（資訊）**：改進建議（可選）

**原由：**  
- 逐步強制可讓團隊逐漸導入驗證  
- CI/CD 可對錯誤使流程失敗，但初期允許警告  
- 資訊等級提供指引且不阻斷流程  

### 驗證規則階層

#### 規格驗證規則
```
ERROR 級別：
- 缺少 ## Overview 或 ## Requirements 標題段落
- 標題階層不正確
- 需求/情境結構錯誤

WARNING 級別：
- 需求缺少情境
- 需求缺少 SHALL 字眼
- Overview 段落為空

INFO 級別：
- 過長需求文字（>500 字元）
- 情境缺少 Given/When/Then 結構
```

#### 變更驗證規則
```
ERROR 級別：
- 缺少 ## Why 或 ## What Changes 標題段落
- Delta 操作類型錯誤
- Delta 結構錯誤

WARNING 級別：
- Why 段落過短 (<50 字元)
- Delta 缺少清楚說明
- ADDED/MODIFIED 區缺少需求

INFO 級別：
- 過長 Why 段落（>1000 字元）
- 單一變更中 Delta 數過多（>10）
```

### 嚴格模式
- **預設**：顯示所有等級，只對 ERROR 失敗
- **--strict 旗標**：ERROR 和 WARNING 都會導致失敗
- **使用情境**：於 CI/CD 輸送流程中逐步提升品質

### 歸檔指令安全性
**問題：** 無效規格可能被歸檔，造成歸檔資料污染。

**解決方案：**  
1. 歸檔前預先驗證（預設行為）  
2. 使用 --no-validate 旗標時並附安全機制：  
   - 互動式確認提示  
   - 顯著警告訊息  
   - 附帶時間戳記的主控台記錄  
   - 不建議用於 CI/CD  

**原由：**  
- 預設保護歸檔完整性  
- 允許緊急覆寫並有責任追蹤  
- 提供清楚審計紀錄以供追蹤驗證繞過

### 驗證報告格式
```json
{
  "valid": boolean,
  "issues": [
    {
      "level": "ERROR" | "WARNING" | "INFO",
      "path": "requirements[0].scenarios",
      "message": "Requirement must have at least one scenario",
      "line": 15,
      "column": 0
    }
  ],
  "summary": {
    "errors": 2,
    "warnings": 5,
    "info": 3
  }
}
```

**好處：**  
- 機器可讀，方便工具整合  
- 具可讀性訊息給人類  
- 提供行/欄位資訊利於 IDE 整合  
- 摘要便於快速評估狀況  

### 實作策略
1. **Zod schemas 搭配 refinements**：於型別定義中完成基本驗證  
2. **自訂驗證器**：額外的業務邏輯驗證  
3. **可組合規則**：依不同情境混合搭配  
4. **可延展框架**：易於新增規則且不需重構