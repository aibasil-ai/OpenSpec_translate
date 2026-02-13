# CLI 參考手冊

OpenSpec CLI（`openspec`）提供終端命令，用於專案設定、驗證、狀態檢查和管理。這些命令補充了在 [Commands](commands.md) 中記錄的 AI 斜線命令（例如 `/opsx:new`）。

## 概覽

| 類別       | 指令                                       | 目的                           |
| ---------- | ------------------------------------------ | ------------------------------ |
| **設定**   | `init`, `update`                          | 初始化及更新專案中的 OpenSpec |
| **瀏覽**   | `list`, `view`, `show`                    | 探索變更與規格                 |
| **驗證**   | `validate`                                | 檢查變更與規格是否有問題       |
| **生命週期** | `archive`                                 | 結案完成變更                   |
| **工作流程** | `status`, `instructions`, `templates`, `schemas` | 支援基於產物的工作流程         |
| **架構**    | `schema init`, `schema fork`, `schema validate`, `schema which` | 創建和管理自訂工作流程          |
| **設定**    | `config`                                  | 查看及修改設定                 |
| **工具**    | `feedback`, `completion`                  | 反饋及 shell 整合              |

---

## 人類與代理指令

大部分 CLI 指令設計給 **人類使用** 於終端機環境。部分指令也支援透過 JSON 輸出供 **代理/腳本使用**。

### 僅限人類使用的指令

這些指令具有互動式設計，適合於終端機使用：

| 指令                 | 目的                   |
| -------------------- | ---------------------- |
| `openspec init`      | 初始化專案（互動提示） |
| `openspec view`      | 互動式儀表板           |
| `openspec config edit` | 在編輯器中打開設定     |
| `openspec feedback`  | 通過 GitHub 發送反饋   |
| `openspec completion install` | 安裝 shell 補全       |

### 支援代理的指令

這些指令支援 `--json` 輸出，方便 AI 代理和腳本以程式化方式使用：

| 指令                      | 人類使用                  | 代理使用                            |
| ------------------------- | ------------------------- | --------------------------------- |
| `openspec list`           | 瀏覽變更/規格             | `--json` 以結構化資料輸出            |
| `openspec show <item>`    | 閱讀內容                  | `--json` 以供解析                    |
| `openspec validate`       | 檢查問題                  | `--all --json` 批量驗證              |
| `openspec status`         | 查看產物狀態              | `--json` 以結構化狀態輸出            |
| `openspec instructions`   | 取得下一步指示            | `--json` 提供代理用指示              |
| `openspec templates`      | 查詢模板路徑              | `--json` 路徑解析                    |
| `openspec schemas`        | 列出可用架構              | `--json` 架構發現                   |

---

## 全域選項

這些選項適用於所有指令：

| 選項           | 說明             |
| -------------- | ---------------- |
| `--version`, `-V` | 顯示版本號       |
| `--no-color`    | 停用彩色輸出     |
| `--help`, `-h`  | 顯示指令說明     |

---

## 設定指令

### `openspec init`

在專案中初始化 OpenSpec。會建立資料夾結構並設定 AI 工具整合。

```
openspec init [path] [options]
```

**參數：**

| 參數   | 必填 | 說明                     |
| ------ | ---- | ------------------------ |
| `path` | 否   | 目標目錄（預設：當前目錄） |

**選項：**

| 選項         | 說明                                         |
| ------------ | -------------------------------------------- |
| `--tools <list>` | 非互動配置 AI 工具，接受 `all`、`none` 或逗號分隔清單 |
| `--force`    | 自動清理舊有檔案不提示                         |

**支援的工具：** `amazon-q`, `antigravity`, `auggie`, `claude`, `cline`, `codex`, `codebuddy`, `continue`, `costrict`, `crush`, `cursor`, `factory`, `gemini`, `github-copilot`, `iflow`, `kilocode`, `opencode`, `qoder`, `qwen`, `roocode`, `windsurf`

**範例：**

```bash
# 互動式初始化
openspec init

# 在特定目錄初始化
openspec init ./my-project

# 非互動設定 Claude 和 Cursor 工具
openspec init --tools claude,cursor

# 配置所有支援工具
openspec init --tools all

# 跳過提示並自動清理舊資料夾
openspec init --force
```

**建立內容：**

```
openspec/
├── specs/              # 規格檔（真實且唯一的資料源）
├── changes/            # 提案變更
└── config.yaml         # 專案設定檔

.claude/skills/         # Claude Code 技能檔（如果選擇 claude）
.cursor/rules/          # Cursor 規則（如果選擇 cursor）
... 其他工具設定資料夾
```

---

### `openspec update`

升級 CLI 後更新 OpenSpec 指令檔。重新產生 AI 工具設定檔。

```
openspec update [path] [options]
```

**參數：**

| 參數   | 必填 | 說明                     |
| ------ | ---- | ------------------------ |
| `path` | 否   | 目標目錄（預設：當前目錄） |

**選項：**

| 選項      | 說明                    |
| --------- | ----------------------- |
| `--force` | 強制更新，即使檔案已是最新 |

**範例：**

```bash
# npm 升級後更新指令檔
npm update @fission-ai/openspec
openspec update
```

---

## 瀏覽指令

### `openspec list`

列出專案中的變更或規格。

```
openspec list [options]
```

**選項：**

| 選項           | 說明               |
| -------------- | ------------------ |
| `--specs`      | 列出規格              |
| `--changes`    | 列出變更（預設）        |
| `--sort <order>` | 排序方式，`recent`（預設）或 `name` |
| `--json`       | 以 JSON 格式輸出      |

**範例：**

```bash
# 列出所有活躍變更
openspec list

# 列出所有規格
openspec list --specs

# 以 JSON 輸出供腳本使用
openspec list --json
```

**輸出（文字）：**

```
Active changes:
  add-dark-mode     UI theme switching support
  fix-login-bug     Session timeout handling
```

---

### `openspec view`

顯示互動式儀表板，探索規格與變更。

```
openspec view
```

開啟終端機介面，瀏覽專案中的規格與變更。

---

### `openspec show`

顯示特定變更或規格細節。

```
openspec show [item-name] [options]
```

**參數：**

| 參數        | 必填 | 說明                     |
| ----------- | ---- | ------------------------ |
| `item-name` | 否   | 變更或規格名稱（未填則提示） |

**選項：**

| 選項            | 說明                                              |
| --------------- | ------------------------------------------------- |
| `--type <type>` | 指定類型：`change` 或 `spec`（模糊時自動判斷）    |
| `--json`       | 以 JSON 輸出                                     |
| `--no-interactive` | 禁用提示                                      |

**變更專用選項：**

| 選項           | 說明                         |
| -------------- | ---------------------------- |
| `--deltas-only` | 僅顯示 delta 規格（JSON 模式） |

**規格專用選項：**

| 選項                  | 說明                                         |
| --------------------- | -------------------------------------------- |
| `--requirements`      | 僅顯示需求，排除場景（JSON 模式）              |
| `--no-scenarios`      | 排除場景內容（JSON 模式）                      |
| `-r, --requirement <id>` | 指定顯示第幾個需求（1 起算，JSON 模式）       |

**範例：**

```bash
# 互動式選擇
openspec show

# 顯示特定變更
openspec show add-dark-mode

# 顯示特定規格
openspec show auth --type spec

# JSON 格式輸出供解析
openspec show add-dark-mode --json
```

---

## 驗證指令

### `openspec validate`

驗證變更與規格的結構完整性。

```
openspec validate [item-name] [options]
```

**參數：**

| 參數        | 必填 | 說明                     |
| ----------- | ---- | ------------------------ |
| `item-name` | 否   | 需驗證的特定項目（未填則提示） |

**選項：**

| 選項              | 說明                                       |
| ----------------- | ------------------------------------------ |
| `--all`           | 驗證所有變更與規格                          |
| `--changes`       | 驗證所有變更                               |
| `--specs`         | 驗證所有規格                               |
| `--type <type>`   | 名稱模糊時指定類型：`change` 或 `spec`      |
| `--strict`        | 啟用嚴格驗證模式                           |
| `--json`          | 以 JSON 輸出                              |
| `--concurrency <n>` | 最大並行驗證數（預設：6，可透過 `OPENSPEC_CONCURRENCY` 環境變數設定） |
| `--no-interactive` | 停用互動提示                               |

**範例：**

```bash
# 互動式驗證
openspec validate

# 驗證特定變更
openspec validate add-dark-mode

# 驗證全部變更
openspec validate --changes

# 全部驗證並 JSON 輸出（CI 或腳本用）
openspec validate --all --json

# 嚴格模式且增加並行度
openspec validate --all --strict --concurrency 12
```

**輸出（文字）：**

```
Validating add-dark-mode...
  ✓ proposal.md valid
  ✓ specs/ui/spec.md valid
  ⚠ design.md: missing "Technical Approach" section

1 warning found
```

**輸出（JSON）：**

```json
{
  "version": "1.0.0",
  "results": {
    "changes": [
      {
        "name": "add-dark-mode",
        "valid": true,
        "warnings": ["design.md: missing 'Technical Approach' section"]
      }
    ]
  },
  "summary": {
    "total": 1,
    "valid": 1,
    "invalid": 0
  }
}
```

---

## 生命週期指令

### `openspec archive`

封存已完成的變更，並將 delta 規格合併回主規格。

```
openspec archive [change-name] [options]
```

**參數：**

| 參數          | 必填 | 說明                     |
| ------------- | ---- | ------------------------ |
| `change-name` | 否   | 要封存的變更（未填則提示） |

**選項：**

| 選項             | 說明                               |
| ---------------- | ---------------------------------- |
| `-y, --yes`      | 跳過確認提示                       |
| `--skip-specs`   | 跳過規格更新（適用基礎設施/工具/文件更動） |
| `--no-validate`  | 跳過驗證（需確認）                 |

**範例：**

```bash
# 互動封存
openspec archive

# 封存特定變更
openspec archive add-dark-mode

# 無提示自動封存（CI/腳本用）
openspec archive add-dark-mode --yes

# 不影響規格的工具變更封存
openspec archive update-ci-config --skip-specs
```

**工作流程：**

1. 驗證變更（除非使用 `--no-validate`）
2. 確認提示（除非使用 `--yes`）
3. 將 delta 規格合併至 `openspec/specs/`
4. 將變更資料夾移動至 `openspec/changes/archive/YYYY-MM-DD-<name>/`

---

## 工作流程指令

這些指令支援基於產物的 OPSX 工作流程，適用於人類檢查進度及代理判斷下一步。

### `openspec status`

顯示某變更的產物完成狀態。

```
openspec status [options]
```

**選項：**

| 選項          | 說明                     |
| ------------- | ------------------------ |
| `--change <id>` | 變更名稱（未填則提示）    |
| `--schema <name>` | 架構覆蓋（從變更設定自動偵測）  |
| `--json`      | 以 JSON 輸出             |

**範例：**

```bash
# 互動式狀態檢查
openspec status

# 查詢特定變更狀態
openspec status --change add-dark-mode

# JSON 格式供代理使用
openspec status --change add-dark-mode --json
```

**輸出（文字）：**

```
Change: add-dark-mode
Schema: spec-driven

Artifacts:
  ✓ proposal     proposal.md exists
  ✓ specs        specs/ exists
  ◆ design       ready (requires: specs)
  ○ tasks        blocked (requires: design)

Next: Create design using /opsx:continue
```

**輸出（JSON）：**

```json
{
  "change": "add-dark-mode",
  "schema": "spec-driven",
  "artifacts": [
    {"id": "proposal", "status": "complete", "path": "proposal.md"},
    {"id": "specs", "status": "complete", "path": "specs/"},
    {"id": "design", "status": "ready", "requires": ["specs"]},
    {"id": "tasks", "status": "blocked", "requires": ["design"]}
  ],
  "next": "design"
}
```

---

### `openspec instructions`

取得產物建立或任務執行的詳細指示。AI 代理用來判斷下一步要做什麼。

```
openspec instructions [artifact] [options]
```

**參數：**

| 參數      | 必填 | 說明                                |
| --------- | ---- | ----------------------------------- |
| `artifact` | 否   | 產物 ID：`proposal`, `specs`, `design`, `tasks`, 或 `apply` |

**選項：**

| 選項          | 說明                     |
| ------------- | ------------------------ |
| `--change <id>` | 變更名稱（非互動模式必填） |
| `--schema <name>` | 架構覆蓋               |
| `--json`      | 以 JSON 輸出             |

**特殊用法：** 使用 `apply` 作為產物名稱可獲得任務執行指示。

**範例：**

```bash
# 取得下一產物指示
openspec instructions --change add-dark-mode

# 取得特定產物指示
openspec instructions design --change add-dark-mode

# 取得 apply/執行指示
openspec instructions apply --change add-dark-mode

# 以 JSON 輸出供代理使用
openspec instructions design --change add-dark-mode --json
```

**輸出內容包含：**

- 產物模板內容
- 專案設定的上下文
- 依賴產物的內容
- 每個產物在設定中的規則

---

### `openspec templates`

顯示架構中所有產物模板的解析路徑。

```
openspec templates [options]
```

**選項：**

| 選項          | 說明                       |
| ------------- | -------------------------- |
| `--schema <name>` | 指定架構（預設：`spec-driven`） |
| `--json`      | 以 JSON 輸出               |

**範例：**

```bash
# 顯示預設架構模板路徑
openspec templates

# 顯示自訂架構模板
openspec templates --schema my-workflow

# JSON 輸出供程式使用
openspec templates --json
```

**輸出（文字）：**

```
Schema: spec-driven

Templates:
  proposal  → ~/.openspec/schemas/spec-driven/templates/proposal.md
  specs     → ~/.openspec/schemas/spec-driven/templates/specs.md
  design    → ~/.openspec/schemas/spec-driven/templates/design.md
  tasks     → ~/.openspec/schemas/spec-driven/templates/tasks.md
```

---

### `openspec schemas`

列出可用工作流程架構及其描述與產物流程。

```
openspec schemas [options]
```

**選項：**

| 選項       | 說明         |
| ---------- | ------------ |
| `--json`  | 以 JSON 輸出 |

**範例：**

```bash
openspec schemas
```

**輸出：**

```
Available schemas:

  spec-driven (package)
    The default spec-driven development workflow
    Flow: proposal → specs → design → tasks

  my-custom (project)
    Custom workflow for this project
    Flow: research → proposal → tasks
```

---

## 架構指令

用於創建與管理自訂工作流程架構。

### `openspec schema init`

建立新的專案本地架構。

```
openspec schema init <name> [options]
```

**參數：**

| 參數  | 必填 | 說明             |
| ----- | ---- | ---------------- |
| `name` | 是   | 架構名稱（kebab-case） |

**選項：**

| 選項             | 說明                                     |
| ---------------- | ---------------------------------------- |
| `--description <text>` | 架構描述                         |
| `--artifacts <list>` | 逗號分隔的產物 ID（預設：`proposal,specs,design,tasks`） |
| `--default`       | 設為專案預設架構                         |
| `--no-default`    | 不提示是否設為預設                     |
| `--force`        | 覆寫已存在架構                         |
| `--json`         | 以 JSON 輸出                           |

**範例：**

```bash
# 互動式建立架構
openspec schema init research-first

# 非互動式指定產物
openspec schema init rapid \
  --description "Rapid iteration workflow" \
  --artifacts "proposal,tasks" \
  --default
```

**建立內容：**

```
openspec/schemas/<name>/
├── schema.yaml           # 架構定義
└── templates/
    ├── proposal.md       # 各產物的模板
    ├── specs.md
    ├── design.md
    └── tasks.md
```

---

### `openspec schema fork`

複製現有架構至專案以便自訂。

```
openspec schema fork <source> [name] [options]
```

**參數：**

| 參數    | 必填 | 說明                   |
| ------- | ---- | ---------------------- |
| `source` | 是   | 要複製的架構           |
| `name`  | 否   | 新架構名稱（預設：`<source>-custom`） |

**選項：**

| 選項     | 說明           |
| -------- | -------------- |
| `--force`| 覆寫目標架構   |
| `--json` | 以 JSON 輸出   |

**範例：**

```bash
# 複製內建 spec-driven 架構
openspec schema fork spec-driven my-workflow
```

---

### `openspec schema validate`

驗證架構結構與模板正確性。

```
openspec schema validate [name] [options]
```

**參數：**

| 參數  | 必填 | 說明                   |
| ----- | ---- | ---------------------- |
| `name` | 否   | 要驗證的架構（省略則驗證全部） |

**選項：**

| 選項          | 說明               |
| ------------- | ------------------ |
| `--verbose`   | 顯示詳細驗證步驟   |
| `--json`      | 以 JSON 輸出       |

**範例：**

```bash
# 驗證特定架構
openspec schema validate my-workflow

# 驗證全部架構
openspec schema validate
```

---

### `openspec schema which`

顯示架構的解析來源（方便除錯優先權）。

```
openspec schema which [name] [options]
```

**參數：**

| 參數  | 必填 | 說明       |
| ----- | ---- | ---------- |
| `name` | 否   | 架構名稱   |

**選項：**

| 選項       | 說明               |
| ---------- | ------------------ |
| `--all`    | 列出所有架構及其來源 |
| `--json`   | 以 JSON 輸出       |

**範例：**

```bash
# 查詢架構來源
openspec schema which spec-driven
```

**輸出：**

```
spec-driven resolves from: package
  Source: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven
```

**架構優先順序：**

1. 專案目錄：`openspec/schemas/<name>/`
2. 使用者目錄：`~/.local/share/openspec/schemas/<name>/`
3. 套件內建架構

---

## 設定指令

### `openspec config`

查看及修改全域 OpenSpec 設定。

```
openspec config <subcommand> [options]
```

**子指令：**

| 子指令      | 說明               |
| ----------- | ------------------ |
| `path`      | 顯示設定檔位置     |
| `list`      | 列出所有設定       |
| `get <key>` | 取得指定值         |
| `set <key> <value>` | 設定指定值    |
| `unset <key>` | 移除指定鍵         |
| `reset`     | 重置為預設值       |
| `edit`      | 於 `$EDITOR` 中編輯 |

**範例：**

```bash
# 顯示設定檔路徑
openspec config path

# 列出所有設定
openspec config list

# 取得特定值
openspec config get telemetry.enabled

# 設定值
openspec config set telemetry.enabled false

# 明確設定字串值
openspec config set user.name "My Name" --string

# 移除自訂設定
openspec config unset user.name

# 重置所有設定（含確認）
openspec config reset --all --yes

# 於編輯器中修改設定
openspec config edit
```

---

## 工具指令

### `openspec feedback`

提交 OpenSpec 相關反饋，會在 GitHub 建立議題。

```
openspec feedback <message> [options]
```

**參數：**

| 參數     | 必填 | 說明       |
| -------- | ---- | ---------- |
| `message` | 是   | 反饋訊息   |

**選項：**

| 選項         | 說明          |
| ------------ | ------------- |
| `--body <text>` | 詳細說明    |

**需求：** 必須安裝並認證 GitHub CLI (`gh`)。

**範例：**

```bash
openspec feedback "Add support for custom artifact types" \
  --body "I'd like to define my own artifact types beyond the built-in ones."
```

---

### `openspec completion`

管理 OpenSpec CLI 的 shell 補全。

```
openspec completion <subcommand> [shell]
```

**子指令：**

| 子指令        | 說明                   |
| ------------- | ---------------------- |
| `generate [shell]` | 輸出補全腳本到標準輸出   |
| `install [shell]`  | 安裝指定 shell 的補全   |
| `uninstall [shell]`| 移除已安裝的補全       |

**支援 shell：** `bash`, `zsh`, `fish`, `powershell`

**範例：**

```bash
# 安裝補全（自動偵測 shell）
openspec completion install

# 針對特定 shell 安裝補全
openspec completion install zsh

# 產生腳本以供手動安裝
openspec completion generate bash > ~/.bash_completion.d/openspec

# 移除補全
openspec completion uninstall
```

---

## 離開代碼

| 代碼 | 意義                 |
| ---- | -------------------- |
| `0`  | 成功                 |
| `1`  | 錯誤（驗證失敗、檔案遺失等） |

---

## 環境變數

| 變數              | 說明                              |
| ----------------- | --------------------------------- |
| `OPENSPEC_CONCURRENCY` | 批次驗證的預設並行數（預設：6） |
| `EDITOR` 或 `VISUAL`   | `openspec config edit` 使用的編輯器 |
| `NO_COLOR`           | 設定後禁用彩色輸出                |

---

## 相關文件

- [Commands](commands.md) - AI 斜線命令（`/opsx:new`、`/opsx:apply` 等）
- [Workflows](workflows.md) - 常見模式與適用場合
- [Customization](customization.md) - 創建自訂架構與模板
- [Getting Started](getting-started.md) - 新手入門指南