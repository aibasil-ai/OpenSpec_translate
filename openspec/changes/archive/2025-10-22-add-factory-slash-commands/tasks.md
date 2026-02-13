## 1. 工廠工具註冊
- [x] 1.1 在 init/update 使用的原生工具註冊中心加入 Factory/Droid 的元資料（ID、顯示名稱、指令路徑、可用性標誌）。
- [x] 1.2 在互動式提示與非互動式的 `--tools` 解析中（與現有的斜線命令整合功能並列）呈現 Factory。

## 2. 斜線命令範本
- [x] 2.1 為 Factory 的 `openspec-proposal`、`openspec-apply` 和 `openspec-archive` 自訂命令，依 Factory CLI 格式建立共用範本。
- [x] 2.2 將範本串接到 init/update，使得在建立時生成，並在更新時遵循 OpenSpec 標記進行刷新。

## 3. 驗證
- [x] 3.1 更新或新增自動化覆蓋測試，確保 Factory 命令檔案被正確搭建及刷新。
- [x] 3.2 若規範有要求，於任何面向使用者的文字（說明文字、README 節錄）中記錄新選項。