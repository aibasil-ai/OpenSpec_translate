# 提案：統一變更狀態模型

## 問題說明

兩個 Bug 導致在處理變更時出現不一致行為：

### Bug 1：空變更在檢視中顯示為「完成」

```typescript
// view.ts 第 90 行
if (progress.total === 0 || progress.completed === progress.total) {
  completed.push({ name: entry.name });  // BUG: total === 0 ≠ completed
}
```

結果：`openspec new change foo && openspec view` 顯示 `foo` 為「完成」，但其內容為空。

### Bug 2：工件工作流程命令無法找到腳手架變更

```typescript
// item-discovery.ts - getActiveChangeIds()
const proposalPath = path.join(changesPath, entry.name, 'proposal.md');
await fs.access(proposalPath);  // 只回傳有 proposal.md 的變更
```

結果：`openspec status --change foo` 雖然目錄存在卻報「找不到」。

## 根本原因

系統混淆了兩個不同的概念：

| 概念 | 問題 | 真實來源 |
|---------|----------|-----------------|
| **規劃進度** | 是否已建立所有規格文件？ | 檔案存在性 (ArtifactGraph) |
| **實作進度** | 是否已完成程式碼工作？ | 任務勾選框 (tasks.md) |

## 建議解決方案

### 修正 1：在檢視指令中新增「草稿」狀態

維持 Active/Completed 的既有意義，並修正錯誤：

| 狀態 | 判斷標準 | 意義 |
|-------|----------|---------|
| **草稿 (Draft)** | 無 tasks.md 或 `tasks.total === 0` | 仍在規劃中 |
| **進行中 (Active)** | `tasks.total > 0` 且 `completed < total` | 實作中 |
| **完成 (Completed)** | `tasks.total > 0` 且 `completed === total` | 已完成 |

### 修正 2：工件工作流程檢查目錄存在性

更新 `validateChangeExists()` 改為檢查目錄是否存在，而非 `proposal.md` 是否存在。讓工件工作流程能引導使用者建立首個工件。

### 保留既有發現函式

`getActiveChangeIds()` 保持需 `proposal.md` 的要求，以維持與驗證及其他指令的相容性。

## 變更項目

| 指令 | 之前 | 之後 |
|---------|--------|-------|
| `openspec view` | 空變更視為「完成」 | 空變更歸為「草稿」 |
| `openspec status --change X` | 需 proposal.md | 開放任何目錄皆可 |
| `openspec validate X` | 需 proposal.md | 不變（仍需） |

## 相容性破壞變更

### 最小破壞變更

1. **`openspec view` 輸出**：空變更從「完成」區塊移至新「草稿」區塊

### 非破壞變更

- Active/Completed 意義不變（仍基於任務）
- `getActiveChangeIds()` 不變
- `openspec validate` 不變
- 已封存變更不受影響

## 不在範圍內

- 合併基於任務及工件的進度（兩者目的不同）
- 改變「完成」定義（仍為所有任務完成）
- 在檢視指令中加入工件進度（為獨立提升）
- 工件工作流程指令的 shell 補全（尚未註冊）

## 相關指令分析

| 指令 | 使用 `getActiveChangeIds()` | 應包含腳手架變更？ | 需變更？ |
|---------|-----------------------------|-----------------------------|-----------|
| `openspec view` | 否（直接讀目錄） | 是 → 草稿區段 | **是** |
| `openspec list` | 否（直接讀目錄） | 是（顯示「無任務」） | 否 |
| `openspec status/next/instructions` | 是 | 是 | **是** |
| `openspec validate` | 是 | 否（無法驗證空內容） | 否 |
| `openspec show` | 是 | 否（無內容顯示） | 否 |
| 補全功能 | 是 | 未來升級 | 否 |

## 成功標準

1. `openspec new change foo && openspec view` 會在「草稿」區段顯示 `foo`
2. `openspec new change foo && openspec status --change foo` 可正常執行
3. 所有任務完成的變更仍顯示為「完成」
4. 所有既有測試皆通過