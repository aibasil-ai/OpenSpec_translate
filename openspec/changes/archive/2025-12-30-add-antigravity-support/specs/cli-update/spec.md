# CLI 更新差異

## 已修改需求
### 需求：斜線指令更新
更新指令應該刷新已配置工具的現有斜線指令文件，而不建立新的文件，並確保 OpenCode 的 archive 指令可以接受變更 ID 參數。

#### 場景：更新 Antigravity 的斜線指令
- **當** `.agent/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 更新每個文件中由 OpenSpec 管理的部分，使工作流程內容與其他工具相同，同時保留現有單欄位的 `description` 頭部資訊
- **並** 更新時跳過建立缺失的工作流程文件，行為與 Windsurf 及其他 IDE 相同

#### 場景：更新 Claude Code 的斜線指令
- **當** `.claude/commands/openspec/` 包含 `proposal.md`、`apply.md` 與 `archive.md`
- **則** 使用共享模板刷新每個文件
- **並** 確保模板包含相關工作流程階段的指示

#### 場景：更新 CodeBuddy Code 的斜線指令
- **當** `.codebuddy/commands/openspec/` 包含 `proposal.md`、`apply.md` 與 `archive.md`
- **則** 使用共享模板刷新每個文件
- **並** 確保模板包含相關工作流程階段的指示

#### 場景：更新 Cline 的斜線指令
- **當** `.clinerules/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共享模板刷新每個文件
- **並** 包含 Cline 專屬的 Markdown 標題頭部資訊
- **並** 確保模板包含相關工作流程階段的指示

#### 場景：更新 Crush 的斜線指令
- **當** `.crush/commands/` 包含 `openspec/proposal.md`、`openspec/apply.md` 與 `openspec/archive.md`
- **則** 使用共享模板刷新每個文件
- **並** 包含 Crush 專屬的前置欄位，含 OpenSpec 分類與標籤
- **並** 確保模板包含相關工作流程階段的指示

#### 場景：更新 Cursor 的斜線指令
- **當** `.cursor/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共享模板刷新每個文件
- **並** 確保模板包含相關工作流程階段的指示

#### 場景：更新 Factory Droid 的斜線指令
- **當** `.factory/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共享 Factory 模板刷新每個文件，模板包含 YAML 頭部資訊的 `description` 和 `argument-hint` 欄位
- **並** 確保模板主體保留 `$ARGUMENTS` 佔位符，以便使用者輸入持續傳入 Droid
- **並** 僅更新 OpenSpec 管理標記內的內容，保留任何未被管理的注釋不變
- **並** 更新時跳過建立缺失文件

#### 場景：更新 OpenCode 的斜線指令
- **當** `.opencode/command/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共享模板刷新每個文件
- **並** 確保模板包含相關工作流程階段的指示
- **並** 確保 archive 指令的頭部資訊包含 `$ARGUMENTS` 佔位符，可接受變更 ID 參數

#### 場景：更新 Windsurf 的斜線指令
- **當** `.windsurf/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用包含於 OpenSpec 標記中的共享模板刷新每個文件
- **並** 確保模板包含相關工作流程階段的指示
- **並** 跳過建立缺失文件（更新命令僅刷新已存在的內容）

#### 場景：更新 Kilo Code 的斜線指令
- **當** `.kilocode/workflows/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用包含於 OpenSpec 標記中的共享模板刷新每個文件
- **並** 確保模板包含相關工作流程階段的指示
- **並** 跳過建立缺失文件（更新命令僅刷新已存在的內容）

#### 場景：更新 Codex 的斜線指令
- **已知** 全域 Codex 提示目錄包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **當** 使用者執行 `openspec update`
- **則** 使用共享斜線指令模板（含佔位符指引）刷新每個文件
- **並** 保留 OpenSpec 標記區塊外未管理的內容
- **並** 缺少 Codex 提示文件時跳過創建

#### 場景：更新 GitHub Copilot 的斜線指令
- **當** `.github/prompts/` 包含 `openspec-proposal.prompt.md`、`openspec-apply.prompt.md` 與 `openspec-archive.prompt.md`
- **則** 使用共享模板刷新每個文件，同時保留 YAML 頭部資訊
- **並** 僅更新標記間由 OpenSpec 管理的區塊
- **並** 確保模板包含相關工作流程階段的指示

#### 場景：更新 Gemini CLI 的斜線指令
- **當** `.gemini/commands/openspec/` 包含 `proposal.toml`、`apply.toml` 與 `archive.toml`
- **則** 使用共享 proposal/apply/archive 模板刷新每個文件的主體
- **並** 僅替換在 `prompt = """` 區塊內，介於 `<!-- OPENSPEC:START -->` 和 `<!-- OPENSPEC:END -->` 標記間的內容，使 TOML 的框架（`description`、`prompt`）保持完整
- **並** 更新時跳過建立任何缺失的 `.toml` 文件；僅刷新已存在的 Gemini 指令

#### 場景：更新 iFlow CLI 的斜線指令
- **當** `.iflow/commands/` 包含 `openspec-proposal.md`、`openspec-apply.md` 與 `openspec-archive.md`
- **則** 使用共享模板刷新每個文件
- **並** 保留 YAML 頭部資訊中 `name`、`id`、`category` 與 `description` 欄位
- **並** 僅更新標記間由 OpenSpec 管理的區塊
- **並** 確保模板包含相關工作流程階段的指示

#### 場景：缺少斜線指令文件
- **當** 工具缺少斜線指令文件
- **則** 更新期間不建立新的文件