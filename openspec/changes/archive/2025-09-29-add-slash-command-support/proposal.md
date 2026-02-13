# 為程式編寫助手新增斜線指令支援

## 摘要
- 讓 OpenSpec 能為支援的程式編寫助手（Claude Code 與 Cursor）產生並更新自訂斜線指令。
- 提供三個與 OpenSpec 工作流程一致的斜線指令：proposal（啟動變更提案）、apply（實施）、archive（封存）。
- 共享斜線指令範本於不同助手間，以簡化未來擴充。

## 動機
開發者使用不同的程式編寫助手及編輯器。對 OpenSpec 工作流程使用一致的斜線指令，可減少工具間摩擦，確保觸發工作流程有標準作法。此方案同時支援 Claude Code 與 Cursor，為未來更多支援斜線指令功能的助手打下基礎。

## 提案
1. 在 `openspec init` 期間，當使用者選擇受支援的工具時，產生三個 OpenSpec 工作流程階段的斜線指令設定：
   - Claude（有命名空間）：`/openspec/proposal`、`/openspec/apply`、`/openspec/archive`。
   - Cursor（扁平且有前綴）：`/openspec-proposal`、`/openspec-apply`、`/openspec-archive`。
   - 含義：
     - Create – 搭建變更草稿（ID、`proposal.md`、`tasks.md`、增量規範）；嚴格驗證。
     - Apply – 實作已核准的變更；完成任務；嚴格驗證。
     - Archive – 部署後封存；必要時更新規範。
   - 每個指令檔案必須內嵌精簡、分步指示，內容來自 `openspec/README.md`（請參見範本文字段落）。
2. 以工具分類存放斜線指令檔案：
   - Claude Code：`.claude/commands/openspec/{proposal,apply,archive}.md`
   - Cursor：`.cursor/commands/{openspec-proposal,openspec-apply,openspec-archive}.md`
   - 確保建立所有必要的巢狀目錄。
3. 指令檔格式與元資料：
   - 採用 Markdown 格式，且工具支持時可添加 YAML frontmatter 以記錄工具元資料（名稱/標題、描述、類別/標籤）。
   - 僅在正文區加上 OpenSpec 標記，絕不在 frontmatter 內插入。
   - 可見的斜線名稱、檔名與 frontmatter 中的 `name`/`id` 保持一致（例如 `proposal`、`openspec-proposal`）。
   - 命名空間：將指令分類於「OpenSpec」下，優先使用唯一 ID（如 `openspec-proposal`）以避免衝突。
4. 集中管理範本：將指令正文定義一次，各工具共用；針對工具差異僅添加極簡包裝（frontmatter、分類、檔名）。
5. 在 `openspec update` 執行時，只更新（覆蓋）現有的斜線指令檔案內容（以標記區塊為準），不建立缺失檔案或新工具所需檔案。

## 設計概念
- 引入 `SlashCommandConfigurator` 以管理每個工具的多個檔案。
  - 揭露多目標（而非單一 `configFileName`）（例如 `getTargets(): Array<{ path: string; kind: 'slash'; id: string }>`）。
  - 提供用於初始化的 `generateAll(projectPath, openspecDir)` 與更新的 `updateExisting(projectPath, openspecDir)`。
- 各工具的 Adapter 僅處理 frontmatter 與路徑設定，正文則使用共享範本。
- 範本由 `TemplateManager` 管理，含有輔助函式可自 `openspec/README.md` 擷取簡潔且具權威性的片段。
- 更新流程中紀錄每檔更新結果，讓使用者明確知道哪些斜線指令被刷新。

### 標記放置
- 標記必須只包覆 Markdown 主體內容：
  - frontmatter（如有）置於最前。
  - 再來是 `<!-- OPENSPEC:START -->` …主體… `<!-- OPENSPEC:END -->`。
  - 避免將標記置入 YAML 區塊，以免解析錯誤。

### 冪等性與建立規則
- `init`：針對選定工具一次建立全套三個檔案；後續同一工具的 `init` 不覆寫既有檔案。
- `update`：僅刷新存在檔案，略過缺失檔案且不新增。
- 建立 `.claude/commands/openspec/` 與 `.cursor/commands/` 目錄由設定器負責。

### 指令命名與體驗
- Claude Code：斜線命令中採用命名空間以利易讀與分組，例 `/openspec/proposal`、`/openspec/apply`、`/openspec/archive`。
- Cursor：全部採用扁平命名並加上 `openspec-` 前綴，例如 `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`。支援分類時以 `category: OpenSpec` 分組。
- 一致性：檔名、顯示的斜線指令名稱及 frontmatter 中的 `id` 保持對齊（如 `id: openspec-apply`）。
- 遷移：`update` 階段不重命名既有指令，僅在 `init` 或明確遷移步驟時採用新命名規則。

## 未決問題
- 確認各工具版本確切支援的 frontmatter 元資料；不支援時則省略 frontmatter，僅輸出 Markdown 主體。
- 確認目標版本的 Cursor 指令檔放置路徑；若不支援 frontmatter 則以 Markdown 主體為主。
- 根據用戶需求評估是否新增其他指令（例如 `/show-change`、`/validate-all`）。

## 替代方案
- 為各工具硬編斜線指令內容（拒絕，因重複內容會增加維護成本）。
- 延後 Cursor 支援直至設定穩定（部分接受）：透過功能旗標控制 Cursor 支援，待實環境檢測穩定後釋出。

## 風險
- 工具設定格式可能變動，需更新 frontmatter 與包裝。
- 錯誤路徑或類別設定可能導致指令隱藏，需加入路徑存在性檢查與清晰日誌。
- 標記錯置（如插入 frontmatter）可能導致解析錯誤，必須在測試中強制規則。

## 未來工作
- 支援更多具備斜線指令 API 的編輯器或助手。
- 允許使用者在 `openspec init` 時自訂指令名稱與分類。
- 提供專用指令以重新產生斜線指令，而非執行完整 `update`。

## 檔案格式範例
下例示範期望結構。若工具不支援 frontmatter，則省略 YAML 區塊，只保留標記與主體。

### Claude Code：`.claude/commands/openspec/proposal.md`
```markdown
---
name: OpenSpec: Proposal
description: Scaffold a new OpenSpec change and validate strictly.
category: OpenSpec
tags: [openspec, change]
---
<!-- OPENSPEC:START -->
...command body from shared template...
<!-- OPENSPEC:END -->
```

斜線指令呼叫方式：`/openspec/proposal`（命名空間）

### Cursor：`.cursor/commands/openspec-proposal.md`
```markdown
---
name: /openspec-proposal
id: openspec-proposal
category: OpenSpec
description: Scaffold a new OpenSpec change and validate strictly.
---
<!-- OPENSPEC:START -->
...command body from shared template...
<!-- OPENSPEC:END -->
```

斜線指令呼叫方式：`/openspec-proposal`（扁平，帶前綴）

## 範本文字段落
範本需簡潔且具執行性，且採自 `openspec/README.md` 避免內容重複。每個指令主體包含：
- 防呆機制：必要時問 1–2 個釐清問題；遵守最小複雜度規則；Node.js 專案推薦使用 `pnpm`。
- 根據階段（proposal、apply、archive）列出步驟，包括嚴謹的驗證命令。
- 提供 `openspec show`、`openspec list` 和驗證失敗時的排錯指引。

## 測試策略
- 對每工具產出的檔案執行 Golden snapshot（frontmatter + 標記 + 主體）。
- 部分存在測試：若僅有 1–2 個檔案存在，則更新只刷新存在檔，且不新增檔案。
- 標記放置測試：確保標記不會出現在 frontmatter 內，並涵蓋缺失或重複標記的容錯恢復。
- 日誌測試：`update` 階段應報告每個斜線指令檔的更新情況。