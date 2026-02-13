## 1. 核心設定系統

- [x] 1.1 建立 `src/core/project-config.ts` 並使用 Zod 定義 ProjectConfigSchema（供文件與型別推斷）
- [x] 1.2 實作 `readProjectConfig()`，採用 Zod 的 `safeParse()` 進行逐欄位容錯解析
- [x] 1.3 支援 .yaml 與 .yml 副檔名（優先使用 .yaml）
- [x] 1.4 對 context 欄位加入 50KB 的硬性大小限制，並附加大小檢查與警告
- [x] 1.5 實作 `validateConfigRules()`，驗證 artifact IDs 是否符合 schema（在載入指令時呼叫）
- [x] 1.6 實作 `suggestSchemas()` 以 Levenshtein 距離模糊比對，提供友善錯誤訊息建議
- [x] 1.7 新增容錯解析單元測試（部分設定檔、欄位錯誤採用 Zod safeParse）
- [x] 1.8 新增 context 大小限制單元測試
- [x] 1.9 新增 .yml / .yaml 優先權單元測試
- [x] 1.10 新增拼寫錯誤的模糊 schema 比對單元測試

## 2. 架構解析整合

- [x] 2.1 更新 `src/utils/change-metadata.ts` 中的 `resolveSchemaForChange()`，增加檢查專案設定（為第三優先）
- [x] 2.2 更新 `src/utils/change-utils.ts` 中的 `createNewChange()`，使用 config schema 預設
- [x] 2.3 新增架構解析優先權整合測試（CLI → change metadata → config → 預設）
- [x] 2.4 新增專案本地 schema 名稱於 config 中的測試
- [x] 2.5 新增找不到 schema 的錯誤處理測試，包含建議提示

## 3. Context 與 Rules 注入

- [x] 3.1 更新 `src/core/artifact-graph/instruction-loader.ts` 的 `loadInstructions()`，注入 context 到所有 artifact
- [x] 3.2 加入規則注入邏輯，只針對符合的 artifact，並提供 XML 標籤與條列格式
- [x] 3.3 在載入指令時加入驗證，檢查規則內的 artifact IDs
- [x] 3.4 實作 session 級別的警告快取，避免重複發出同樣驗證警告
- [x] 3.5 實作正確排序： `<context>` → `<rules>` → `<template>`
- [x] 3.6 保留多行字串與特殊字元，不進行跳脫
- [x] 3.7 新增 context 注入的單元測試（有、無、多行、特殊字元）
- [x] 3.8 新增 rules 注入的單元測試（符合 artifact、不符、空陣列、多個 artifact）
- [x] 3.9 新增驗證時機的單元測試（指令載入時警告，不在 config 載入時）
- [x] 3.10 新增警告去重的單元測試（同一警告於 session 只顯示一次）
- [x] 3.11 新增整合測試，驗證指令輸出包含 context + rules + template

## 4. 互動式設定建立

- [x] 4.1 在 package.json 新增 @inquirer/prompts 相依
- [x] 4.2 建立 `src/core/config-prompts.ts`，定義 ConfigPromptResult 介面
- [x] 4.3 實作 `promptForConfig()` 函式，包含架構選擇提示
- [x] 4.4 增加多行 context 輸入提示，附範例及跳過選項
- [x] 4.5 每個 artifact 規則提示加入勾選框與逐行輸入
- [x] 4.6 實作 YAML 序列化，支援多行字串格式化
- [x] 4.7 新增提示錯誤的驗證與重試邏輯

## 5. 實驗性設置整合

- [x] 5.1 更新 `src/commands/artifact-workflow.ts` 中的 `artifactExperimentalSetupCommand()`，檢查現有 config
- [x] 5.2 在技能/指令建立後新增設定建立段落，包含標頭與說明
- [x] 5.3 整合 `promptForConfig()` 呼叫及流程控制
- [x] 5.4 新增 Ctrl+C (ExitPromptError) 處理 — 記錄取消訊息，繼續執行設置（非致命）
- [x] 5.5 將建立的 config 寫入 `openspec/config.yaml`，使用 YAML stringify
- [x] 5.6 顯示成功摘要，包含路徑、架構、context 行數、rules 數量
- [x] 5.7 顯示使用範例與 git commit 建議
- [x] 5.8 處理已存在 config 案例，顯示跳過訊息與手動更新指示
- [x] 5.9 新增檔案寫入錯誤處理，提供備用建議
- [x] 5.10 新增取消行為測試（保留技能/指令，未建立 config）

## 6. 測試與文件

- [x] 6.1 新增端對端測試：執行實驗設置 → 建立 config → 建立變更 → 驗證所用架構
- [x] 6.2 新增端對端測試：建立 config → 取得指令 → 驗證 context 與 rules 注入
- [x] 6.3 測試向後相容性：既有變更可無 config 運作
- [x] 6.4 測試 config 變更即時反映（無陳舊快取）
- [x] 6.5 新增效能基準：測量一般尺寸 config（1KB context）讀取時間
- [x] 6.6 新增效能基準：測量大型 config（50KB context）讀取時間
- [x] 6.7 新增效能基準：測量單一命令內重複讀取效能
- [x] 6.8 記錄基準結果並決定是否需要快取（目標：典型 <10ms，可接受 <50ms）
- [x] 6.9 若基準未達標：實作基於 mtime 的快取及快取失效機制
- [x] 6.10 更新 README 或文件，加入 config 功能範例及架構說明
- [x] 6.11 文件說明不同架構常見的 artifact IDs
- [x] 6.12 新增 config 驗證錯誤排解章節