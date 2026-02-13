# instruction-loader 規格說明

## 目的
instruction-loader 從 schema 目錄載入指令範本，驗證並以變更上下文和依賴狀態等參數進行豐富，並將其提供給下游服務使用，包括範本擷取、參數替換與豐富。

## 需求
### 需求：範本載入
系統應從 schema 目錄載入範本。

#### 場景：從 schema 目錄載入範本
- **當** 呼叫 `loadTemplate(schemaName, templatePath)`
- **則** 系統從 `schemas/<schemaName>/templates/<templatePath>` 載入該範本

#### 場景：找不到範本檔案
- **當** 範本檔案在該 schema 的 templates 目錄不存在
- **則** 系統拋出包含範本路徑的錯誤

### 需求：變更上下文載入
系統應載入結合圖形與完成狀態的變更上下文。

#### 場景：載入已存在變更的上下文
- **當** 呼叫 `loadChangeContext(projectRoot, changeName)`，變更存在時
- **則** 系統回傳包含圖形、完成集合、schema 名稱及變更資訊的上下文

#### 場景：使用自訂 schema 載入上下文
- **當** 呼叫 `loadChangeContext(projectRoot, changeName, schemaName)`
- **則** 系統使用指定的 schema，而非預設 schema

#### 場景：非存在變更目錄載入上下文
- **當** 呼叫 `loadChangeContext` 於不存在的變更目錄
- **則** 系統回傳完成集合為空的上下文

### 需求：範本豐富化
系統應以變更專屬上下文豐富範本。

#### 場景：納入 artifact 經驗資料
- **當** 為 artifact 產生指令時
- **則** 輸出包含變更名稱、artifact ID、schema 名稱與輸出路徑

#### 場景：納入依賴狀態
- **當** artifact 有依賴時
- **則** 輸出顯示各依賴及其完成狀態（完成/缺失）

#### 場景：納入被解鎖的 artifacts
- **當** 產生指令時
- **則** 輸出包含本 artifact 可解鎖哪些後續 artifacts

#### 場景：根 artifact 指示
- **當** artifact 無依賴
- **則** 依賴區塊註明此為根 artifact

### 需求：狀態格式化
系統應格式化變更狀態為可讀輸出。

#### 場景：所有 artifacts 已完成
- **當** 所有 artifacts 均已完成
- **則** 狀態顯示所有 artifact 為「完成(done)」

#### 場景：混合完成狀態
- **當** 部分 artifacts 已完成
- **則** 狀態顯示完成為「完成(done)」、就緒為「就緒(ready)」、阻塞為「阻塞(blocked)」

#### 場景：阻塞 artifact 詳細資訊
- **當** artifact 被阻塞時
- **則** 狀態顯示缺少哪些依賴

#### 場景：納入輸出路徑
- **當** 格式化狀態時
- **則** 每個 artifact 顯示其輸出路徑樣板