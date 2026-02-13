## 為何

`artifact-experimental-setup` 指令目前強制將技能輸出路徑寫死在 `.claude/skills` 和 `.claude/commands/opsx`。這限制了其他 AI 編碼工具（如 Cursor、Windsurf、Codex 等）使用 OpenSpec 的技能生成。我們需要支援多元化的 AI 編碼助手生態系統，因為每個工具對技能/指令檔案位置與命令前置資訊格式都有其各自慣例。

## 變更內容

- 在 `config.ts` 中，向現有的 `AIToolOption` 介面新增 `skillsDir` 路徑設定
- 在 `artifact-experimental-setup` 指令中新增必填的 `--tool <tool-id>` 旗標
- 建立泛用的指令生成系統，採用策略／轉接器模式：
  - `CommandContent`：與工具無關的指令資料（id、名稱、描述、內文）
  - `ToolCommandAdapter`：針對特定工具的格式化（檔案路徑、前置資訊格式）
  - `CommandGenerator`：協調內容與轉接器進行生成
- 強制明確選擇工具（無預設）以利清晰管理

## 功能能力

### 新增功能

- `ai-tool-paths`：設定映射 AI 工具 ID 到專案內對應技能資料夾路徑
- `command-generation`：具備工具轉接器的通用指令生成系統，解決格式差異

### 修改功能

- `cli-artifact-workflow`：在設置指令中加入 `--tool` 旗標以選擇提供者

## 影響範圍

- **修改檔案**：
  - `src/core/config.ts` - 擴充 `AIToolOption` 介面，增加 `skillsDir` 欄位
  - `src/commands/artifact-workflow.ts` - 新增 `--tool` 旗標，使用對應工具路徑與轉接器
- **新增檔案**：
  - `src/core/command-generation/types.ts` - 定義 `CommandContent`、`ToolCommandAdapter` 介面
  - `src/core/command-generation/generator.ts` - 通用指令產生器
  - `src/core/command-generation/adapters/*.ts` - 各工具轉接器
- **向下相容性**：現有工作流程不受影響，為新增的指令設定功能
- **使用者層面**：`artifact-experimental-setup` 指令加上必填的 `--tool` 旗標，需明確選擇工具