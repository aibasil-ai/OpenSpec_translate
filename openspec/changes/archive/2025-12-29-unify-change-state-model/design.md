# 設計：統一變更狀態模型

## 概述

此變更修正了兩個錯誤，並對現有系統產生最小影響：

1. **檢視錯誤**：空的變更卻錯誤顯示為「已完成」
2. **Artifact 工作流程錯誤**：指令在 scaffolded 變更上失敗

## 主要設計決策：兩套系統、兩種用途

任務導向系統與 artifact 導向系統服務於**不同目的**，應共存：

| 系統 | 目的 | 使用者 |
|--------|---------|---------|
| **任務進度（Task Progress）** | 追蹤實作工作 | `openspec view`、`openspec list` |
| **Artifact 進度（Artifact Progress）** | 追蹤規劃/規格工作 | `openspec status`、`openspec next` |

我們不合併這兩套系統，而是各自修正以正確運作。

## 變更一：修正 View 指令

### 現行邏輯（有錯誤）

```typescript
// view.ts line 90
if (progress.total === 0 || progress.completed === progress.total) {
  completed.push({ name: entry.name });
}
```

問題：`total === 0` 表示「尚未定義任務」，而非「所有任務完成」。

### 新邏輯

```typescript
if (progress.total === 0) {
  draft.push({ name: entry.name });
} else if (progress.completed === progress.total) {
  completed.push({ name: entry.name });
} else {
  active.push({ name: entry.name, progress });
}
```

### 檢視輸出變更

**之前：**
```
Completed Changes
─────────────────
  ✓ add-feature        (all tasks done - correct)
  ✓ test-workflow      (no tasks - WRONG)
```

**之後：**
```
Draft Changes
─────────────────
  ○ test-workflow      (no tasks yet)

Active Changes
─────────────────
  ◉ add-scaffold       [████░░░░] 3/7 tasks

Completed Changes
─────────────────
  ✓ add-feature        (all tasks done)
```

## 變更二：修正 Artifact 工作流程的變更辨識

### 現行邏輯（有錯誤）

```typescript
// artifact-workflow.ts - validateChangeExists()
const activeChanges = await getActiveChangeIds(projectRoot);
if (!activeChanges.includes(changeName)) {
  throw new Error(`Change '${changeName}' not found...`);
}
```

問題：`getActiveChangeIds()` 需有 `proposal.md`，但 artifact 工作流程應能支持空資料夾，協助建立第一個 artifact。

### 新邏輯

```typescript
async function validateChangeExists(changeName: string, projectRoot: string): Promise<string> {
  const changePath = path.join(projectRoot, 'openspec', 'changes', changeName);

  // 直接檢查目錄存在性，不檢查 proposal.md
  if (!fs.existsSync(changePath) || !fs.statSync(changePath).isDirectory()) {
    // 列出可用變更，提供有用錯誤訊息
    const entries = await fs.promises.readdir(
      path.join(projectRoot, 'openspec', 'changes'),
      { withFileTypes: true }
    );
    const available = entries
      .filter(e => e.isDirectory() && e.name !== 'archive' && !e.name.startsWith('.'))
      .map(e => e.name);

    if (available.length === 0) {
      throw new Error('No changes found. Create one with: openspec new change <name>');
    }
    throw new Error(`Change '${changeName}' not found. Available:\n  ${available.join('\n  ')}`);
  }

  return changeName;
}
```

### 行為變更

```bash
# 之前
$ openspec new change foo
$ openspec status --change foo
Error: Change 'foo' not found.

# 之後
$ openspec new change foo
$ openspec status --change foo
Change: foo
Progress: 0/4 artifacts complete

[ ] proposal
[-] specs (blocked by: proposal)
[-] design (blocked by: proposal)
[-] tasks (blocked by: specs, design)
```

## 保持不變的部分

1. **`getActiveChangeIds()`** - 仍需 `proposal.md`（用於驗證、展示）
2. **`getArchivedChangeIds()`** - 不變
3. **Active/Completed 定義** - 仍基於任務核取方塊
4. **驗證** - 仍需 `proposal.md` 作為驗證內容

## 檔案異動

| 檔案 | 變更內容 |
|------|--------|
| `src/core/view.ts` | 加入草稿分類，修正完成判斷邏輯 |
| `src/commands/artifact-workflow.ts` | 更新 `validateChangeExists()` 改用目錄存在性判斷 |
| `test/commands/artifact-workflow.test.ts` | 新增 scaffolded 變更的測試 |

## 測試策略

1. **單元測試**：針對 scaffolded 變更測試 `validateChangeExists()`
2. **View 測試**：確保三種分類皆正確呈現
3. **手動測試**：完整流程，從 `new change` → `status` → `view`