## 背景說明

OpenSpec 使用工作流程（workflow）結構模式來定義變更提案的工件序列。現階段，結構模式會從三個位置解析（專案 → 使用者 → 套件），但管理自訂結構模式時必須手動建立檔案，且無工具支援。解析基礎架構已存在於 `src/core/artifact-graph/resolver.ts`，但尚未透過 CLI 揭露結構模式管理相關操作。

使用者若想自訂工作流程必須：
1. 手動在 `openspec/schemas/<name>/` 下建立目錄結構
2. 複製並修改 `schema.yaml`，且無驗證機制
3. 透過直接檢查檔案系統來除錯解析問題

這種方式造成自訂結構模式的摩擦，並於結構錯誤時導致執行期錯誤。

## 目標與非目標

**目標：**
- 提供 CLI 指令以執行常用結構模式管理
- 支援互動式結構模式建立，並提供引導式提示
- 允許以現有結構模式為起點進行 Fork 自訂
- 在執行期前呈現結構模式驗證錯誤
- 協助除錯解析優先順序及遮蔽情況

**非目標：**
- 編輯結構模式內容（用戶直接編輯 YAML 或透過 `$EDITOR`）
- 結構模式發佈或分享機制
- 結構模式版本管理或遷移工具
- 模板檔內容驗證（僅檢查是否存在）
- 複雜的結構模式繼承或組合（僅簡單 Fork）

## 決策記錄

### 1. 指令結構：`openspec schema <subcommand>`

新增一個指令群組，遵循現有 `openspec config` 與 `openspec completion` 的模式。

**原因：**以名詞（schema）分類相關指令，符合現有 CLI 慣例，且為未來結構模式新增指令提供自然命名空間。

**考慮選項：**
- 平坦命令如 `openspec schema-init`, `openspec schema-fork`：捨棄，因為會擾亂頂層命令空間，且不易擴充。
- 扩展既有命令如 `openspec init --schema`：捨棄，因為結構模式管理與專案初始化職責不同。

### 2. 實作位置

新增檔案 `src/commands/schema.ts`，提供 `registerSchemaCommand(program: Command)` 函式，註冊 `schema` 指令群組與所有子指令。

**原因：**與現有 `config.ts` 保持相同組織方式，符合其他指令群組模式。

### 3. 結構模式驗證方式

驗證內容：
1. `schema.yaml` 是否存在且為有效 YAML
2. 能否成功透過 `types.ts` 的 Zod schema 解析
3. 結構中所有引用模板檔案是否存在於該結構目錄下
4. 工件依賴關係圖無環（利用現有拓撲排序檢查）

**原因：**重用現有驗證架構（來自 `schema.ts` 的 `parseSchema`），並延伸模板檔案存在性檢查，能捕捉多數常見錯誤且不重複驗證邏輯。

**考慮選項：**
- 深度模板驗證（檢查 frontmatter、語法）：捨棄，視為過度設計，模板內容為自由格式 Markdown。

### 4. `schema init` 互動提示

採用已為依賴的 `@inquirer/prompts`：
- schema 名稱輸入，並驗證為 kebab-case
- schema 描述輸入
- 多選工件列表並附說明
- 選擇是否設為專案預設 schema

**原因：**與 `openspec init` 和 `openspec config reset` 的用戶體驗一致，提供引導式且輕量的交互流程。

### 5. Fork 來源解析

`schema fork <source>` 透過現有的 `getSchemaDir()` 函式解析來源 schema，並尊重完整解析優先序（專案 → 使用者 → 套件）。允許從任何可訪問的 schema 進行 Fork。

目標路徑固定為專案本地：`openspec/schemas/<name>/`

**原因：**
- Fork 指令用於專案特定自訂
- 使用者範圍自訂 schema 可手動新增
- 保持指令簡單，且預設目標路徑清晰

### 6. 輸出格式一致

所有指令支援 `--json` 參數，輸出機器可讀結果：
- `schema init`：`{ "created": true, "path": "...", "schema": "..." }`
- `schema fork`：`{ "forked": true, "source": "...", "destination": "..." }`
- `schema validate`：輸出與現有驗證指令格式相符的檢查報告
- `schema which`：`{ "name": "...", "source": "project|user|package", "path": "..." }`

純文字輸出使用 ora 轉圈動畫顯示進度，成功與錯誤訊息清晰。

**原因：**與現有 OpenSpec 指令保持一致，支援自動化與腳本環境。

### 7. `schema which` 指令設計

顯示指定 schema 名稱的解析細節：
- 來自何處（專案/使用者/套件）
- schema 目錄完整路徑
- 是否遮蔽（shadow）其他同名且優先度較低的 schema

**原因：**在多個同名 schema 共存時，此資訊對排查「為何指定 schema 未被使用」相當重要。

## 風險與權衡

**[模板腳手架可能過時]** → `schema init` 會產生預設工件集合（proposal、specs、design、tasks）。若內建結構模式演進，這些模板可能不符最新最佳實踐。
- *緩解方式*：文件說明 `init` 僅為簡易起點，建議以 `fork` 方式複製內建 schema 以取得最新範本。

**[互動提示於 CI 環境問題]** → 在非互動環境執行 `schema init` 可能導致等待輸入而掛起。
- *緩解方式*：支援 `--name`、`--description`、`--artifacts` 等旗標以非互動模式執行。偵測非 TTY 時給予友善錯誤提示。

**[驗證無法捕捉所有錯誤]** → 驗證會檢查結構完整性，但無法驗證語義正確性（例如模板與工件目的不符）。
- *緩解方式*：可接受此限制，完整語義驗證需理解模板意圖，超出範圍。

**[Fork 覆蓋風險]** → 若目標 schema 已存在，`fork` 可能無提示直接覆蓋。
- *緩解方式*：先檢查目標結構模式是否存在，若存在則須指定 `--force` 或進行互動式確認。