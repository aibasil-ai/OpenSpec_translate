## 修改後的需求

### 需求：Schema 載入  
系統應從 schema 目錄下的 YAML schema 檔案中載入 artifact graph 定義。

#### 場景：載入有效的 schema  
- **當** schema 目錄包含有效的 `schema.yaml` 檔案  
- **則** 系統回傳包含所有 artifact 及相依關係的 ArtifactGraph

#### 場景：拒絕無效的 schema  
- **當** schema YAML 檔案缺少必要欄位  
- **則** 系統拋出帶有描述性訊息的錯誤

#### 場景：偵測到循環相依  
- **當** schema 包含循環的 artifact 相依  
- **則** 系統拋出列出循環 artifact ID 的錯誤

#### 場景：無效的相依參考  
- **當** artifact 的 `requires` 陣列參考不存在的 artifact ID  
- **則** 系統拋出辨識該無效參考的錯誤

#### 場景：拒絕重複的 artifact ID  
- **當** schema 中有多個相同 ID 的 artifact  
- **則** 系統拋出指出重複的錯誤

#### 場景：找不到 schema 目錄  
- **當** 解析的 schema 名稱無對應目錄時  
- **則** 系統拋出列出可用 schema 的錯誤

## 新增需求

### 需求：Schema 目錄結構  
系統應支援包含同目錄模板的自包含 schema 目錄。

#### 場景：含模板的 schema  
- **當** schema 目錄包含 `schema.yaml` 與 `templates/` 子目錄  
- **則** artifact 可以參考相對於該 schema templates 目錄的模板

#### 場景：使用者 schema 覆寫  
- **當** 於 `${XDG_DATA_HOME}/openspec/schemas/<name>/` 有 schema 目錄存在時  
- **則** 系統使用該目錄取代內建版本

#### 場景：內建 schema 後備方案  
- **當** 無使用者覆寫存在時  
- **則** 系統使用套件內建的 schema 目錄

#### 場景：列出可用 schema  
- **當** 列出 schemas 時  
- **則** 系統回傳使用者與套件目錄中所有 schema 名稱