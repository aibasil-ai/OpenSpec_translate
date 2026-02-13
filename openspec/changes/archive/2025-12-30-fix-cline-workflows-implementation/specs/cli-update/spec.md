# CLI 更新的增量

## 修改的需求
### 需求：斜線指令更新
更新指令應該刷新已設定工具的現有斜線指令檔案，而不建立新的檔案，並確保 OpenCode 的 archive 指令能接受變更 ID 參數。

#### 場景：為 Antigravity 更新斜線指令
- **當** `.agent/workflows/` 目錄包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 重新整理每個檔案中由 OpenSpec 管理的部分，讓工作流程內容與其他工具一致，同時保留現有單欄位 `description` 的前置欄位 (frontmatter)
- **並且** 在更新時跳過建立任何缺失的工作流程檔案，與 Windsurf 和其他 IDE 的行為一致

#### 場景：為 Claude Code 更新斜線指令
- **當** `.claude/commands/openspec/` 包含 `proposal.md`、`apply.md` 和 `archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的說明

#### 場景：為 CodeBuddy Code 更新斜線指令
- **當** `.codebuddy/commands/openspec/` 包含 `proposal.md`、`apply.md` 和 `archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的說明

#### 場景：為 Cline 更新斜線指令
- **當** `.clinerules/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 包含 Cline 特定的 Markdown 標題前置欄位
- **並且** 確保範本包含相關工作流程階段的說明

#### 場景：為 Crush 更新斜線指令
- **當** `.crush/commands/` 包含 `openspec/proposal.md`、`openspec/apply.md` 和 `openspec/archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 包含 Crush 特定的前置欄位，含有 OpenSpec 分類與標籤
- **並且** 確保範本包含相關工作流程階段的說明

#### 場景：為 Cursor 更新斜線指令
- **當** `.cursor/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的說明

#### 場景：為 Factory Droid 更新斜線指令
- **當** `.factory/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用具有 YAML 前置欄位（含 `description` 及 `argument-hint` 欄位）的 Factory 共用範本刷新每個檔案
- **並且** 確保範本文字體保留 `$ARGUMENTS` 佔位符，使使用者輸入可持續傳入 Droid
- **並且** 只更新由 OpenSpec 管理標記範圍內的內容，未管理的備註不變動
- **並且** 更新時跳過建立缺失檔案

#### 場景：為 OpenCode 更新斜線指令
- **當** `.opencode/command/` 包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的說明
- **並且** 確保 archive 指令的前置欄位含有 `$ARGUMENTS` 佔位符，用於接受變更 ID 參數

#### 場景：為 Windsurf 更新斜線指令
- **當** `.windsurf/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本（用 OpenSpec 標記包覆）刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的說明
- **並且** 跳過建立缺失檔案（更新指令僅刷新現有檔案）

#### 場景：為 Kilo Code 更新斜線指令
- **當** `.kilocode/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本（用 OpenSpec 標記包覆）刷新每個檔案
- **並且** 確保範本包含相關工作流程階段的說明
- **並且** 跳過建立缺失檔案（更新指令僅刷新現有檔案）

#### 場景：為 Codex 更新斜線指令
- **給定** 全域 Codex 提示目錄包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **當** 使用者執行 `openspec update`
- **則** 使用共用斜線指令範本（含佔位符指引）刷新每個檔案
- **並且** 保留 OpenSpec 標記區塊外的未管理內容
- **並且** 在缺少 Codex 提示檔時跳過建立

#### 場景：為 GitHub Copilot 更新斜線指令
- **當** `.github/prompts/` 包含 `openspec-proposal.prompt.md`、`openspec-apply.prompt.md` 和 `openspec-archive.prompt.md`
- **則** 使用共用範本刷新每個檔案，同時保留 YAML 前置欄位
- **並且** 只更新標記中由 OpenSpec 管理的區塊
- **並且** 確保範本包含相關工作流程階段的說明

#### 場景：為 Gemini CLI 更新斜線指令
- **當** `.gemini/commands/openspec/` 包含 `proposal.toml`、`apply.toml` 和 `archive.toml`
- **則** 使用共用的 proposal/apply/archive 範本刷新每個檔案內文
- **並且** 僅替換 `prompt = """` 區塊內，`<!-- OPENSPEC:START -->` 與 `<!-- OPENSPEC:END -->` 標記間的內容，使 TOML 包裝結構（`description`、`prompt`）保持完整無損
- **並且** 更新時跳過建立缺失的 `.toml` 檔案，僅刷新預先存在的 Gemini 指令

#### 場景：為 iFlow CLI 更新斜線指令
- **當** `.iflow/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`
- **則** 使用共用範本刷新每個檔案
- **並且** 保留含 `name`、`id`、`category` 及 `description` 欄位的 YAML 前置欄位
- **並且** 只更新標記中由 OpenSpec 管理的區塊內容
- **並且** 確保範本包含相關工作流程階段的說明

#### 場景：斜線指令檔案缺失
- **當** 工具未有斜線指令檔案
- **則** 更新時不建立新檔案