## 為什麼
Factory 的 Droid CLI 最近推出了與其他原生助理整合類似的自訂斜線命令。使用 OpenSpec 的團隊希望能取得和 Cursor、Windsurf 等現有服務相同的管理化工作流程，讓 init/update 可以自動配置並刷新 Factory 命令，避免手動設定。

## 變更內容
- 擴充原生工具註冊表，使 Factory/Droid 在 `openspec init` 時能與其他斜線命令整合工具一起顯示。
- 新增共用範本，產生三個 Factory 自訂命令（proposal、apply、archive），並以 OpenSpec 標記包覆，確保可安全刷新。
- 更新 init 和 update 指令流程，當選擇該工具或已存在時，建立或刷新 Factory 命令檔案。
- 刷新 CLI 規格文件，新增 Factory 支援說明及驗證預期對齊。

## 影響範圍
- 受影響規格：`specs/cli-init`、`specs/cli-update`
- 受影響程式碼（預期）：工具註冊表、斜線命令範本管理器、init/update 指令輔助程式、文件片段