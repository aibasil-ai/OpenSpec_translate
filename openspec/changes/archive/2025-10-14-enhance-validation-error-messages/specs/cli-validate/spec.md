## 修改後的需求  
### 需求：驗證須提供具體可行的修正步驟  
驗證的輸出結果須包含修正每個錯誤的具體指導，包括預期結構、範例標頭以及建議使用的指令來驗證修正。

#### 情境：變更中未找到任何 delta  
- **當**驗證的變更中沒有解析出任何 delta  
- **則**顯示錯誤「No deltas found」並提供指導：  
  - 說明變更規範必須包含 `## ADDED Requirements`、`## MODIFIED Requirements`、`## REMOVED Requirements` 或 `## RENAMED Requirements`  
  - 提醒作者檔案必須放置於 `openspec/changes/{id}/specs/<capability>/spec.md` 路徑下  
  - 明確註記：「Spec delta 檔案不得在操作標題前使用標題」  
  - 建議使用 `openspec change show {id} --json --deltas-only` 來排錯

#### 情境：缺少必備章節  
- **當**缺少必備章節的時候  
- **則**須包含預期的標頭名稱與最小範本：  
  - 對規範（Spec）而言：`## Purpose`、`## Requirements`  
  - 對變更（Change）而言：`## Why`、`## What Changes`  
  - 提供缺少章節範例片段，內含佔位文字，方便複製使用  
  - 提及 `openspec/AGENTS.md` 中的快速參考章節作為權威模板

#### 情境：缺少需求說明文字  
- **當**需求標題下沒有在場景前添加描述文字  
- **則**發出錯誤，說明 `### Requirement:` 行後必須接續敘述文字，且要在任何 `#### Scenario:` 標頭之前  
  - 顯示合規範例：「### Requirement: Foo」下一行是「The system SHALL ...」  
  - 建議新增 1～2 句描述規範行為的文本，置於場景之前  
  - 參考 `openspec/AGENTS.md` 中的前置驗證清單

### 需求：驗證工具須能偵測可能格式錯誤的場景並警告修正方式  
驗證器須辨識疑似場景的項目符號行（例如以 WHEN/THEN/AND 起頭的行），並發出針對性的警告與轉換為 `#### Scenario:` 格式的範例。

#### 情境：需求下使用項目符號表列 WHEN/THEN  
- **當**在需求內找到以 WHEN/THEN/AND 起頭的子彈行，但沒有任何 `#### Scenario:` 標題  
- **則**發出警告：「場景須使用『#### Scenario:』標頭」，並顯示轉換範本如下：  
```
#### Scenario: 簡短名稱
- **WHEN** ...
- **THEN** ...
- **AND** ...
```