## 新增需求

### 需求：載入 Schema
系統必須從 YAML schema 檔案載入 artifact 圖形定義。

#### 場景：成功載入有效的 schema
- **當** 提供有效的 YAML schema 檔案
- **則** 系統回傳包含所有 artifacts 和相依關係的 ArtifactGraph

#### 場景：拒絕無效的 schema
- **當** YAML schema 檔案缺少必要欄位
- **則** 系統會丟出含描述性錯誤訊息的錯誤

#### 場景：偵測到循環相依
- **當** schema 包含循環 artifact 相依關係
- **則** 系統會丟出列出循環中 artifact ID 的錯誤

#### 場景：相依參照無效
- **當** artifact 的 `requires` 陣列參照不存在的 artifact ID
- **則** 系統會丟出錯誤，指出無效的參照

#### 場景：拒絕重複的 artifact ID
- **當** schema 中包含多個相同 ID 的 artifacts
- **則** 系統會丟出標示重複的錯誤

### 需求：計算建置順序
系統必須計算 artifact 的有效拓撲建置順序。

#### 場景：線性相依鏈
- **當** artifacts 形成線性鏈（A → B → C）
- **則** getBuildOrder() 回傳 [A, B, C]

#### 場景：鑽石型相依
- **當** artifacts 形成鑽石形（A → B, A → C, B → D, C → D）
- **則** getBuildOrder() 保證 A 在 B、C 之前，D 最後

#### 場景：獨立 artifacts
- **當** artifacts 無相依關係
- **則** getBuildOrder() 以穩定順序回傳它們

### 需求：狀態偵測
系統必須透過掃描檔案系統偵測 artifact 的完成狀態。

#### 場景：簡單檔案存在
- **當** artifact 產生 "proposal.md"，且檔案存在
- **則** 該 artifact 標記為已完成

#### 場景：簡單檔案缺失
- **當** artifact 產生 "proposal.md"，且檔案不存在
- **則** 該 artifact 不標記為已完成

#### 場景：符合 glob 模式且有檔案
- **當** artifact 產生 "specs/*.md"，且 specs/ 目錄中有 .md 檔案
- **則** 該 artifact 標記為已完成

#### 場景：符合 glob 模式但無檔案
- **當** artifact 產生 "specs/*.md"，且 specs/ 目錄空或不存在
- **則** 該 artifact 不標記為已完成

#### 場景：變更目錄缺失
- **當** 變更目錄不存在
- **則** 所有 artifact 標記為未完成（空狀態）

### 需求：已準備 Artifact 查詢
系統必須依相依完成情況判斷哪些 artifacts 已準備好可建立。

#### 場景：根 artifact 初始就可用
- **當** 無任何 artifact 完成
- **則** getNextArtifacts() 回傳無相依的 artifacts

#### 場景：相依完成後 artifact 準備好
- **當** artifact 的所有相依都已完成
- **則** getNextArtifacts() 包含該 artifact

#### 場景：被阻擋的 artifact 不列入
- **當** artifact 有未完成的相依
- **則** getNextArtifacts() 不包含該 artifact

### 需求：完成狀態檢查
系統必須判斷 artifact 圖形中的所有 artifact 是否都已完成。

#### 場景：全部完成
- **當** 圖中所有 artifact 都在已完成集合中
- **則** isComplete() 回傳 true

#### 場景：部分完成
- **當** 圖中部分 artifact 尚未完成
- **則** isComplete() 回傳 false

### 需求：被阻擋查詢
系統必須找出被阻擋的 artifacts 並回傳它們所有未滿足的相依。

#### 場景：artifact 被單一相依阻擋
- **當** artifact B 需要 artifact A，且 A 未完成
- **則** getBlocked() 回傳 `{ B: ['A'] }`

#### 場景：artifact 被多重相依阻擋
- **當** artifact C 需要 A 和 B，且只有 A 已完成
- **則** getBlocked() 回傳 `{ C: ['B'] }`

#### 場景：artifact 被所有相依阻擋
- **當** artifact C 需要 A 和 B，且兩者都未完成
- **則** getBlocked() 回傳 `{ C: ['A', 'B'] }`