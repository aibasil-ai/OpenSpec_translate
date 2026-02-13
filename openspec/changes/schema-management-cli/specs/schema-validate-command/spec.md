## 新增需求

### 需求：Schema 驗證檢查 schema 結構
CLI 應提供 `openspec schema validate [name]` 指令，用來驗證 schema 配置並回報錯誤。

#### 情境：驗證指定 schema
- **當** 使用者執行 `openspec schema validate my-workflow`
- **則** 系統依解析順序定位 schema
- **並且** 依照 Zod 類型驗證 `schema.yaml`
- **並且** 顯示驗證結果（有效或錯誤清單）

#### 情境：驗證所有專案 schema
- **當** 使用者執行 `openspec schema validate`（不帶名稱）
- **則** 系統驗證 `openspec/schemas/` 內所有 schema
- **並且** 顯示各 schema 驗證結果
- **並且** 若有任一 schema 不合法，則以非零狀態碼退出

#### 情境：找不到 schema
- **當** 使用者執行 `openspec schema validate nonexistent`
- **則** 系統顯示找不到該 schema 的錯誤訊息
- **並且** 以非零狀態碼退出

### 需求：Schema 驗證檢查 YAML 語法
CLI 應報告 YAML 解析錯誤，並在可能情況下顯示行號。

#### 情境：YAML 語法錯誤
- **當** 使用者執行 `openspec schema validate my-workflow`，且 `schema.yaml` 含語法錯誤
- **則** 系統顯示 YAML 解析錯誤與行號
- **並且** 以非零狀態碼退出

#### 情境：YAML 合法但缺少必填欄位
- **當** `schema.yaml` 為合法 YAML，卻缺少 `name` 欄位
- **則** 顯示 Zod 驗證錯誤指出缺少必填欄位
- **並且** 明確標識缺少的欄位名稱

### 需求：Schema 驗證檢查範本檔案存在性
CLI 應核對 artifacts 參考的所有範本檔案是否存在。

#### 情境：缺少範本檔案
- **當** artifact 參考了 `template: proposal.md`，但該檔案不在 schema 目錄內
- **則** 系統回報錯誤：「Template file 'proposal.md' not found for artifact 'proposal'」
- **並且** 以非零狀態碼退出

#### 情境：所有範本皆存在
- **當** 所有 artifact 範本皆存在
- **則** 系統報告範本有效
- **並且** 範本存在性包含在驗證摘要中

### 需求：Schema 驗證檢查依賴關係圖
CLI 應驗證 artifact 依賴形成有效的有向無環圖（DAG）。

#### 情境：有效的依賴關係圖
- **當** artifact 依賴關係形成有效的 DAG（如 tasks → specs → proposal）
- **則** 系統報告依賴關係圖有效

#### 情境：偵測到循環依賴
- **當** artifact A 依賴 B，且 artifact B 依賴 A
- **則** 系統報告循環依賴錯誤
- **並且** 指出參與循環的 artifacts
- **並且** 以非零狀態碼退出

#### 情境：未知依賴參考
- **當** artifact 依賴 `nonexistent-artifact`
- **則** 系統報告錯誤：「Artifact 'x' requires unknown artifact 'nonexistent-artifact'」
- **並且** 以非零狀態碼退出

### 需求：Schema 驗證輸出 JSON 格式
CLI 應支援 `--json` 參數以輸出機器可讀的驗證結果。

#### 情境：有效 schema 的 JSON 輸出
- **當** 使用者執行 `openspec schema validate my-workflow --json` 且 schema 合法
- **則** 系統輸出包含 `valid: true`、`name` 和 `path` 欄位的 JSON

#### 情境：無效 schema 的 JSON 輸出
- **當** 使用者執行 `openspec schema validate my-workflow --json` 且 schema 有錯誤
- **則** 系統輸出包含 `valid: false` 及 `issues` 陣列的 JSON
- **且** 每個問題包含 `level`、`path` 和 `message` 欄位
- **且** 格式符合既有 `openspec validate` 輸出結構

### 需求：Schema 驗證支援詳細模式
CLI 應支援 `--verbose` 參數，顯示詳細驗證資訊。

#### 情境：詳細輸出顯示所有檢查
- **當** 使用者執行 `openspec schema validate my-workflow --verbose`
- **則** 系統逐項顯示驗證流程
- **並且** 顯示 YAML 解析、Zod 驗證、範本存在性、依賴關係圖的通過/失敗狀態