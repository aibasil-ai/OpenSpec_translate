# 新增 OpenSpec 初始化指令

## 動機

專案需要一種簡單方式採用 OpenSpec 規範。目前使用者必須手動建立目錄結構並瞭解所有規範，這造成採用上的障礙。透過初始化指令，可以立即建立完善結構並提供指引，降低門檻。

## 變更內容

- 新增 `openspec init` CLI 指令，建立完整 OpenSpec 目錄結構
- 產生範本檔案（包含帶 AI 指示的 README.md、project.md 範本）
- 互動式提示用戶選擇要配置的 AI 工具（初始為 Claude Code，其他標註「即將推出」）
- 支援多款 AI 程式助理，採擴充插件架構
- 利用內容標記智慧更新檔案，保留現有配置
- 支援透過 `--dir` 參數自訂目錄名稱
- 驗證機制防止覆寫已存在的 OpenSpec 結構
- 清晰錯誤訊息並提供有用指引（例如建議對已存在結構使用 `openspec update`）
- 初始化成功後顯示可執行的後續步驟

### 破壞性更新
- 無，本為全新功能

## 影響範圍

- 受影響規範：無（新增功能）
- 受影響程式碼：
  - src/cli/index.ts（新增 init 指令）
  - src/core/init.ts（新增初始化邏輯）
  - src/core/templates/（新增範本檔）
  - src/core/configurators/（新增 AI 工具插件）
  - src/utils/file-system.ts（新增檔案操作功能）