## 新增需求

### 需求：遺留產物檢測

系統**必須**能夠偵測來自早期 init 版本的遺留 OpenSpec 產物。

#### 場景：偵測遺留設定檔

- **當** 在既有專案執行 `openspec init`
- **則** 系統**必須**檢查帶有 OpenSpec 標記的設定檔：
  - `CLAUDE.md`
  - `.cursorrules`
  - `.windsurfrules`
  - `.clinerules`
  - `.kilocode_rules`
  - `.github/copilot-instructions.md`
  - `.amazonq/instructions.md`
  - `CODEBUDDY.md`
  - `IFLOW.md`
  - 以及所有遺留 ToolRegistry 內的工具設定檔

#### 場景：偵測遺留斜線指令目錄

- **當** 在既有專案執行 `openspec init`
- **則** 系統**必須**檢查舊版斜線指令目錄：
  - `.claude/commands/openspec/`
  - `.cursor/commands/openspec/`（注意：舊格式在 commands 根目錄使用 `openspec-*.md`）
  - `.windsurf/workflows/openspec-*.md`
  - 以及 legacy SlashCommandRegistry 中所有工具的對應目錄

#### 場景：偵測遺留 OpenSpec 架構檔案

- **當** 在既有專案執行 `openspec init`
- **則** 系統**必須**檢查：
  - `openspec/AGENTS.md`
  - `openspec/project.md`（僅用於遷移提示，**不刪除**）
  - 專案根目錄的 `AGENTS.md` 且帶有 OpenSpec 標記

### 需求：遺留清理確認

系統**必須**在移除遺留產物前詢問使用者是否確認。

#### 場景：偵測到遺留產物時提示清理

- **當** 偵測到遺留產物
- **則** 系統**必須**顯示偵測到的檔案清單
- **並且** 提示訊息：「偵測到遺留檔案。是否升級並清理？[Y/n]」
- **且** 若使用者按下 Enter，預設為 Yes

#### 場景：使用者確認清理

- **當** 使用者輸入 Y 或按 Enter
- **則** 系統**必須**移除遺留產物
- **並且** 繼續技能基礎設定流程

#### 場景：使用者拒絕清理

- **當** 使用者輸入 N
- **則** 系統**必須**中止初始化
- **並且** 顯示提示訊息，建議手動清理或使用 `--force` 參數

#### 場景：非互動模式

- **當** 以 `--no-interactive` 運行或在 CI 環境下
- **且** 偵測到遺留產物
- **則** 系統**必須**中止並以 1 結束
- **並且** 顯示偵測到的遺留產物
- **並提示** 可以改用互動模式或加上 `--force` 參數

### 需求：設定檔內容外科式刪除

系統**必須**在移除設定檔裡的 OpenSpec 標記時，保存使用者內容。

#### 場景：設定檔僅含 OpenSpec 內容

- **當** 設定檔內只包含 OpenSpec 標記區塊（外圍可有空白字元）
- **則** 系統**必須**移除該 OpenSpec 標記區塊
- **並且** 保留該檔案（即使變成空檔或僅有空白字元）
- **且不可**刪除該檔案（因設定檔屬於使用者專案根目錄）

#### 場景：設定檔含混合內容

- **當** 設定檔中除了 OpenSpec 標記區塊外，還有其他內容
- **則** 系統**必須**僅移除 `<!-- OPENSPEC:START -->` 到 `<!-- OPENSPEC:END -->` 中間區塊
- **並且** 保留標記上下所有其他內容
- **且** 清理移除後因斷行產生的雙空行

#### 場景：根目錄 AGENTS.md 含混合內容

- **當** 專案根目錄的 `AGENTS.md` 含有 OpenSpec 標記區塊與其他內容
- **則** 系統**必須**僅移除 OpenSpec 標記區塊
- **並且** 保留其餘內容

### 需求：遺留目錄移除

系統**必須**完全移除遺留的斜線指令目錄。

#### 場景：移除舊斜線指令目錄

- **當** 存在遺留斜線指令目錄（例如 `.claude/commands/openspec/`）
- **則** 系統**必須**刪除該目錄與所有內容
- **且不可**刪除上層目錄（例如 `.claude/commands/` 需保留）

#### 場景：移除遺留 AGENTS.md

- **當** 存在 `openspec/AGENTS.md`
- **則** 系統**必須**刪除該檔案
- **且不可**刪除 `openspec/` 目錄本身

### 需求：project.md 遷移提示

系統**必須**保留 `project.md`，並以遷移提示取代刪除動作。

#### 場景：升級過程中存在 project.md

- **當** 遺留清理時偵測到 `openspec/project.md` 存在
- **則** 系統**不會**刪除該檔案
- **並且** 在輸出中顯示遷移提示：
  ```
  Manual migration needed:
    → openspec/project.md still exists
      Move useful content to config.yaml's "context:" field, then delete
  ```

#### 場景：project.md 遷移原因說明

- **給定** `project.md` 可能包含使用者撰寫的專案文件
- **且** `config.yaml` 的 context 欄位有相同用途（可自動注入產物）
- **當** 顯示遷移提示時
- **則** 使用者可自行遷移，或使用 `/opsx:explore` 指令尋求 AI 協助

### 需求：清理報告

系統**必須**於清理完成時回報已清理的項目。

#### 場景：顯示清理摘要

- **當** 遺留清理完成
- **則** 系統**必須**顯示摘要區段：
  ```
  Cleaned up legacy files:
    ✓ Removed OpenSpec markers from CLAUDE.md
    ✓ Removed .claude/commands/openspec/ (replaced by /opsx:*)
    ✓ Removed openspec/AGENTS.md (no longer needed)
  ```
- **且若** `openspec/project.md` 存在
- **則** 顯示獨立遷移提示區段：
  ```
  Manual migration needed:
    → openspec/project.md still exists
      Move useful content to config.yaml's "context:" field, then delete
  ```

#### 場景：未偵測到遺留產物

- **當** 未發現遺留產物
- **則** 系統**不會**顯示清理摘要區段
- **並且** 直接進行技能設定流程