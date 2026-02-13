## 為什麼

`generateApplyInstructions` 函式是硬編碼檢查 `spec-driven` 人工產物（`proposal.md`、`specs/`、`design.md`、`tasks.md`）。如果使用者選擇其他 schema 例如 `tdd`，生成的套用指示就毫無意義 — 它會檢查該 schema 中不存在的檔案。

這阻礙了實驗性工作流程正確支援多 schema。

## 變更內容

**範圍：實驗性人工產物工作流程**（`openspec instructions apply`）

**依賴：** `add-per-change-schema-metadata`（用於識別變更使用的 schema）

- 讓 `generateApplyInstructions` 從 schema 中讀取人工產物定義
- 依據 schema 動態判斷存在的人工產物
- 定義變更什麼情況下算「可實作」（見下方設計決策）
- 產生符合 schema 的上下文檔案與指示

## 設計決策：什麼時候變更可實作？

這是關鍵問題。不同的方案：

### 選項 A：在 schema 中明確標記 `apply` 人工產物

新增欄位標示哪個人工產物是「實作門檻」：

```yaml
artifacts:
  - id: tasks
    generates: tasks.md
    apply: true  # ← 此人工產物觸發 apply 模式
```

**優點：** 明確且彈性  
**缺點：** 要維護額外欄位，多個人工產物同時 `apply: true` 情況不明

### 選項 B：葉節點人工產物即為可實作

沒有其他人工產物依賴的人工產物即 apply 目標。

- `spec-driven`：`tasks` 是葉節點 → apply 即執行任務  
- `tdd`：`docs` 是葉節點 → 但對 TDD 並不合理…

**優點：** 無須額外 schema 欄位，直接由圖譜推論  
**缺點：** 不符合 TDD 語意（實作是行為，不是文件）

### 選項 C：在 schema 層級定義 `apply_phase`

在 schema 中新增頂層欄位：

```yaml
name: spec-driven
apply_phase:
  requires: [tasks]  # 必須存在的人工產物
  tracks: tasks.md   # 具有核取方塊追蹤的檔案
  instruction: "完成任務，標記完成狀態"
```

```yaml
name: tdd
apply_phase:
  requires: [tests]  # 實作前必須有測試
  tracks: null       # 無核取方塊追蹤 — 只要測試通過
  instruction: "執行測試，實作直至測試成功，重構"
```

**優點：** 彈性最高，schema 自主管理 apply 行為  
**缺點：** schema 格式更複雜

### 選項 D：約定俗成（以人工產物 ID 匹配）

若人工產物 ID 是 `tasks` 或 `implementation`，即為 apply 目標。

**優點：** 簡單、無需修改 schema  
**缺點：** 太僵硬，不適合自訂 schema

### 選項 E：所有人工產物存在 → 可套用

當所有 schema 定義之人工產物皆存在時，apply 可用。實作由使用者自行決定。

**優點：** 簡單，無 schema 修改  
**缺點：** 不指引不同工作流程的 apply 含義

---

## 決策：於 schema.yaml 新增 `apply` 欄位

於 schema 定義頂層新增 `apply` 欄位：

```yaml
name: spec-driven
version: 1
description: Default OpenSpec workflow

artifacts:
  # ... 現有人工產物 ...

apply:
  requires: [tasks]           # 套用前必須存在的人工產物
  tracks: tasks.md            # 有核取方塊追蹤的檔案（可選）
  instruction: |              # 給 agent 的指導
    閱讀上下文檔案，逐項完成待辦事項並標記完成。
    若遇阻礙或需釐清，請暫停。
```

```yaml
name: tdd
version: 1
description: Test-driven development workflow

artifacts:
  # ... 現有人工產物 ...

apply:
  requires: [tests]           # 實作前必須有測試
  tracks: null                # 無核取方塊追蹤
  instruction: |
    執行測試觀察失敗。實作最小程度讓測試通過。
    測試綠燈時進行重構。
```

**主要屬性：**  
- `requires`：套用前必須存在之人工產物 ID 陣列  
- `tracks`：用來追蹤進度的包含核取方塊檔案路徑（相對於變更目錄）或 `null` 表示無追蹤  
- `instruction`：apply 階段自訂指示說明

**備援行為：** 無 `apply` 欄位的 schema 預設行為為「所有人工產物均須存在」

## 功能

### 修改功能
- `cli-artifact-workflow`：套用指示改為支援 schema 認知

## 影響

- **受影響的程式碼：** `src/commands/artifact-workflow.ts`（`generateApplyInstructions`）  
- **schema 格式：** 可能需新增 `apply` 欄位  
- **現有 schema：** 需於 `spec-driven` 和 `tdd` 新增 `apply` 欄位  
- **向後相容：** 無 `apply` 欄位的 schema 仍可用預設行為