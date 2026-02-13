# CLI 更新規範增量

## 修改後需求

### 需求：斜線指令更新
更新指令應刷新已設定工具的現有斜線指令檔案，且不建立新的檔案，並確保 OpenCode 之 archive 指令接受變更 ID 參數。

#### 情境：更新 OpenCode 的斜線指令
- **當** `.opencode/command/` 資料夾中包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共用模板刷新每個檔案
- **且** 確保模板包含該工作流程階段的相關指示
- **且** 確保 archive 指令在前置欄位包含 `$ARGUMENTS` 佔位符以接受變更 ID 參數

### 需求：Archive 指令參數支援
archive 斜線指令模板應支援可選的變更 ID 參數，適用於支援 `$ARGUMENTS` 佔位符的工具。

#### 情境：帶有變更 ID 參數的 archive 指令
- **當** 使用者以 `/openspec:archive <change-id>` 呼叫，且帶有變更 ID
- **則** 模板應指示 AI 針對 `openspec list` 驗證提供的變更 ID 是否有效
- **且** 若有效，使用該變更 ID 進行封存
- **且** 若無效，則快速失敗

#### 情境：無參數的 archive 指令（向下相容）
- **當** 使用者呼叫 `/openspec:archive` 未提供變更 ID
- **則** 模板應指示 AI 從上下文或執行 `openspec list` 辨識變更 ID
- **且** 繼續執行既有行為（保持向下相容）

#### 情境：OpenCode archive 模板產生
- **當** 產生 OpenCode archive 斜線指令檔案
- **則** 在前置欄位中包含 `$ARGUMENTS` 佔位符
- **且** 以清晰結構包裹，如：
  ```
  <ChangeId>
    $ARGUMENTS
  </ChangeId>
  ```
  以明確表示預期參數
- **且** 在模板主體中包含驗證變更 ID 有效性的步驟