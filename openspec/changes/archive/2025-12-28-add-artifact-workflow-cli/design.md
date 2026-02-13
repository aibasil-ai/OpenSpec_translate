## 背景說明

這是 artifact 工作流程概念驗證（POC）的第 4 個切片。核心功能（ArtifactGraph、InstructionLoader、change-utils）已完成。此切片加入 CLI 命令，將 artifact 工作流程功能向使用者暴露。

**主要限制**：此功能為實驗性質。命令必須獨立實現，以便功能不成功時能輕鬆移除。

## 目標 / 非目標

- **目標：**
  - 透過 CLI 揭露 artifact 工作流程狀態與指示指令
  - 提供流暢的使用者體驗，採用頂層動詞命令
  - 同時支援易讀的文字輸出及 JSON 格式
  - 允許代理程式以程式化方式查詢工作流程狀態
  - 保持實作隔離，方便移除

- **非目標：**
  - 互動式 artifact 建立嚮導（未來工作）
  - 架構管理命令（稍後處理）
  - 自動偵測作用中的 change（CLI 採明確方式，代理推斷）

## 決策

### 命令結構：頂層動詞

命令採頂層結構以達成最高流暢度：

```
openspec status --change <id>
openspec next --change <id>
openspec instructions <artifact> --change <id>
openspec templates [--schema <name>]
openspec new change <name>
```

**理由：**
- 用戶體驗流暢，輸入按鍵最少
- 命令獨特性足夠避免衝突
- 易懂的心理模型

**妥協權衡：** 稍有命名空間污染，但命令清楚且能輕易移除。

### 實驗性隔離

所有 artifact 工作流程命令統一實作於單一檔案：

```
src/commands/artifact-workflow.ts
```

**移除此功能：**
1. 刪除 `src/commands/artifact-workflow.ts`
2. 從 `src/cli/index.ts` 移除約 5 行引用程式碼

不會影響其他檔案及穩定功能。

### CLI 結構與明確 `--change`

所有涉及變更的命令皆強制需明確指定 `--change <id>`：

```bash
openspec status --change add-auth   # 明確指令，可執行
openspec status                      # 錯誤：缺少 --change
```

**理由：**
- CLI 為純粹且可測試的介面，無隱藏狀態
- 代理根據對話推斷變更，並明確傳入參數
- 不須配置檔追蹤「作用中變更」
- 符合 POC 設計哲學

### 新增 Change 命令結構

建立新的變更採用明確子指令：

```bash
openspec new change add-feature
```

**理由：**
- `openspec new <name>` 含糊不清（new 什麼？）
- `openspec new change <name>` 明確且易擴充
- 未來可增添如 `openspec new spec <name>` 等命令

### 輸出格式

- **預設**：具視覺標示的易讀文字
  - 狀態：`[x]` 完成，`[ ]` 準備中，`[-]` 被阻擋
  - 顏色：綠（完成）、黃（準備中）、紅（阻擋中）
- **JSON** (`--json`)：供腳本及代理機器閱讀的格式

### 錯誤處理

- 未指定 `--change`：錯誤訊息並列出可用變更
- 不存在的變更 ID：錯誤並提供建議
- 不明的 artifact：錯誤並列出有效 artifact 名稱
- 缺少 Schema：錯誤並顯示 schema 解決細節

## 風險 / 權衡

| 風險                       | 緩解措施                       |
|-----------------------------|-------------------------------|
| 頂層命令造成命名空間污染   | 命令明確且隔離，方便移除       |
| `status` 命令與 git 混淆   | 藉由 context (`--change`) 區分 |
| 功能未成功                  | 刪除單一檔案即可輕鬆撤回       |

## 實作備註

- 相關命令集於 `src/commands/artifact-workflow.ts`
- 相關操作皆從 `src/core/artifact-graph/` 引入
- 利用 `item-discovery.ts` 中的 `getActiveChangeIds()` 列出變更
- 遵循既有 CLI 模式（包括 ora 轉圈、commander.js 選項）
- 幫助文字標示此命令為「實驗性」