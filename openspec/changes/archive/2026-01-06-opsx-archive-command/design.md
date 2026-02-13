## 背景

實驗性工作流程 (OPSX) 提供完整的變更生命週期：
- `/opsx:new` - 使用 schema 建立新變更骨架
- `/opsx:continue` - 建立下一個工件
- `/opsx:ff` - 快速轉接所有工件
- `/opsx:apply` - 執行任務
- `/opsx:sync` - 同步 delta 規格到主規格

缺少的部分是封存。現有的 `openspec archive` 指令可用，但：
1. 以程式化方式套用規格（非 agent 驅動）
2. 不使用工件圖來檢查完成度
3. 與 OPSX 工作流程理念未整合

## 目標 / 非目標

**目標：**
- 新增 `/opsx:archive` skill 完成 OPSX 工作流程生命週期
- 使用工件圖進行 schema 感知的完成度檢查
- 與 `/opsx:sync` 整合以進行 agent 驅動的規格同步
- 保留 `.openspec.yaml` schema 資料在封存中

**非目標：**
- 取代現有的 `openspec archive` CLI 指令
- 改變 CLI 指令中規格的套用方式
- 修改工件圖或 schema 系統

## 決策

### 決策 1：僅以 skill 實作（不新增 CLI 指令）

`/opsx:archive` 將只作為 slash 命令/skill，不會新增 CLI 指令。

**理由**：現有 `openspec archive` CLI 指令已涵蓋核心封存功能（移動到 archive 資料夾，日期前綴）。OPSX 版只需不同的封存前檢查與選擇性同步提示，這些較適合由 agent 行為的 skill 負責。

**考慮的替代方案**：
- 在 `openspec archive` 新增參數（例如 `--experimental`）— 拒絕：增加 CLI 複雜性，難以維護兩套程式路徑
- 新增 CLI 指令 `openspec archive-experimental` — 拒絕：不必要的重複，agent skill 是 OPSX 模式

### 決策 2：封存前提示同步

skill 將檢查是否有未同步的 delta 規格，並在封存前提示使用者。

**理由**：OPSX 理念是透過 `/opsx:sync` 由 agent 智能合併。與常規封存指令程式化套用規格不同，先提示使用者是否要同步。保持流程彈性（使用者可選擇不同意而直接封存）。

**流程**：
1. 檢查該變更中是否有 `specs/` 資料夾
2. 若有，詢問：「此變更包含 delta 規格。是否要在封存前同步到主規格？」
3. 若使用者同意，執行 `/opsx:sync` 邏輯
4. 不論回答為何，皆繼續封存

### 決策 3：使用工件圖進行完成度檢查

skill 將使用 `openspec status --change "<name>" --json` 來檢查工件完成度，而非僅驗證 proposal.md 和規格。

**理由**：實驗工作流程具有 schema 感知。不同 schema 需要不同的必填工件。工件圖能識別當前 schema 中完成與未完成的工件。

**行為**：
- 若有未完成的工件，顯示警告
- 不阻擋封存（使用者可能有正當理由提前封存）
- 列出未完成的工件，讓使用者能做明智決定

### 決策 4：重用常規封存中的 tasks.md 完成度檢查

skill 將解析 tasks.md 並警告尚未完成的任務，與常規封存相同。

**理由**：任務完成度檢查無論工作流程為何都很有價值。邏輯簡單（計算 `- [ ]` 與 `- [x]`），無需特別的 OPSX 處理。

### 決策 5：移動變更到 archive/ 並加上日期前綴

保留與常規指令相同的封存行為：移動到 `openspec/changes/archive/YYYY-MM-DD-<name>/`。

**理由**：與既有封存慣例保持一致。`.openspec.yaml` 檔案隨同變更移動，保存 schema 元資料。

## 風險 / 取捨

**風險**：使用者混淆何時使用 `/opsx:archive` 與 `openspec archive`
→ **緩解**：文件中明確說明，若使用 OPSX 工作流程請用 `/opsx:archive`，否則用 `openspec archive`。兩者封存結果相同。

**風險**：使用者拒絕同步卻有 delta 規格時，同步不完整
→ **緩解**：提示為資訊型，使用者完全自主。他們或許想要不同步就封存（例如放棄的變更）。於輸出中記錄相關訊息。

**取捨**：OPSX 封存不做程式化套用規格
→ **接受**：這是有意為之。OPSX 理念強調 agent 驅動合併。若使用者想程式化套用請使用 `openspec archive`。