## 為什麼

Spec 應用目前綁定在 archive 中 — 使用者必須執行 `openspec archive` 才會將 delta 規格套用到主規格。這將兩個不同的關注點（套用規格與進行變更備份）綁在一起，並強迫使用者必須等到「完成」後才能看到主規格更新。使用者希望在持續迭代的過程中，能更早同步規格。

## 變更內容

- 新增 `/opsx:sync` 技能，作為獨立動作同步 delta 規格至主規格
- 此操作具有冪等性 — 可安全多次執行，agent 負責調和主規格以符合 delta
- archive 繼續依現有流程運作（若未調和則先套用規格，之後再進行備份）
- 無需新增狀態追蹤 — agent 每次執行時皆讀取 delta 與主規格並進行調和
- 以 agent 為主導的方法，支援智能合併（部分更新、新增情境）

**工作流程變更為：**
```
/opsx:new → /opsx:continue → /opsx:apply → archive
                                  │
                                  └── /opsx:sync（選用，隨時可用）
```

## 功能

### 新增功能
- `specs-sync-skill`：`/opsx:sync` 指令的技能範本，負責調和主規格與 delta 規格

### 修改功能
- 無（採 agent 驅動，不需新增 CLI 指令）

## 影響範圍

- **技能**：在 `skill-templates.ts` 中新增 `openspec-sync-specs` 技能
- **archive**：無需變更 — 繼續執行調和功能，且流程不變
- **Agent 工作流程**：用戶能在備份前更有彈性地同步規格