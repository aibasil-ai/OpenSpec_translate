# 實作順序與依賴關係

## 必須遵守的實作順序

由於彼此間有依賴關係，下列變更必須依此特定順序實作：

### 第一階段：基礎建設
**1. add-zod-validation**（無依賴）
- 建立所有核心 schema（RequirementSchema、ScenarioSchema、SpecSchema、ChangeSchema、DeltaSchema）
- 實作 Markdown 解析器工具
- 實作驗證基礎建設與規則
- 建立各指令共用的驗證模式
- 必須優先完成

### 第二階段：變更指令
**2. add-change-commands**（依賴：add-zod-validation）
- 從 zod 驗證導入 ChangeSchema 與 DeltaSchema
- 重用 Markdown 解析器工具
- 實作內建驗證功能的變更指令
- 使用驗證基礎建設於變更的 validate 子指令
- 需等待 schema 與驗證功能完成後才可開始

### 第三階段：規格指令
**3. add-spec-commands**（依賴：add-zod-validation、add-change-commands）
- 從 zod 驗證導入 RequirementSchema、ScenarioSchema、SpecSchema
- 重用 Markdown 解析器工具
- 實作內建驗證功能的規格指令
- 使用驗證基礎建設於規格的 validate 子指令
- 建基於變更指令確立的模式

## 依賴關係圖
```
add-zod-validation
    ↓
add-change-commands
    ↓
add-spec-commands
```

## 主要依賴

### 共享程式碼依賴
1. **Schema**：所有 schema 皆在 add-zod-validation 建立，由兩個指令實作共用
2. **驗證**：驗證基礎建設由 add-zod-validation 建立，兩指令皆整合使用
3. **解析器**：Markdown 解析工具由 add-zod-validation 建立，兩指令皆使用

### 檔案依賴
- `src/core/schemas/*.schema.ts`（由 add-zod-validation 建立）→ 兩指令皆有引用
- `src/core/validation/validator.ts`（由 add-zod-validation 建立）→ 兩指令皆使用
- `src/core/parsers/markdown-parser.ts`（由 add-zod-validation 建立）→ 兩指令皆使用

## 實作注意事項

### 給開發人員
1. 每階段必須完全完成後，再進入下一階段
2. 每階段完成後執行測試確保穩定
3. 傳統的 `list` 指令持續保持功能正常

### 給 CI/CD
1. 各項變更可獨立驗證
2. 每階段後應執行整合測試
3. 第三階段結束後須進行完整系統測試

### 平行作業機會
各階段內可以下列方式平行進行：
- **第一階段**：Schema 設計、驗證規則與解析器實作可併行
- **第二階段**：變更指令功能開發與舊系統相容性調整可併行
- **第三階段**：規格指令功能開發與最終整合可併行