## 為什麼

沒有程式化的方式來建立新的變更目錄。用戶必須手動：
1. 建立 `openspec/changes/<name>/` 目錄
2. 建立 `proposal.md` 文件
3. 希望命名正確

此流程容易出錯且阻礙自動化（例如：Claude 指令、腳本）。

**本提案新增：**
1. `createChange(projectRoot, name)` - 程式化建立變更目錄
2. `validateChangeName(name)` - 強制執行 kebab-case 命名規則

## 變更內容

### 新增工具函式

| 函式名稱 | 說明 |
|----------|------|
| `createChange(projectRoot, name)` | 建立 `openspec/changes/<name>/` 目錄 |
| `validateChangeName(name)` | 回傳 `{ valid: boolean; error?: string }` |

### 名稱驗證規則

模式：`^[a-z][a-z0-9]*(-[a-z0-9]+)*$`

| 有效範例 | 無效範例 |
|----------|----------|
| `add-auth` | `Add-Auth`（大寫字母） |
| `refactor-db` | `add auth`（空白） |
| `add-feature-2` | `add_auth`（底線） |
| `refactor` | `-add-auth`（前置連字號） |

### 檔案位置

新檔案：`src/utils/change-utils.ts`

簡單工具函式 — 無類別，無抽象層。

## 影響面

- **影響規範**: 無
- **影響程式碼**: 無（僅新增工具）
- **新增檔案**: `src/utils/change-utils.ts`
- **破壞性變更**: 無