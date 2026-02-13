## 新增需求
### 需求：Slash 指令更新
更新指令應該更新已配置工具的現有 slash 指令檔案，且不新增新檔案。

#### 情境：更新 Claude Code 的 slash 指令
- **當** `.claude/commands/openspec/` 內包含 `proposal.md`、`apply.md` 與 `archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指引

#### 情境：更新 Cursor 的 slash 指令
- **當** `.cursor/commands/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指引

#### 情境：更新 OpenCode 的 slash 指令
- **當** `.opencode/commands/` 內包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **且** 確保範本包含相關工作流程階段的指引

#### 情境：缺少 slash 指令檔案
- **當** 某工具缺少 slash 指令檔案
- **則** 更新時不建立新檔案