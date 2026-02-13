# 新增工件重生成功能

## 問題

目前 OPSX 工作流程中 **無法重生（regenerate）工件**：

- `/opsx:apply` 僅讀取磁碟上的現有檔案
- `/opsx:continue` 只會產生下一個工件，不會碰現有的工件

如果你在 `tasks.md` 已存在的情況下編輯了 `design.md`，唯一的選項是：
1. 手動刪除 `tasks.md`，然後執行 `/opsx:continue`
2. 手動編輯 `tasks.md`

文件聲稱你可以「在中途更新工件並繼續」，但實際上並沒有機制支持這點。

## 建議解法

分兩部分：

### 第一部分：陳舊偵測
為 `/opsx:apply` 新增工件陳舊偵測：

1. **追蹤修改時間**：產生工件時，記錄其依賴檔案的最後修改時間（mtime）
2. **偵測陳舊**：執行 `/opsx:apply` 時，檢查上游工件（design.md、specs）自 `tasks.md` 產生後是否有被修改
3. **提醒使用者**：若陳舊，詢問：「Design 在 tasks 產生後已修改。是否使用 `/opsx:continue` 重生 tasks？」

## 使用者體驗

### 願景：中途無縫改正

這是我們想支援的流程（目前文件已記載但沒支援）：

```
你：/opsx:apply

AI：  處理任務中...
     ✓ 任務 1.1：建立快取層
     ✓ 任務 1.2：加入快取失效策略

     處理 1.3：實作 TTL...
     我發現設計假設 Redis，但你的專案使用的是
     記憶體快取。要我更新設計嗎？

你：是，更新為使用現有的快取模組。

AI：  更新 design.md，改為使用 src/cache/ 的 CacheManager
     更新 tasks.md，任務實作步驟修正完畢
     繼續實作中...
     ✓ 任務 1.3：使用 CacheManager 實作 TTL
     ...
```

**無須重啟。** 只要更新工件並繼續即可。

### 陳舊提醒的操作介面

當使用者手動編輯了上游工件時：

```
$ /opsx:apply

⚠️  偵測到上游工件變更：
    - design.md 於 5 分鐘前被修改（晚於 tasks.md 產生時間）

選項：
1. 重生 tasks（推薦）
2. 繼續使用現有 tasks
3. 取消

>
```

### 第二部分：重生能力

新增重生特定工件的指令：

```bash
# 選項 A：在 continue 加參數
/opsx:continue --regenerate tasks

# 選項 B：獨立指令
/opsx:regenerate tasks

# 選項 C：偵測陳舊時互動提示
/opsx:apply
# 「Design 已變更，要重生 tasks 嗎？ [y/N]」
```

## 技術方案

### 選項 A：Metadata 檔案
在變更目錄存放 `.openspec-meta.json`：

```json
{
  "tasks.md": {
    "generated_at": "2025-01-24T10:00:00Z",
    "dependencies": {
      "design.md": "2025-01-24T09:55:00Z",
      "specs/feature/spec.md": "2025-01-24T09:50:00Z"
    }
  }
}
```

### 選項 B：Frontmatter
在產生的工件加入 YAML 頭資訊：

```markdown
---
generated_at: 2025-01-24T10:00:00Z
depends_on:
  - design.md@2025-01-24T09:55:00Z
---
# Tasks
...
```

### 選項 C：Git-based
利用 Git 判斷上游檔案自下游最後修改後是否有更動。不需額外 metadata，但須具備 Git。

## 非目標

- 自動重生（重生應由使用者主動決定）
- 完全阻擋 apply（只做提醒）
- 追蹤程式碼檔案變化（只追蹤工件依賴）

## 相依性

- 應等待 `fix-midflight-update-docs` 完成，確保文件準確
- 如欲可與上述改動合併實作

## 成功標準

- 使用者於執行時若工件陳舊即獲提醒
- 明確操作路徑以便重生工件
- 無誤報（僅在確實陳舊時提醒）
- 文件宣稱功能由虛變實