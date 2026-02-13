## 背景

這是 artifact tracker 概念驗證的 Slice 2。目標是提供以程式化方式建立更改資料夾的工具。

**目前狀態：** 無法程式化建立更改。使用者必須手動建立資料夾。

**預期狀態：** 具備更改建立與名稱驗證的工具函式。

## 目標 / 非目標

### 目標
- **新增** `createChange()` 函式以建立更改資料夾
- **新增** `validateChangeName()` 函式用於 kebab-case 格式驗證
- **支援** 自動化（Claude 指令、腳本）建立更改

### 非目標
- 重構現有 CLI 指令（其執行正常）
- 建立抽象層或管理類別
- 變更 `ListCommand` 或 `ChangeCommand` 的運作邏輯

## 決策

### 決策 1：簡單工具函式

**選擇**：將函式加入 `src/utils/change-utils.ts` — 不使用類別。

```typescript
// src/utils/change-utils.ts

export function validateChangeName(name: string): { valid: boolean; error?: string }

export async function createChange(
  projectRoot: string,
  name: string
): Promise<void>
```

**原因**：
- 簡單且無抽象額外負擔
- 易於測試
- 使用時便於匯入
- 符合現有 `src/utils/` 的工具模式

**考慮過的替代方案**：
- ChangeManager 類：取消 — 兩個函式不需這麼複雜
- 加入現有指令：取消 — 會混淆 CLI 與可重用邏輯

### 決策 2：kebab-case 驗證規則

**選擇**：使用正則表達式 `^[a-z][a-z0-9]*(-[a-z0-9]+)*$` 驗證名稱

有效範例：`add-auth`、`refactor-db`、`add-feature-2`、`refactor`  
無效範例：`Add-Auth`、`add auth`、`add_auth`、`-add-auth`、`add-auth-`、`add--auth`

**原因**：
- 檔案系統安全（無特殊字元）
- URL 安全（方便未來網頁 UI 使用）
- 與專案現有變更命名規則一致

## 檔案變更

### 新增檔案
- `src/utils/change-utils.ts` - 工具函式
- `src/utils/change-utils.test.ts` - 單元測試

### 修改檔案
- 無

## 風險 / 折衷

| 風險              | 對應措施               |
|-------------------|------------------------|
| 函式可能未涵蓋所有使用情境 | 先從簡單著手，必要時擴充 |
| 未來命名衝突         | 使用明確且具體函式名稱       |