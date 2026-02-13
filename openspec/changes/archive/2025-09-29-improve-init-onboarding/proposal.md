## 為什麼
目前的 `openspec init` 流程假設只選擇單一助理，且在已有 OpenSpec 結構時即停止。這讓新手引導變得僵硬：團隊無法一次配置多個工具，無法得知哪些檔案已被更新，而且成功訊息始終提到 Claude，即使涉及其他助理。

## 變更內容
- 允許在 `openspec init` 選擇多個助理，並能在一次執行中刷新既有配置。
- 提供更豐富的新手引導文案，總結建立或更新的工具檔案，並引導使用者針對每個助理執行後續操作。
- 使生成的 AI 指令內容與規範一致，讓 CLAUDE.md 和 AGENTS.md 共用相同的 OpenSpec 指南。
- 更新規範與測試，涵蓋多選提示、改善的摘要，以及擴展模式協調。

## 影響範圍
- 規範：`cli-init`
- 程式碼：`src/core/init.ts`、`src/core/config.ts`、`src/core/templates/*`、`src/core/configurators/*`
- 測試：`test/core/init.test.ts`、`test/core/update.test.ts`