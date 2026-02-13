# 驗證指令

## 新增需求

### 需求：驗證須提供可執行的修復步驟
驗證輸出須包含修復每項錯誤的具體指導，包括預期的結構、範例標題以及建議用來驗證修正的指令。

#### 場景：變更中找不到任何增量(deltas)
- **當**驗證某變更時解析出的增量為零
- **則**顯示錯誤訊息「No deltas found」，並附上指導：
  - 確認 `openspec/changes/{id}/specs/` 中存在 `.md` 檔案
  - 使用增量標頭：`## ADDED Requirements`、`## MODIFIED Requirements`、`## REMOVED Requirements`、`## RENAMED Requirements`
  - 每個需求必須至少包含一個 `#### Scenario:` 區塊
  - 嘗試使用 `openspec change show {id} --json --deltas-only` 查看解析內容

#### 場景：缺少必要章節
- **當**缺少必要章節時
- **則**驗證器須包含預期的標題名稱及最簡骨架：
  - 對於規範(Spec)：`## Purpose`、`## Requirements`
  - 對於變更(Change)：`## Why`、`## What Changes`
  - 顯示缺失章節的範例片段

### 需求：驗證器須偵測疑似格式錯誤的場景，並警告與給出修正方式
驗證器須能辨識在需求底下以項目符號開頭且看似場景的行（例如以 WHEN/THEN/AND 開頭的行），並發出針對性的警告，附上轉換至 `#### Scenario:` 的範例。

#### 場景：需求底下的 WHEN/THEN 項目符號
- **當**在需求中發現以 WHEN/THEN/AND 開頭的項目符號，但沒有任何 `#### Scenario:` 標題
- **則**發出警告：「Scenarios must use '#### Scenario:' headers」，並示範轉換範本：
```
#### Scenario: 簡短名稱
- **WHEN** ...
- **THEN** ...
- **AND** ...
```

### 需求：所有問題訊息須包含檔案路徑與結構化位置
錯誤、警告與資訊訊息須包含：
- 原始檔案路徑（例如 `openspec/changes/{id}/proposal.md`、`.../specs/{cap}/spec.md`）
- 結構化路徑（例如 `deltas[0].requirements[0].scenarios`）

#### 場景：Zod schema 驗證錯誤
- **當** schema 驗證失敗時
- **則**訊息須包含 `file`、`path`，並視情況提供修正提示

### 需求：無效結果須在純文字輸出附上後續步驟
當項目為無效，且非使用 `--json` 模式時，CLI 須在輸出最後附上後續步驟，包括：
- 包含錯誤數量的摘要行
- 針對最頻繁或阻塞型錯誤的前 2-3 條指導建議
- 建議使用者重新以 `--json` 或除錯指令執行

#### 場景：變更無效摘要
- **當**變更驗證失敗時
- **則**列印「Next steps」，包含 2-3 條針對建議，並建議使用 `openspec change show <id> --json --deltas-only` 指令查看細節
