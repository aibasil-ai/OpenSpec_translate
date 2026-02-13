# 採用基於差異的規格變更

## 為什麼

目前在變更提案中儲存完整的未來狀態，造成了不佳的審查體驗。在 GitHub 上審查變更時，審查者會看到整個規格檔案（通常超過 100 行）以綠色「新增」方式呈現，難以辨別實際變更內容。隨著最近結構化格式的採用，我們現在有明確的段落界線，能實現更好的方式：只儲存新增和修改的部分。

## 變更內容

只存儲實際改變的需求，而非完整未來狀態：

- **新增的需求（ADDED Requirements）**：引入的新功能  
- **修改的需求（MODIFIED Requirements）**：變更的既有需求（必須與目前標題相符）  
- **刪除的需求（REMOVED Requirements）**：已淘汰的功能  
- **更名的需求（RENAMED Requirements）**：明確的標題更動（例如 `FROM: 舊名稱` → `TO: 新名稱`）

archive 指令將利用標題正規化比對（去除前後空白）程式化套用差異，取代手動複製整個檔案。

## 影響範圍

**受影響規格**：openspec-conventions、cli-archive、cli-diff

**好處**：
- GitHub 差異顯示只呈現實際變更（25 行取代 150+ 行）
- 審查者能立即識別新增、修改或刪除項目
- 當兩個變更修改同一需求時衝突更明顯
- archive 指令能以程式化方式套用變更

**格式**：僅允許差異格式 - 所有變更必須使用 ADDED/MODIFIED/REMOVED 區段。

## 範例

不是儲存整個 150 行的未來完整規格，而只存：

```markdown
# User Authentication - Changes

## ADDED Requirements

### Requirement: OAuth Support
Users SHALL authenticate via OAuth providers including Google and GitHub.

#### Scenario: OAuth login flow
- **WHEN** user selects OAuth provider
- **THEN** redirect to provider authorization
- **AND** exchange authorization code for tokens

## MODIFIED Requirements

### Requirement: Session Management
Sessions SHALL expire after 30 minutes of inactivity.

#### Scenario: Inactive session timeout  
- **WHEN** no activity for 30 minutes ← (was 60 minutes)
- **THEN** invalidate session token
- **AND** require re-authentication

## RENAMED Requirements
- FROM: `### Requirement: Basic Authentication`
- TO: `### Requirement: Email Authentication`
```

此方式讓審查聚焦且變更明確。

## 衝突解決

當兩個變更修改同一需求標題時，Git 可自然偵測衝突。此方案比起完整狀態存儲更好，後者有時會讓 Git 無聲合併不相容的變更。

## 決策與產品指引

為讓 archive 流程精簡且可預測，採用以下決策：

- 新規格建立：若目標規格不存在，則自動生成最簡骨架，並只插入 ADDED 需求。骨架格式如下：
  - `# [Spec Name] Specification`
  - `## Purpose` 並加上佔位文字：「TBD — created by archiving change [change-name]. Update Purpose after archive.」
  - `## Requirements`
  - 若對不存在的規格使用 MODIFIED/REMOVED/RENAMED，則中止並指導先以 ADDED-only 建立。

- 需求識別：依 exact header `### Requirement: [Name]`（去除首尾空白後）精確比對，區分大小寫。使用需求區塊擷取器，同時適用於主檔規格與差異檔，保存完整標頭及其內容（包含各場景等）。

- 套用順序及原子性：差異套用順序遵循 RENAMED → REMOVED → MODIFIED → ADDED。先全部驗證成功，再於記憶體套用，最後寫一次檔案。任何驗證失敗皆中止且不寫入部分結果。跨所有規格顯示合計摘要行：`Totals: + A, ~ M, - R, → N`。

- 驗證矩陣：
  - MODIFIED/REMOVED 須存在於檔案中
  - ADDED 須不存在
  - RENAMED_FROM 必須存在，RENAMED_TO 不存在
  - 所有操作完成後不得有重複
  - 不可跨區段衝突（例如同時於 MODIFIED 與 REMOVED 出現相同項目）
  - 針對同項同時執行更名與修改，MODIFIED 必須參考「新標頭」

- 冪等性：v1 保持簡單。當前置條件失敗（如 ADDED 已存在）即中止並輸出清楚錯誤。不實作無操作檢測。

- 輸出與使用者體驗：每份規格釋出操作計數，使用標準符號 `+ ~ - →`。選擇性於最後輸出簡短合計行。訊息保持精簡且可操作。

- 錯誤訊息標準化：格式為 `[spec] [operation] failed for header "### Requirement: X" — reason`。中止時明確列出：`Aborted. No files were changed.`

- 子段落保留：任何需求底下的子段落（如 `#### Scenario: ...`）在解析與套用時保持原樣。

- 向後相容性：拒絕已存在規格用完整未來狀態複製，並指導以差異方式轉換。允許用 ADDED-only 差異以骨架格式建立全新規格。

- 模擬執行（Dry-run）：此功能延期至 v1 之後開發，以保持範圍精簡。