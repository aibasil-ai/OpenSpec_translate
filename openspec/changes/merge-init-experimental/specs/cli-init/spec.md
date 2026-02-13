## 修改後需求

### 需求：目錄建立

指令 SHALL 建立 OpenSpec 目錄結構及設定檔。

#### 場景：建立 OpenSpec 結構

- **當** 執行 `openspec init`
- **則** 建立以下目錄結構：
```
openspec/
├── config.yaml
├── specs/
└── changes/
    └── archive/
```

### 需求：AI 工具設定

指令 SHALL 透過可搜尋的多選介面設定 AI 程式助理的技能與斜線指令。

#### 場景：提示選擇 AI 工具

- **當** 以互動模式執行
- **則** 顯示含有 OpenSpec logo 的動畫歡迎畫面
- **且** 呈現可搜尋多選清單，顯示所有可用工具
- **且** 已設定的工具標示為 "(configured ✓)"
- **且** 預先勾選已設定的工具以便快速更新
- **且** 已設定的工具排序優先顯示
- **且** 可透過輸入文字過濾搜尋

#### 場景：選擇要設定的工具

- **當** 使用者選擇工具並確認
- **則** 為每個選擇的工具產生 `.<tool>/skills/` 目錄下的技能
- **且** 為每個選擇的工具產生 `.<tool>/commands/opsx/` 目錄下的斜線指令
- **且** 建立 `openspec/config.yaml` 預設 schema 設定檔

### 需求：技能產生

指令 SHALL 為所選 AI 工具產生 Agent 技能。

#### 場景：為工具產生技能

- **當** 初始化時選擇某工具
- **則** 在 `.<tool>/skills/` 中建立以下 9 個技能資料夾：
  - `openspec-explore/SKILL.md`
  - `openspec-new-change/SKILL.md`
  - `openspec-continue-change/SKILL.md`
  - `openspec-apply-change/SKILL.md`
  - `openspec-ff-change/SKILL.md`
  - `openspec-verify-change/SKILL.md`
  - `openspec-sync-specs/SKILL.md`
  - `openspec-archive-change/SKILL.md`
  - `openspec-bulk-archive-change/SKILL.md`
- **且** 每個 SKILL.md 包含有 name 與 description 的 YAML frontmatter
- **且** 每個 SKILL.md 包含該技能的操作指令

### 需求：斜線指令產生

指令 SHALL 為所選 AI 工具產生 opsx 斜線指令。

#### 場景：為工具產生斜線指令

- **當** 初始化時選擇某工具
- **則** 建立 9 個斜線指令檔案，使用該工具的指令適配器：
  - `/opsx:explore`
  - `/opsx:new`
  - `/opsx:continue`
  - `/opsx:apply`
  - `/opsx:ff`
  - `/opsx:verify`
  - `/opsx:sync`
  - `/opsx:archive`
  - `/opsx:bulk-archive`
- **且** 依該工具之路徑慣例建立（例如 Claude 為 `.claude/commands/opsx/`）
- **且** 包含工具特有的 frontmatter 格式

### 需求：成功輸出

指令 SHALL 在成功初始化後，提供清楚且具可行性的下一步指示。

#### 場景：顯示成功訊息

- **當** 初始化成功完成
- **則** 顯示分類摘要：
  - "Created: <tools>"，表示新設定的工具
  - "Refreshed: <tools>"，表示已設定且更新的工具
  - 顯示產生的技能及指令數量
- **且** 顯示入門指南，包括：
  - `/opsx:new` - 開始新變更
  - `/opsx:continue` - 建立下一個工件
  - `/opsx:apply` - 執行任務
- **且** 顯示文件與回饋連結

#### 場景：顯示重啟指示

- **當** 初始化成功且工具有新增或更新
- **則** 顯示指示提醒使用者重啟 IDE 以使斜線指令生效

### 需求：設定檔產生

指令 SHALL 建立 OpenSpec 設定檔並含 schema 設定。

#### 場景：建立 config.yaml

- **當** 初始化完成
- **且** config.yaml 尚不存在
- **則** 建立 `openspec/config.yaml` 預設 schema 設定檔
- **且** 輸出中顯示設定檔路徑

#### 場景：保留已存在的 config.yaml

- **當** 以 extend 模式執行初始化
- **且** `openspec/config.yaml` 已存在
- **則** 保留現有設定檔
- **且** 輸出中顯示 "(exists)" 標示

### 需求：非互動模式

指令 SHALL 支援透過命令列選項之非互動模式操作。

#### 場景：非互動模式選擇所有工具

- **當** 使用 `--tools all` 執行
- **則** 自動選擇所有可用 AI 工具，無需提示
- **且** 進行技能及指令產生

#### 場景：非互動模式選擇特定工具

- **當** 使用 `--tools claude,cursor` 執行
- **則** 解析逗號分隔的工具 ID
- **且** 只為指定工具產生技能與指令

#### 場景：非互動模式跳過工具設定

- **當** 使用 `--tools none` 執行
- **則** 僅建立 openspec 目錄結構及 config.yaml
- **且** 跳過技能與指令產生

### 需求：實驗性指令別名

指令 SHALL 保持與實驗性指令之向後相容性。

#### 場景：執行 openspec experimental

- **當** 使用者執行 `openspec experimental`
- **則** 轉由 `openspec init` 執行
- **且** 該指令不會出現在說明輸出中

## 移除需求

### 需求：檔案產生

**原因**：AGENTS.md 與 project.md 不再產生，技能已含所有必要指令。

**遷移**：技能位於 `.<tool>/skills/`，提供所有 OpenSpec 工作流程指令，無需手動檔案。

### 需求：AI 工具設定細節

**原因**：原先 config 檔（CLAUDE.md、.cursorrules 等）改由技能取代。

**遷移**：使用位於 `.<tool>/skills/` 的技能替代 config 檔，技能提供更完整且工具特有的說明。

### 需求：斜線指令設定

**原因**：舊有 `/openspec:*` 指令被功能更豐富的 `/opsx:*` 指令取代。

**遷移**：使用 `/opsx:new`、`/opsx:continue`、`/opsx:apply` 取代 `/openspec:proposal`、`/openspec:apply`、`/openspec:archive`。

### 需求：根目錄指令 stub

**原因**：不再需要根目錄的 AGENTS.md stub，技能已提供工具特定說明。

**遷移**：技能由支援工具自動載入，無需根目錄 stub。