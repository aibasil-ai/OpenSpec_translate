## 快速參考 Quick Reference

### 必需檔案結構、範本與格式規範

- **proposal.md 範本（對應工作流程：提出提案）**  
  - 範本標題與章節結構：`## Why`、`## ADDED Requirements`、`#### Scenario:`  
  - 範本提供清晰需求說明與測試場景  
  - 詳細參考：[提出提案指南](#提出提案-workflow-指引)

- **tasks.md 範本（對應工作流程：任務分派與追蹤）**  
  - 含任務列表及負責人、狀態標記  
  - 利用標準 Markdown 標題與子彈點結構  
  - 詳細參考：[任務管理指南](#任務管理-workflow-指引)

- **spec deltas 範本（對應工作流程：規範變更提交）**  
  - 明確記錄變更細節  
  - 採用 `## Delta`、`## ADDED Requirements` 等標準章節  
  - 詳細參考：[規範變更指南](#規範變更-workflow-指引)

- **Scenario 格式要求**  
  - 必須以 `#### Scenario:` 作為小節起始  
  - 使用子彈點清楚描述條件與期望結果  
  - 詳細參考：[場景測試格式指引](#場景測試格式-指引)

---

# openspec/AGENTS.md

---

## 1. 以模板形式提供完整範例及指引

**提出提案 (proposal.md) 範本：**

```markdown
## Why

說明為何需要此變更，背景及目標。

## ADDED Requirements

### Requirement: 範例需求標題

#### Scenario:

- 條件 1 描述
- 預期行為 1 描述

### Requirement: 另一需求標題

#### Scenario:

- 條件 A 描述
- 預期行為 A 描述
```

**範例說明：**

- `## Why` 用來說明變更動機。  
- 每個需求以 `### Requirement:` 標題開頭，且附有至少一個 `#### Scenario:`。  
- `Scenario` 用子彈點詳述測試條件與預期結果。

---

**規範變更 (spec delta) 範本：**

```markdown
## Delta: 新增功能 X

## ADDED Requirements

### Requirement: 功能 X 支援 Y 功能

#### Scenario:

- 假設條件 Y1
- 預期結果 Y1
```

---

## 2. 事前驗證清單（Pre-validation Checklist）

請確認以下事項，避免常見格式錯誤：

- 是否所有「需求」段落標題皆使用 `### Requirement:` 開頭  
- 每個需求是否至少含有一個 `#### Scenario:` 小節  
- Scenario 小節是否使用子彈點完整描述條件與預期行為  
- 變更部分是否有正確的 `## ADDED Requirements` 和 `## Delta:` 標題  
- 是否避免空白標題、格式錯誤或遺漏章節內容  

執行 `openspec validate` 前務必檢查以上項目。

---

## 3. 工作流核心步驟 - 新手導向

- **Scaffold**：建立基本提案架構  
- **Draft**：填寫內容，利用範本保障一致格式  
- **Validate**：執行格式與內容驗證  
- **Request Review**：提交給審查者做進一步檢視  

---

## 4. 進階工作流議題（另設章節）

- 同時多項能力修改流程  
- 歷史檔案封存與轉檔  
- 具體工具及自動化流程細節  

詳細說明見：[進階工作流程詳解](#進階工作流程-詳解)

---


# 提出提案 Workflow 指引

> 【快速來源連結】回快速參考上方 proposal.md 範本 <

- 必須在提案中說明「Why」：提出動機及背景  
- 撰寫「ADDED Requirements」時，建立每項需求與場景  
- 使用清晰且標準的 `#### Scenario:` 小節標題且使用條列明確描述情境  
- 動態提供檔案範本以符合規範移植與復用  

# 任務管理 Workflow 指引

> 【快速來源連結】回快速參考上方 tasks.md 範本 <

- 定義任務並分派責任人  
- 保持任務清單更新  
- 使用 Markdown 格式標明狀態與優先權  

# 規範變更 Workflow 指引

> 【快速來源連結】回快速參考上方 spec delta 範本 <

- 清楚標明變更內容與影響範圍  
- 在變更中使用正式且易懂語言描述需求  
- 明確分離新增需求與修改需求，並保持歷史紀錄完整  

# 場景測試格式 指引

> 【快速來源連結】回快速參考上方 Scenario 格式要求 <

- 所有測試場景以 `#### Scenario:` 開始  
- 場景用多個子彈點分述前提條件與預期結果  
- 避免場景內容過於簡略或缺乏結構  

---

以上為 `openspec/AGENTS.md` 的結構建議與完整模板範例，確保使用者能快速依循，有效完成文檔編寫、變更與驗證。