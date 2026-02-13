## 修改後的需求
### 需求：斜線指令更新
更新指令應該刷新已存在的斜線指令檔案（針對已配置的工具），而非建立新的檔案。

#### 情境：更新 Claude Code 的斜線指令
- **當** `.claude/commands/openspec/` 目錄中包含 `proposal.md`、`apply.md`、和 `archive.md`
- **則** 使用共享範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 Cursor 的斜線指令
- **當** `.cursor/commands/` 目錄中包含 `openspec-proposal.md`、`openspec-apply.md`、和 `openspec-archive.md`
- **則** 使用共享範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 OpenCode 的斜線指令
- **當** `.opencode/command/` 目錄中包含 `openspec-proposal.md`、`openspec-apply.md`、和 `openspec-archive.md`
- **則** 使用共享範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 Kilo Code 的斜線指令
- **當** `.kilocode/workflows/` 目錄中包含 `openspec-proposal.md`、`openspec-apply.md`、和 `openspec-archive.md`
- **則** 使用包含 OpenSpec 標記的共享範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指示

#### 情境：缺少斜線指令檔案
- **當** 某工具缺少斜線指令檔案
- **則** 更新時不建立新的檔案