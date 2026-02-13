## 修改後需求

### 需求：斜線指令更新

更新指令應該只刷新已設定工具的斜線指令檔案，不建立新的檔案，並確保 OpenCode 的 archive 指令可以接受變更 ID 參數。

#### 情境：為 Antigravity 更新斜線指令
- **當** `.agent/workflows/` 中包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 刷新每個檔案中由 OpenSpec 管理的部分，使工作流程內容與其他工具一致，同時保留現有僅含單一欄位 `description` 的 frontmatter
- **且** 更新時跳過建立任何缺少的工作流程檔案，行為與 Windsurf 及其他 IDE 相同

#### 情境：為 Claude Code 更新斜線指令
- **當** `.claude/commands/openspec/` 中包含 `proposal.md`、`apply.md` 和 `archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示說明

#### 情境：為 CodeBuddy Code 更新斜線指令
- **當** `.codebuddy/commands/openspec/` 中包含 `proposal.md`、`apply.md` 和 `archive.md`
- **則** 使用包含 YAML frontmatter（`description` 與 `argument-hint` 欄位）的共用 CodeBuddy 範本刷新每個檔案
- **且** `argument-hint` 參數採用中括號格式（例如 `[change-id]`）
- **且** 保留 OpenSpec 管理標記外的任何使用者自訂內容

#### 情境：為 Cline 更新斜線指令
- **當** `.clinerules/workflows/` 中包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 含有 Cline 專屬的 Markdown 標題 frontmatter
- **且** 確保範本包含相關工作流程階段的指示說明

#### 情境：為 Crush 更新斜線指令
- **當** `.crush/commands/` 中包含 `openspec/proposal.md`、`openspec/apply.md` 和 `openspec/archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 包含 Crush 專屬的 OpenSpec 分類與標籤 frontmatter
- **且** 確保範本包含相關工作流程階段的指示說明

#### 情境：為 Cursor 更新斜線指令
- **當** `.cursor/commands/` 中包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示說明

#### 情境：為 Factory Droid 更新斜線指令
- **當** `.factory/commands/` 中包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用包含 YAML frontmatter（`description` 與 `argument-hint` 欄位）的共用 Factory 範本刷新檔案
- **且** 範本文字內容保留 `$ARGUMENTS` 佔位符，讓使用者輸入能持續傳入 Droid
- **且** 僅更新 OpenSpec 管理標記內的內容，保留其他非管理註解
- **且** 更新時跳過建立缺少的檔案

#### 情境：為 OpenCode 更新斜線指令
- **當** `.opencode/command/` 中包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示說明
- **且** 確保 archive 指令的 frontmatter 包含 `$ARGUMENTS` 佔位符，用以接受變更 ID 參數

#### 情境：為 Windsurf 更新斜線指令
- **當** `.windsurf/workflows/` 中包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示說明