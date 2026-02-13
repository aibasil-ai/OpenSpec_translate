# ai-tool-paths 規範

## 目的

定義 AI 程式碼工具技能目錄的路徑設定，讓技能生成功能能依據 Agent Skills 規範，針對不同工具生成技能。

## 需求

## 新增需求

### 需求：AIToolOption skillsDir 欄位

`AIToolOption` 介面必須包含一個選用的 `skillsDir` 欄位，用以設定技能生成的路徑。

#### 情境：介面包含 skillsDir 欄位

- **當** 在 `AI_TOOLS` 中定義支援技能生成功能的工具項目時
- **則** 該項目必須包含 `skillsDir` 欄位，指明專案本地的基底目錄（例如 `.claude`）

#### 情境：技能路徑符合 Agent Skills 規範

- **當** 為具有 `skillsDir: '.claude'` 的工具生成技能時
- **則** 技能必須寫入 `<projectRoot>/<skillsDir>/skills/` 目錄
- **且** 根據 Agent Skills 規範，須在目錄後加上 `/skills` 後綴

### 需求：支援工具的路徑設定

`AI_TOOLS` 陣列中，支援 Agent Skills 規範的工具必須包含 `skillsDir` 欄位。

#### 情境：定義 Claude Code 的路徑

- **當** 查詢 `claude` 工具時
- **則** `skillsDir` 必須設定為 `.claude`

#### 情境：定義 Cursor 的路徑

- **當** 查詢 `cursor` 工具時
- **則** `skillsDir` 必須設定為 `.cursor`

#### 情境：定義 Windsurf 的路徑

- **當** 查詢 `windsurf` 工具時
- **則** `skillsDir` 必須設定為 `.windsurf`

#### 情境：無 skillsDir 的工具

- **當** 工具未定義 `skillsDir`
- **則** 技能生成功能必須回報錯誤，訊息指出該工具不支援

### 需求：跨平台路徑處理

系統必須正確處理不同作業系統的路徑。

#### 情境：Windows 上的路徑建構

- **當** 在 Windows 系統上建構技能路徑
- **則** 必須使用 `path.join()` 進行路徑建構
- **且** 不得硬編碼正斜線（/）

#### 情境：Unix 上的路徑建構

- **當** 在 macOS 或 Linux 上建構技能路徑
- **則** 也必須使用 `path.join()` 保持一致性