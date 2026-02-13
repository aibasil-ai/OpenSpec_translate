# Changesets

此目錄由 [Changesets](https://github.com/changesets/changesets) 管理。

## 快速開始

```bash
pnpm changeset
```

依照提示選擇版本升級類型並描述您的變更內容。

## 工作流程

1. **新增 changeset** — 在 PR 前後於本機執行 `pnpm changeset`
2. **版本 PR** — 當 changesets 合併到 main，CI 會開啟/更新「版本套件」PR
3. **發佈** — 合併版本 PR 會觸發 npm 發佈與 GitHub 發佈

> **注意：** 貢獻者只需執行 `pnpm changeset`，版本管理（`changeset version`）和發佈會由 CI 自動完成。

## 範本

請以此結構撰寫 changeset 內容：

```markdown
---
"@fission-ai/openspec": patch
---

### 新功能

- **功能名稱** — 使用者現在可用此功能

### 錯誤修正

- 修正了 Y 發生時導致 X 問題

### 不相容變更

- 已移除 `oldMethod()`，請改用 `newMethod()`

### 棄用項目

- `legacyOption` 已棄用，將於 v2.0 移除

### 其他

- 對 X 進行內部重構以提升效能
```

只需包含與您變更相關的章節。

## 版本升級指南

| 類型     | 何時使用                 | 範例                              |
|----------|--------------------------|----------------------------------|
| `patch`  | 錯誤修正、小幅改進       | 修正設定缺失時造成崩潰            |
| `minor`  | 新增功能、非破壞性新增   | 新增 `--verbose` 參數            |
| `major`  | 不相容變更、移除功能     | 將 `init` 改名為 `setup`         |

## 何時建立 Changeset

**應建立：**
- 新功能或指令
- 會影響使用者的錯誤修正
- 不相容變更或棄用項目
- 使用者可感受的效能提升

**可跳過：**
- 只有文件變更
- 新增/修正測試
- 無使用者影響的內部重構
- CI/工具變更

## 撰寫良好描述

**要做：** 以使用者角度撰寫，不是開發者
```markdown
- **Shell 補全** — 現支援 Bash、Fish 和 PowerShell 的 Tab 補全
```

**不要：** 撰寫實作細節
```markdown
- 新增 ShellCompletionGenerator 類別，包含 Bash/Fish/PowerShell 子類
```

**要做：** 解釋影響
```markdown
- 修正 Linux 平台下設定載入，遵循 `XDG_CONFIG_HOME`
```

**不要：** 只註明修正的問題號碼
```markdown
- 修正 #123
```
