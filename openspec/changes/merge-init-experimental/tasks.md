## 1. 傳統檢測與清理模組

- [x] 1.1 建立 `src/core/legacy-cleanup.ts`，內含所有傳統遺留物件型態的檢測函式
- [x] 1.2 實作 `detectLegacyConfigFiles()` - 檢查含有 OpenSpec 標記的設定檔
- [x] 1.3 實作 `detectLegacySlashCommands()` - 檢查舊有 `/openspec:*` 指令目錄
- [x] 1.4 實作 `detectLegacyStructureFiles()` - 檢查 AGENTS.md（project.md 另行偵測於訊息中）
- [x] 1.5 實作 `removeMarkerBlock()` - 從檔案中精準移除 OpenSpec 標記區塊
- [x] 1.6 實作 `cleanupLegacyArtifacts()` - 以適當邊緣狀況處理來協調移除（會保留 project.md）
- [x] 1.7 實作針對 project.md 的遷移提示輸出 - 顯示訊息提示使用者遷移至 config.yaml
- [x] 1.8 為傳統檢測與清理函式新增單元測試

## 2. 重寫初始化指令

- [x] 2.1 使用 experimental 的方法取代 `src/core/init.ts` 的原有實作
- [x] 2.2 引入並使用 `src/ui/welcome-screen.ts` 中的動畫歡迎畫面
- [x] 2.3 引入並使用 `src/prompts/searchable-multi-select.ts` 中的可搜尋多選
- [x] 2.4 在初始化流程開始時整合傳統遺留物檢測
- [x] 2.5 新增 Y/N 提示以確認是否進行傳統清理
- [x] 2.6 使用現有 `skill-templates.ts` 來產生技能
- [x] 2.7 使用現有 `command-generation/` 介面產生斜線指令
- [x] 2.8 建立 `openspec/config.yaml` 並載入預設架構
- [x] 2.9 更新成功輸出以符合新流程（技能、/opsx:* 指令）
- [x] 2.10 新增 `--force` 旗標，在非互動模式跳過傳統清理提示

## 3. 移除傳統程式碼

- [x] 3.1 刪除 `src/core/configurators/` 目錄（ToolRegistry 以及所有設定產生器）
- [x] 3.2 刪除 `src/core/templates/slash-command-templates.ts`
- [x] 3.3 刪除 `src/core/templates/claude-template.ts`
- [x] 3.4 刪除 `src/core/templates/cline-template.ts`
- [x] 3.5 刪除 `src/core/templates/costrict-template.ts`
- [x] 3.6 刪除 `src/core/templates/agents-template.ts`
- [x] 3.7 刪除 `src/core/templates/agents-root-stub.ts`
- [x] 3.8 刪除 `src/core/templates/project-template.ts`
- [x] 3.9 刪除 `src/commands/experimental/` 目錄
- [x] 3.10 更新 `src/core/templates/index.ts`，移除刪除的匯出
- [x] 3.11 刪除移除模組相關的測試檔案（wizard.ts）

## 4. 更新 CLI 註冊

- [x] 4.1 更新 `src/cli/index.ts`，移除 `registerArtifactWorkflowCommands()` 呼叫
- [x] 4.2 保留 experimental 子指令（status、instructions、schemas 等）但直接註冊
- [x] 4.3 移除保留子指令的「[Experimental]」標籤
- [x] 4.4 新增隱藏的 `experimental` 指令作為 `init` 的別名

## 5. 更新相關指令

- [x] 5.1 更新 `openspec update` 指令，改為刷新技能/指令而非設定檔
- [x] 5.2 移除 update 指令中設定檔刷新邏輯
- [x] 5.3 新增技能刷新邏輯到 update 指令

## 6. 測試與驗證

- [x] 6.1 新增初始化新流程的整合測試（全新安裝）
- [x] 6.2 新增傳統檢測與清理的整合測試
- [x] 6.3 新增 extend 模式（重複執行 init）的整合測試
- [x] 6.4 測試非互動模式下使用 `--tools` 旗標
- [x] 6.5 測試 CI 環境使用的 `--force` 旗標
- [x] 6.6 驗證跨平台路徑處理（整體採用 path.join）
- [x] 6.7 執行完整測試套件並修復所有錯誤測試

## 7. 文件與清理

- [x] 7.1 更新 README 以反映新初始化行為（基於技能的流程可自我說明）
- [x] 7.2 在任務檔案中記錄重大更新以供發布說明
- [x] 7.3 移除所有被遺棄的匯入與引用（確認無遺漏）
- [x] 7.4 執行程式碼檢查器並修正問題（通過）