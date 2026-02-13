## 1. 型別定義
- [x] 1.1 建立 `src/core/artifact-graph/types.ts`，包含 Zod 架構 (`ArtifactSchema`, `SchemaYamlSchema`) 與透過 `z.infer<>` 推斷的型別
- [x] 1.2 定義執行時狀態用型別 `CompletedSet` (Set<string>)、`BlockedArtifacts` 與 `ArtifactGraphResult`

## 2. 架構解析器
- [x] 2.1 建立 `src/core/artifact-graph/schema.ts`，實作 YAML 載入與透過 `.safeParse()` 的 Zod 驗證
- [x] 2.2 實作依賴參考驗證（確保 `requires` 參考有效的 artifact ID）
- [x] 2.3 實作重複 artifact ID 偵測
- [x] 2.4 於載入架構時新增循環依賴偵測（錯誤格式："偵測到循環依賴：A → B → C → A"）

## 3. Artifact Graph 核心
- [x] 3.1 建立 `src/core/artifact-graph/graph.ts`，實作 ArtifactGraph 類別
- [x] 3.2 實作 `fromYaml(path)` —— 從 schema 檔案載入 graph
- [x] 3.3 實作 `getBuildOrder()` —— 使用 Kahn 演算法做拓撲排序
- [x] 3.4 實作 `getArtifact(id)` —— 取得單一 artifact 定義
- [x] 3.5 實作 `getAllArtifacts()` —— 列出所有 artifact

## 4. 狀態偵測
- [x] 4.1 建立 `src/core/artifact-graph/state.ts`，實作狀態偵測邏輯
- [x] 4.2 實作簡單路徑的檔案存在檢查
- [x] 4.3 實作多檔案的 glob 模式匹配
- [x] 4.4 實作 `detectCompleted(graph, changeDir)` —— 掃描檔案系統並回傳 CompletedSet
- [x] 4.5 遺漏 changeDir 時優雅處理（回傳空的 CompletedSet）

## 5. 就緒計算
- [x] 5.1 實作 `getNextArtifacts(graph, completed)` —— 找出所有依賴皆完成的 artifact
- [x] 5.2 實作 `isComplete(graph, completed)` —— 檢查是否所有 artifact 均已完成
- [x] 5.3 實作 `getBlocked(graph, completed)` —— 回傳 BlockedArtifacts 映射（artifact → 未達成的依賴）

## 6. 架構解析
- [x] 6.1 建立 `src/core/artifact-graph/resolver.ts`，實作 schema 解析邏輯
- [x] 6.2 在 `src/core/global-config.ts` 增加 `getGlobalDataDir()`（XDG_DATA_HOME 與跨平台備援）
- [x] 6.3 實作 `resolveSchema(name)` —— 先從全域資料夾 (`${XDG_DATA_HOME}/openspec/schemas/`) 載入，無則回退內建

## 7. 內建架構
- [x] 7.1 建立 `src/core/artifact-graph/schemas/spec-driven.yaml`（預設：proposal → specs → design → tasks）
- [x] 7.2 建立 `src/core/artifact-graph/schemas/tdd.yaml` （替代：tests → implementation → docs）

## 8. 整合
- [x] 8.1 建立 `src/core/artifact-graph/index.ts`，提供公開匯出

## 9. 測試
- [x] 9.1 測試：解析有效 schema YAML，回傳正確 artifact graph
- [x] 9.2 測試：解析無效 schema（欄位遺漏）拋出具描述性錯誤
- [x] 9.3 測試：重複的 artifact ID 拋錯
- [x] 9.4 測試：`requires` 參考無效 ID 拋錯，指出錯誤 ID
- [x] 9.5 測試：schema 有循環依賴時拋錯，列出循環路徑（例如 "A → B → C → A"）
- [x] 9.6 測試：計算建置順序返回正確拓撲排序（線性鏈）
- [x] 9.7 測試：計算建置順序正確處理菱形依賴
- [x] 9.8 測試：獨立的 artifact 以穩定順序回傳
- [x] 9.9 測試：空或遺漏 changeDir 回傳空 CompletedSet
- [x] 9.10 測試：檔案存在標記 artifact 已完成
- [x] 9.11 測試：glob 模式 specs/*.md 檔案存在時標記完成
- [x] 9.12 測試：glob 模式中空目錄不標記完成
- [x] 9.13 測試：getNextArtifacts 當無完成項目時只回傳根 artifact
- [x] 9.14 測試：全部依賴完成時，getNextArtifacts 包含該 artifact
- [x] 9.15 測試：getBlocked 回傳 artifact 與所有未滿足的依賴列表
- [x] 9.16 測試：isComplete() 在所有 artifact 完成時回傳 true
- [x] 9.17 測試：isComplete() 部分 artifact 未完成時回傳 false
- [x] 9.18 測試：schema 解析先找到全域覆蓋版再內建
- [x] 9.19 測試：schema 解析無全域時退回內建版本