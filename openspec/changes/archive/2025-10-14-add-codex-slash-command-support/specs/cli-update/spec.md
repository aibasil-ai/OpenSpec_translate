## 修改過的需求
### 需求：斜線指令更新
更新指令必須刷新已配置工具的既有斜線指令檔案，且不得建立新的檔案。

#### 情境：更新 Claude Code 的斜線指令
- **當** `.claude/commands/openspec/` 包含 `proposal.md`、`apply.md` 及 `archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 Cursor 的斜線指令
- **當** `.cursor/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 OpenCode 的斜線指令
- **當** `.opencode/command/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 Windsurf 的斜線指令
- **當** `.windsurf/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`
- **則** 使用包裹於 OpenSpec 標記中的共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的指示
- **並且** 不建立缺少的檔案（更新指令僅刷新已存在的檔案）

#### 情境：更新 Kilo Code 的斜線指令
- **當** `.kilocode/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`
- **則** 使用包裹於 OpenSpec 標記中的共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的指示
- **並且** 不建立缺少的檔案（更新指令僅刷新已存在的檔案）

#### 情境：更新 Codex 的斜線指令
- **假設** 全域 Codex prompt 目錄包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`
- **當** 使用者執行 `openspec update`
- **則** 使用共用斜線指令範本（含預留指引）刷新每個檔案
- **並且** 保留 OpenSpec 標記區塊外的任何非管理內容
- **並且** 缺少 Codex prompt 檔案時跳過建立

#### 情境：缺少斜線指令檔案
- **當** 工具缺少斜線指令檔案
- **則** 更新時不建立新的檔案