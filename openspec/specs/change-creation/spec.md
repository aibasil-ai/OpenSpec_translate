# change-creation 規範

## 目的
提供程式化工具以建立與驗證 OpenSpec 變更目錄。

## 要求
### 要求：變更建立
系統應提供函式以程式化方式建立新的變更目錄。

#### 情境：建立變更
- **當** 呼叫 `createChange(projectRoot, 'add-auth')`
- **則** 系統建立 `openspec/changes/add-auth/` 目錄

#### 情境：重複變更被拒絕
- **當** 呼叫 `createChange(projectRoot, 'add-auth')` 且 `openspec/changes/add-auth/` 已存在時
- **則** 系統拋出錯誤，指出該變更已存在

#### 情境：必要時建立父目錄
- **當** 呼叫 `createChange(projectRoot, 'add-auth')` 且 `openspec/changes/` 不存在時
- **則** 系統建立包含父目錄的完整路徑

#### 情境：拒絕無效變更名稱
- **當** 呼叫 `createChange(projectRoot, 'Add Auth')`，且名稱無效時
- **則** 系統拋出驗證錯誤

### 要求：變更名稱驗證
系統應驗證變更名稱符合 kebab-case 命名規範。

#### 情境：接受有效的 kebab-case 名稱
- **當** 驗證像是 `add-user-auth` 的變更名稱
- **則** 驗證結果為 `{ valid: true }`

#### 情境：接受數字後綴
- **當** 驗證像是 `add-feature-2` 的變更名稱
- **則** 驗證結果為 `{ valid: true }`

#### 情境：接受單字名稱
- **當** 驗證像是 `refactor` 的變更名稱
- **則** 驗證結果為 `{ valid: true }`

#### 情境：拒絕大寫字元
- **當** 驗證像是 `Add-Auth` 的變更名稱
- **則** 驗證結果為 `{ valid: false, error: "..." }`

#### 情境：拒絕空白字元
- **當** 驗證像是 `add auth` 的變更名稱
- **則** 驗證結果為 `{ valid: false, error: "..." }`

#### 情境：拒絕底線
- **當** 驗證像是 `add_auth` 的變更名稱
- **則** 驗證結果為 `{ valid: false, error: "..." }`

#### 情境：拒絕特殊字元
- **當** 驗證像是 `add-auth!` 的變更名稱
- **則** 驗證結果為 `{ valid: false, error: "..." }`

#### 情境：拒絕開頭連字號
- **當** 驗證像是 `-add-auth` 的變更名稱
- **則** 驗證結果為 `{ valid: false, error: "..." }`

#### 情境：拒絕尾端連字號
- **當** 驗證像是 `add-auth-` 的變更名稱
- **則** 驗證結果為 `{ valid: false, error: "..." }`

#### 情境：拒絕連續連字號
- **當** 驗證像是 `add--auth` 的變更名稱
- **則** 驗證結果為 `{ valid: false, error: "..." }`