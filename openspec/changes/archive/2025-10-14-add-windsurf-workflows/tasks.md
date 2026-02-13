## 1. CLI 連接
- [x] 1.1 在 `openspec init` 的可選 AI 工具中加入 Windsurf，包含「已配置」的偵測。
- [x] 1.2 註冊 `WindsurfSlashCommandConfigurator`，寫入工作流程至 `.windsurf/workflows/` 並確保該目錄存在。
- [x] 1.3 確保在選擇 winds 時，`openspec update` 會拉取 Windsurf 配置器，且當檔案不存在時跳過創建。

## 2. 工作流程範本
- [x] 2.1 重新使用共用的提案/套用/封存主體，並在 OpenSpec 標記前加入 Windsurf 專屬的標題/描述。
- [x] 2.2 確認產生的 Markdown（每個檔案）保持在 Windsurf 文件中提到的 12k 字元限制以內。

## 3. 測試與保障
- [x] 3.1 擴充 init 測試，斷言選擇 Windsurf 時會建立 `.windsurf/workflows/openspec-*.md`。
- [x] 3.2 擴充 update 測試，斷言已存在的 Windsurf 工作流程會被刷新，且不存在的檔案會被忽略。
- [x] 3.3 新增回歸測試覆蓋，確保 Windsurf 工作流程檔案內標記被保留。

## 4. 文件
- [x] 4.1 更新 README（及任何使用者文件），將 Windsurf 列入原生 slash/工作流程整合。
- [x] 4.2 如適用，在發行說明或 CHANGELOG 中標示 Windsurf 工作流程支援。