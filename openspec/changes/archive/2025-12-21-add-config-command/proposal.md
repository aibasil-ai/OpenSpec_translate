## 為什麼

使用者需要一種方式在不手動編輯 JSON 檔案的情況下，查看並修改他們的全域 OpenSpec 設定。`global-config` 規範提供了基礎，但沒有面向使用者的介面用於互動設定。一個專門的 `openspec config` 指令能提供易發現性和使用便利性。

## 變更內容

新增 `openspec config` 子指令，具備以下操作：

```bash
openspec config path                          # 顯示設定檔路徑
openspec config list [--json]                 # 顯示所有目前設定
openspec config get <key>                     # 取得特定值（原始輸出，便於腳本處理）
openspec config set <key> <value> [--string]  # 設定值（自動類型轉換）
openspec config unset <key>                   # 移除 key（還原成預設值）
openspec config reset --all [-y]              # 將所有值重置為預設
openspec config edit                          # 使用 $EDITOR 開啟設定檔
```

**核心設計決策：**
- **鍵名稱**：使用 camelCase 以符合 JSON 結構（例如 `featureFlags.someFlag`）
- **巢狀鍵**：支援以點（`.`）符號表示巢狀結構存取
- **類型轉換**：預設自動判斷型別；使用 `--string` 強制以字串存儲
- **腳本友好輸出**：`get` 僅輸出原始值（無標籤）便於串接管道
- **Zod 驗證**：使用 zod 進行設定結構驗證與類型安全
- **未來擴充**：保留 `--scope global|project` 參數以支援未來專案本地設定

**示範用法：**
```bash
$ openspec config path
/Users/me/.config/openspec/config.json

$ openspec config list
featureFlags: {}

$ openspec config set featureFlags.enableTelemetry false
Set featureFlags.enableTelemetry = false

$ openspec config get featureFlags.enableTelemetry
false

$ openspec config list --json
{
  "featureFlags": {}
}

$ openspec config unset featureFlags.enableTelemetry
Unset featureFlags.enableTelemetry (reverted to default)

$ openspec config edit
# 使用 $EDITOR 開啟 config.json
```

## 影響範圍

- 影響規範：新增 `cli-config` 功能規範
- 影響程式碼：
  - 新增 `src/commands/config.ts`
  - 新增 `src/core/config-schema.ts`（zod schema）
  - 更新 CLI 入口初始化以註冊 config 指令
- 依賴項目：依賴已實作的 `global-config` 規範