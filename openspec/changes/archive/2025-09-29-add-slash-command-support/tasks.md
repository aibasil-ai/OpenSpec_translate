# Implementation Tasks

## 1. Templates and Configurators
- [x] 1.1 建立 Proposal、Apply 與 Archive 指令的共享範本，內容包含來自 `openspec/README.md` 的每個工作流程階段說明。
- [x] 1.2 實作 `SlashCommandConfigurator` 基底與 Claude Code 及 Cursor 專屬的配置器。

## 2. Claude Code Integration
- [x] 2.1 在執行 `openspec init` 時，使用共享範本產生 `.claude/commands/openspec/{proposal,apply,archive}.md`。
- [x] 2.2 在執行 `openspec update` 時，更新既有的 `.claude/commands/openspec/*` 檔案。

## 3. Cursor Integration
- [x] 3.1 在執行 `openspec init` 時，使用共享範本產生 `.cursor/commands/{openspec-proposal,openspec-apply,openspec-archive}.md`。
- [x] 3.2 在執行 `openspec update` 時，更新既有的 `.cursor/commands/*` 檔案。

## 4. Verification
- [x] 4.1 新增測試以驗證斜線指令檔案是否正確建立與更新。

## 5. OpenCode Integration
- [x] 5.1 在執行 `openspec init` 時，使用共享範本產生 `.opencode/commands/{openspec-proposal,openspec-apply,openspec-archive}.md`。
- [x] 5.2 在執行 `openspec update` 時，更新既有的 `.opencode/commands/*` 檔案。