# specs-sync-skill 規格說明

## 目的
定義 agent 技能，用於將 delta 規格從變更同步到主規格。

## 需求

### 需求：規格同步技能
系統應提供一個 `/opsx:sync` 技能，用於將某次變更的 delta 規格同步到主規格。

#### 情境：同步 delta 規格到主規格
- **當** agent 執行帶變更名稱的 `/opsx:sync`
- **則** agent 從 `openspec/changes/<name>/specs/` 讀取 delta 規格
- **並且** 從 `openspec/specs/` 讀取對應的主規格
- **並且** 調和主規格，使其符合 delta 規格所描述內容

#### 情境：重覆執行行為一致
- **當** agent 對同一變更多次執行 `/opsx:sync`
- **則** 結果與執行一次相同
- **並且** 不會產生重複的需求

#### 情境：變更選擇提示
- **當** agent 執行 `/opsx:sync` 時未指定變更
- **則** agent 提示使用者從可用變更中選擇
- **並且** 僅顯示含有 delta 規格的變更列表

### 需求：Delta 調和邏輯
agent 應使用 delta 操作標題來調和主規格與 delta 規格。

#### 情境：新增需求 (ADDED requirements)
- **當** delta 中包含 `## ADDED Requirements` 和某需求
- **且** 該需求在主規格中不存在
- **則** 將該需求新增至主規格

#### 情境：新增需求已存在
- **當** delta 中包含 `## ADDED Requirements` 和某需求
- **且** 主規格已有同名需求
- **則** 更新主規格中該需求，使其符合 delta 版本

#### 情境：修改需求 (MODIFIED requirements)
- **當** delta 中包含 `## MODIFIED Requirements` 和某需求
- **且** 該需求存在於主規格
- **則** 以 delta 版本取代主規格中的該需求

#### 情境：移除需求 (REMOVED requirements)
- **當** delta 中包含 `## REMOVED Requirements` 和某需求名稱
- **且** 主規格中存在該需求
- **則** 從主規格中移除該需求

#### 情境：重新命名需求 (RENAMED requirements)
- **當** delta 中包含 `## RENAMED Requirements`，並以 FROM:/TO: 格式表示
- **且** 主規格中存在 FROM 所指定需求
- **則** 將該需求重新命名為 TO

#### 情境：新能力規格
- **當** delta 規格包含主規格未有之能力 (capability)
- **則** 在 `openspec/specs/<capability>/spec.md` 建立新的主規格檔案

### 需求：技能輸出
該技能應明確回饋所套用的變更內容。

#### 情境：顯示套用變更摘要
- **當** 調和成功完成
- **則** 顯示各能力的變更摘要：
  - 新增需求數量
  - 修改需求數量
  - 移除需求數量
  - 重新命名需求數量

#### 情境：無需變更
- **當** 主規格已與 delta 規格同步
- **則** 顯示「Specs already in sync - no changes needed」