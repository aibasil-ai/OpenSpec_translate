# cli-artifact-workflow Delta 規格

## 目的

為 `artifact-experimental-setup` 指令新增 `--tool` 參數，以支援多供應商。

## 新增需求

### 需求：工具選擇參數

`artifact-experimental-setup` 指令必須接受 `--tool <tool-id>` 參數以指定目標 AI 工具。

#### 情境：透過參數指定工具

- **當** 使用者執行 `openspec artifact-experimental-setup --tool cursor`
- **則** 技能檔案會產生於 `.cursor/skills/`
- **且** 指令檔案採用 Cursor 的 frontmatter 格式生成

#### 情境：缺少工具參數

- **當** 使用者執行 `openspec artifact-experimental-setup`，但未帶 `--tool`
- **則** 系統會顯示錯誤，提醒必須帶 `--tool` 參數
- **且** 錯誤訊息中會列出有效的工具 ID

#### 情境：未知工具 ID

- **當** 使用者執行 `openspec artifact-experimental-setup --tool unknown-tool`
- **且** 該工具 ID 不在 `AI_TOOLS` 中
- **則** 系統會顯示錯誤並列出有效的工具 ID

#### 情境：工具未配置 skillsDir

- **當** 使用者指定未配置 `skillsDir` 的工具
- **則** 系統會顯示錯誤，指出該工具不支援技能檔案產生

#### 情境：工具無指令適配器

- **當** 使用者指定的工具有 `skillsDir`，但未註冊指令產生適配器
- **則** 技能檔案仍成功產生
- **且** 指令檔案產生將被跳過，並以資訊訊息提示

### 需求：輸出訊息

設定指令必須清楚顯示產生內容。

#### 情境：輸出目標工具名稱

- **當** 設定指令成功執行
- **則** 輸出須包含目標工具名稱（例如：「正在為 Cursor 設定...」）

#### 情境：顯示產生的路徑

- **當** 設定指令完成
- **則** 輸出列出所有產生的技能檔案路徑
- **且** （如適用）列出所有產生的指令檔案路徑

#### 情境：顯示跳過指令產生訊息

- **當** 因無適配器而跳過指令檔案產生
- **則** 輸出包含訊息：「指令產生跳過 - 無 <tool> 適配器」