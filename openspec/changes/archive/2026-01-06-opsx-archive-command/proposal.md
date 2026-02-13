## 為什麼

實驗性工作流程（OPSX）提供以 schema 為主導、以工件為單位的方法，透過 `/opsx:new`、`/opsx:continue`、`/opsx:ff`、`/opsx:apply` 與 `/opsx:sync` 等指令來建立變更。但目前尚無對應的 archive 指令來完成並封存已完成的變更。使用者目前必須回歸使用常規的 `openspec archive` 指令，此指令未能整合 OPSX 的代理人驅動規範同步與 schema 感知的工件追蹤理念。

## 有什麼變更

- 新增 `/opsx:archive` 斜線命令，用以封存實驗性工作流程中的變更
- 使用工件關聯圖檢查完成狀況（具 schema 感知），取代僅驗證提案與規範
- 封存前提示執行 `/opsx:sync`，取代程式化自動套用規範
- 移動到 archive 時保留 `.openspec.yaml` schema 元資料
- 與現有 OPSX 指令整合，提供一致的工作流程

## 功能

### 新功能

- `opsx-archive-skill`：封存實驗性工作流程中已完成變更的斜線命令與技能。透過工件關聯圖檢查工件完成度，驗證任務完成狀態，並可選擇透過 `/opsx:sync` 同步規範，最後將變更移動至 `archive/YYYY-MM-DD-<名稱>/`。

### 修改功能

（無 - 這是新增技能，並未修改現有規範）

## 影響

- 新增檔案：`.claude/commands/opsx/archive.md`
- 新增技能定義（透過 `openspec artifact-experimental-setup` 產生）
- 不影響現有 archive 指令或其他 OPSX 指令
- 完成 OPSX 指令組合，實現完整生命週期管理