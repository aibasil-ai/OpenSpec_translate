## 為什麼
目前的 `openspec init` 指令需要互動式提示，無法在 CI/CD 管線和腳本設定中自動化。新增非互動式選項將使初始化可程式化，適合自動化工作流程，同時保持現有的互動體驗作為預設。

## 變更內容
- 將多個旗標設計改為單一 `--tools` 選項，接受 `all`、`none` 或以逗號分隔的工具 ID 清單
- 更新 InitCommand，當提供 `--tools` 時跳過互動式提示，並套用單旗標驗證規則
- 透過 CLI init 規格變更文檔說明非互動行為（包含 `all`、`none`、清單解析及無效項目案例）
- 從 `AI_TOOLS` 動態產生 CLI 幫助文字，確保支援工具清單保持同步

## 影響範圍
- 受影響規格：`specs/cli-init/spec.md`
- 受影響程式碼：`src/cli/index.ts`、`src/core/init.ts`