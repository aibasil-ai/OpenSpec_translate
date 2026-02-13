## 為什麼
在 OpenSpec 中新增對 Crush AI 助理的支援，讓開發者能利用 Crush 的強化功能進行規範驅動的開發工作流程。

## 變更內容
- 新增 Crush 斜線指令配置器，支援 proposal、apply 及 archive 操作
- 新增 Crush 專用的 AGENTS.md 配置範本
- 更新工具註冊表以包含 Crush 配置器
- **重大變更**：無 - 此為新增功能

## 影響
- 受影響規範：cli-init（新增工具選項）
- 受影響程式碼：src/core/configurators/slash/crush.ts, registry.ts
- 新增檔案：.crush/commands/openspec/（proposal.md、apply.md、archive.md）