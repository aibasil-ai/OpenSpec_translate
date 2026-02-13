## 修改後的需求  
### 需求：斜線指令更新  
更新指令**應該**刷新已配置工具的現有斜線指令檔案，而不創建新的檔案。

#### 情境：更新 Claude Code 的斜線指令  
- **當** `.claude/commands/openspec/` 包含 `proposal.md`、`apply.md` 及 `archive.md`  
- **則** 使用共用範本刷新每個檔案  
- **並且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 Cursor 的斜線指令  
- **當** `.cursor/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`  
- **則** 使用共用範本刷新每個檔案  
- **並且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 Factory Droid 的斜線指令  
- **當** `.factory/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`  
- **則** 使用包含 YAML 前置語法（frontmatter）`description` 與 `argument-hint` 欄位的 Factory 共用範本刷新檔案  
- **並且** 確保範本文字體保留 `$ARGUMENTS` 佔位符，讓使用者輸入繼續傳遞至 droid  
- **並且** 只更新 OpenSpec 管理標記內的內容，保留未管理的註解不變  
- **並且** 在更新時跳過創建遺失的檔案

#### 情境：更新 OpenCode 的斜線指令  
- **當** `.opencode/command/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`  
- **則** 使用共用範本刷新每個檔案  
- **並且** 確保範本包含相關工作流程階段的指示

#### 情境：更新 Windsurf 的斜線指令  
- **當** `.windsurf/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`  
- **則** 使用置於 OpenSpec 管理標記中的共用範本刷新每個檔案  
- **並且** 確保範本包含相關工作流程階段的指示  
- **並且** 跳過尚不存在檔案的創建（更新指令僅刷新已存在的檔案）

#### 情境：更新 Kilo Code 的斜線指令  
- **當** `.kilocode/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`  
- **則** 使用置於 OpenSpec 管理標記中的共用範本刷新每個檔案  
- **並且** 確保範本包含相關工作流程階段的指示  
- **並且** 跳過尚不存在檔案的創建（更新指令僅刷新已存在的檔案）

#### 情境：更新 Codex 的斜線指令  
- **前提** 全域 Codex 提示目錄包含 `openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`  
- **當** 使用者執行 `openspec update`  
- **則** 使用共用斜線指令範本（含佔位指引）刷新每個檔案  
- **並且** 保留 OpenSpec 標記區塊外所有未管理的內容  
- **並且** 若 Codex 提示檔案遺失則跳過創建

#### 情境：更新 GitHub Copilot 的斜線指令  
- **當** `.github/prompts/` 包含 `openspec-proposal.prompt.md`、`openspec-apply.prompt.md` 及 `openspec-archive.prompt.md`  
- **則** 使用共用範本刷新檔案同時保留 YAML 前置語法  
- **並且** 只更新位於 OpenSpec 管理標記間的區塊  
- **並且** 確保範本包含相關工作流程階段的指示

#### 情境：斜線指令檔案遺失  
- **當** 工具缺少斜線指令檔案  
- **則** 更新時不創建新檔案