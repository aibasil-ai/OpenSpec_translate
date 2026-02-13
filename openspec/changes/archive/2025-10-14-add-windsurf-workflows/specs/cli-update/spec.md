## 修改後需求
### 需求：斜線指令更新
更新指令必須刷新已設定工具的現有斜線指令檔案，且不得新增新的檔案。

#### 場景：更新 Claude Code 的斜線指令
- **當** `.claude/commands/openspec/` 內含有 `proposal.md`、`apply.md` 與 `archive.md`
- **則** 使用共用樣板刷新每一個檔案
- **並且** 確保樣板包含相關工作流程階段的指示

#### 場景：更新 Cursor 的斜線指令
- **當** `.cursor/commands/` 內含有 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共用樣板刷新每一個檔案
- **並且** 確保樣板包含相關工作流程階段的指示

#### 場景：更新 OpenCode 的斜線指令
- **當** `.opencode/command/` 內含有 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共用樣板刷新每一個檔案
- **並且** 確保樣板包含相關工作流程階段的指示

#### 場景：更新 Windsurf 的斜線指令
- **當** `.windsurf/workflows/` 內含有 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用包裹在 OpenSpec 標記的共用樣板刷新每一個檔案
- **並且** 確保樣板包含相關工作流程階段的指示

#### 場景：缺少斜線指令檔案
- **當** 工具缺少斜線指令檔案
- **則** 在更新過程中不得創建新檔案