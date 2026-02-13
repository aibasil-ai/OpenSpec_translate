## 1. 規劃與規格更新
- [x] 1.1 確認與 `add-multi-agent-init` 的重疊並協調 extend-mode 流程
- [x] 1.2 更新 `openspec/specs/cli-init/spec.md` 以納入多選上線需求

## 2. 實作
- [x] 2.1 為 `openspec init` 提示新增多選支援，包括現有工具設定的指示標
- [x] 2.2 強化成功訊息，摘要每個工具建立/更新的資產
- [x] 2.3 確保共享指令模板一致應用（CLAUDE.md、AGENTS.md、斜線命令）

## 3. 品質
- [x] 3.1 擴充涵蓋多選及摘要的 init/update 流程單元測試
- [x] 3.2 在臨時目錄執行 `openspec init` 冒煙測試（並記錄輸出）