# artifact-graph 規格說明

## 目的
待定 - 此文件由封存變更 add-artifact-graph-core 建立。封存後請更新目的說明。

## 需求
### 需求：載入 Schema
系統應從 schema 目錄內的 YAML schema 檔案載入 artifact graph 定義。

#### 場景：載入有效的 schema
- **當** schema 目錄中包含有效的 `schema.yaml` 檔案時
- **則** 系統回傳包含所有 artifacts 與相依關係的 ArtifactGraph

#### 場景：拒絕無效的 schema
- **當** schema YAML 檔案缺少必要欄位時
- **則** 系統拋出含有描述性訊息的錯誤

#### 場景：偵測循環相依
- **當** schema 含有循環的 artifact 相依關係時
- **則** 系統拋出列出循環中 artifact ID 的錯誤

#### 場景：無效的相依參考
- **當** artifact 的 `requires` 陣列參考不存在的 artifact ID 時
- **則** 系統拋出指出該無效參考的錯誤

#### 場景：拒絕重複的 artifact ID
- **當** schema 含有多個相同 ID 的 artifact 時
- **則** 系統拋出指出重複 ID 的錯誤

#### 場景：找不到 schema 目錄
- **當** 嘗試解析無對應目錄的 schema 名稱時
- **則** 系統拋出列出可用 schema 的錯誤

### 需求：建置順序計算
系統應計算出 artifact 的有效拓撲建置順序。

#### 場景：線性相依鏈
- **當** artifacts 形成線性鏈（A → B → C）
- **則** getBuildOrder() 回傳 [A, B, C]

#### 場景：鑽石形相依
- **當** artifacts 形成鑽石形（A → B、A → C、B → D、C → D）
- **則** getBuildOrder() 保證 A 在 B 和 C 前，D 最後

#### 場景：獨立 artifacts
- **當** artifacts 之間沒有相依關係
- **則** getBuildOrder() 以穩定順序回傳它們

### 需求：狀態檢測
系統應透過掃描檔案系統偵測 artifact 完成狀態。

#### 場景：簡單檔案存在
- **當** artifact 產生 "proposal.md" 並且該檔案存在
- **則** 該 artifact 被標記為已完成

#### 場景：簡單檔案缺失
- **當** artifact 產生 "proposal.md" 但檔案不存在
- **則** 該 artifact 不被標記為已完成

#### 場景：符合 glob 樣式且有檔案
- **當** artifact 產生 "specs/*.md" 且 specs/ 目錄內有 .md 檔案
- **則** 該 artifact 被標記為已完成

#### 場景：符合 glob 樣式但無檔案
- **當** artifact 產生 "specs/*.md" 且 specs/ 目錄空或不存在
- **則** 該 artifact 不被標記為已完成

#### 場景：缺少變更目錄
- **當** 變更目錄不存在
- **則** 所有 artifact 均標記為未完成（空狀態）

### 需求：就緒 artifact 查詢
系統應依據相依完成狀態判斷哪些 artifact 已準備好建立。

#### 場景：根 artifact 初始時就緒
- **當** 尚無 artifact 完成時
- **則** getNextArtifacts() 回傳無相依關係的 artifact

#### 場景：相依完成 artefact 就緒
- **當** artifact 的所有相依皆完成時
- **則** getNextArtifacts() 包含該 artifact

#### 場景：封鎖中 artifact 被排除
- **當** artifact 有未完成的相依
- **則** getNextArtifacts() 不包含該 artifact

### 需求：完成檢查
系統應判斷整個 artifact graph 是否全部完成。

#### 場景：全部完成
- **當** graph 中所有 artifact 都在完成集合內
- **則** isComplete() 回傳 true

#### 場景：部分完成
- **當** graph 中部分 artifact 未完成
- **則** isComplete() 回傳 false

### 需求：封鎖查詢
系統應識別被封鎖的 artifact 並回傳所有未達成的相依。

#### 場景：由單一相依封鎖
- **當** artifact B 需要 artifact A，且 A 未完成
- **則** getBlocked() 回傳 `{ B: ['A'] }`

#### 場景：由多個相依封鎖
- **當** artifact C 需要 A 和 B，且只有 A 完成
- **則** getBlocked() 回傳 `{ C: ['B'] }`

#### 場景：所有相依皆未完成封鎖
- **當** artifact C 需要 A 和 B，且皆未完成
- **則** getBlocked() 回傳 `{ C: ['A', 'B'] }`

### 需求：Schema 目錄結構
系統應支援包含共置範本的自包含 schema 目錄。

#### 場景：含範本的 schema
- **當** schema 目錄同時包含 `schema.yaml` 與 `templates/` 子目錄
- **則** artifacts 可相對於 schema 的 templates 目錄參考範本

#### 場景：使用者 schema 覆寫
- **當** `${XDG_DATA_HOME}/openspec/schemas/<name>/` 存在使用者 schema 目錄
- **則** 系統使用該目錄覆寫內建版本

#### 場景：內建 schema 備援
- **當** 無使用者覆寫的 schema
- **則** 系統使用套件內建的 schema 目錄

#### 場景：列出可用 schema
- **當** 列出 schema 時
- **則** 系統從使用者與套件目錄皆回傳 schema 名稱列表