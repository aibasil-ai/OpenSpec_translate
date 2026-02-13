## 新增需求

### 需求：變更建立
系統應提供一個函式，能程式化地建立新的變更目錄。

#### 情境：建立變更
- **當** 呼叫 `createChange(projectRoot, 'add-auth')`
- **則** 系統建立 `openspec/changes/add-auth/` 目錄

#### 情境：拒絕重複變更
- **當** 呼叫 `createChange(projectRoot, 'add-auth')` 且 `openspec/changes/add-auth/` 已存在
- **則** 系統擲回錯誤，指出變更已存在

#### 情境：需要時建立父目錄
- **當** 呼叫 `createChange(projectRoot, 'add-auth')` 且 `openspec/changes/` 不存在
- **則** 系統建立包含父目錄的完整路徑

#### 情境：拒絕不合法的變更名稱
- **當** 呼叫 `createChange(projectRoot, 'Add Auth')` 並帶入不合法名稱
- **則** 系統擲回驗證錯誤

### 需求：變更名稱驗證
系統應驗證變更名稱符合 kebab-case 命名規範。

#### 情境：接受有效的 kebab-case 名稱
- **當** 驗證變更名稱如 `add-user-auth`
- **則** 驗證結果回傳 `{ valid: true }`

#### 情境：接受數字後綴
- **當** 驗證變更名稱如 `add-feature-2`
- **則** 驗證結果回傳 `{ valid: true }`

#### 情境：接受單一字詞
- **當** 驗證變更名稱如 `refactor`
- **則** 驗證結果回傳 `{ valid: true }`

#### 情境：拒絕大寫字元
- **當** 驗證變更名稱如 `Add-Auth`
- **則** 驗證結果回傳 `{ valid: false, error: "..." }`

#### 情境：拒絕空格
- **當** 驗證變更名稱如 `add auth`
- **則** 驗證結果回傳 `{ valid: false, error: "..." }`

#### 情境：拒絕底線
- **當** 驗證變更名稱如 `add_auth`
- **則** 驗證結果回傳 `{ valid: false, error: "..." }`

#### 情境：拒絕特殊字元
- **當** 驗證變更名稱如 `add-auth!`
- **則** 驗證結果回傳 `{ valid: false, error: "..." }`

#### 情境：拒絕前導連字號
- **當** 驗證變更名稱如 `-add-auth`
- **則** 驗證結果回傳 `{ valid: false, error: "..." }`

#### 情境：拒絕尾端連字號
- **當** 驗證變更名稱如 `add-auth-`
- **則** 驗證結果回傳 `{ valid: false, error: "..." }`

#### 情境：拒絕連續連字號
- **當** 驗證變更名稱如 `add--auth`
- **則** 驗證結果回傳 `{ valid: false, error: "..." }`