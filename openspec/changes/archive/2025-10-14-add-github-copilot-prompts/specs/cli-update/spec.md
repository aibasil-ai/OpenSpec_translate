## 修改後的需求

### 需求：Slash 指令的更新
update 指令應該只更新已存在且已設定的工具之 slash 指令檔案，不得建立新的檔案。

#### 情境：更新 Claude Code 的 slash 指令
- **當** `.claude/commands/openspec/` 中有 `proposal.md`、`apply.md` 和 `archive.md`
- **則** 針對所有檔案以共用範本進行更新
- **且** 確保範本包含對應工作流程階段的指示說明

#### 情境：更新 Cursor 的 slash 指令
- **當** `.cursor/commands/` 中有 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 針對所有檔案以共用範本進行更新
- **且** 確保範本包含對應工作流程階段的指示說明

#### 情境：更新 OpenCode 的 slash 指令
- **當** `.opencode/command/` 中有 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 針對所有檔案以共用範本進行更新
- **且** 確保範本包含對應工作流程階段的指示說明

#### 情境：更新 Windsurf 的 slash 指令
- **當** `.windsurf/workflows/` 中有 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 針對所有檔案以共用範本（並包覆於 OpenSpec 標記）進行更新
- **且** 確保範本包含對應工作流程階段的指示說明
- **且** 略過尚未存在的檔案（update 指令只更新已存在檔案）

#### 情境：更新 Kilo Code 的 slash 指令
- **當** `.kilocode/workflows/` 中有 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 針對所有檔案以共用範本（並包覆於 OpenSpec 標記）進行更新
- **且** 確保範本包含對應工作流程階段的指示說明
- **且** 略過尚未存在的檔案（update 指令只更新已存在檔案）

#### 情境：更新 Codex 的 slash 指令
- **前提** 全域 Codex prompt 資料夾中有 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **當** 使用者執行 `openspec update`
- **則** 針對所有檔案以共用 slash-command 範本（含代位引導說明）進行更新
- **且** 保留 OpenSpec 標記區塊外的非管理內容
- **且** 略過尚未存在的 Codex prompt 檔案

#### 情境：更新 GitHub Copilot 的 slash 指令
- **當** `.github/prompts/` 中有 `openspec-proposal.prompt.md`、`openspec-apply.prompt.md` 和 `openspec-archive.prompt.md`
- **則** 針對所有檔案以共用範本更新 OpenSpec 管理區塊，且保留 YAML frontmatter 不變
- **且** 僅更新標記之間的 OpenSpec 管理區塊
- **且** 確保範本包含對應工作流程階段的指示說明

#### 情境：缺少 slash 指令檔案
- **當** 工具缺少 slash 指令檔案
- **則** update 不建立任何新的檔案