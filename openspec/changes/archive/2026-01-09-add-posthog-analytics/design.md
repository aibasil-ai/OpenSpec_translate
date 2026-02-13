## 背景

OpenSpec 需要使用分析以了解採用情況並指導產品決策。PostHog 提供一個注重隱私的分析平台，適合開源專案使用。

## 目標 / 非目標

**目標：**
- 追蹤每日/每週/每月活躍使用情況
- 了解指令使用模式
- 保持實作最小且尊重隱私
- 提供低摩擦的退出選項

**非目標：**
- 詳細錯誤追蹤或診斷
- 使用者識別或個人化分析
- 複雜事件層級結構
- 提供完整 CLI 指令遙測管理（目前環境變數即可）

## 決策

### 退出模型

**決策：** 預設啟用遙測，透過環境變數退出。

```bash
OPENSPEC_TELEMETRY=0    # 停用遙測
DO_NOT_TRACK=1          # 業界標準，也會尊重
```

偵測到 `CI=true` 時自動停用。

**理由：**
- 主動加入通常只有約 3% 參與度，無法取得有意義資料
- 了解使用趨勢需要統計上的足夠樣本數
- 環境變數退出簡單且立即生效
- 尊重 `DO_NOT_TRACK` 是業界慣例

**考慮替代方案：**
- 僅允許主動加入 - 無法獲得充分資料支持決策
- 配置檔設定 - 較複雜，環境變數對 MVP 足夠
- 完整 `openspec telemetry` 指令 - 未來若有需求可增加

### 事件設計

**決策：** 單一事件類型、屬性最小化。

```typescript
{
  event: 'command_executed',
  properties: {
    command: 'init',      // 僅指令名稱
    version: '1.2.3'      // OpenSpec 版本
  }
}
```

**理由：**
- 回答核心問題：使用量多少、哪些指令較受歡迎
- PostHog 從匿名使用者數在時間維度自動推算 DAU/WAU/MAU
- 不送出參數、路徑或內容，隱私保護良好
- 易於說明於揭露通知中

**不追蹤內容：**
- 指令參數
- 檔案路徑或內容
- 錯誤訊息或堆疊
- 專案名稱或規格內容
- IP 地址（明確設定 `$ip: null`）

### 匿名 ID

**決策：** 使用隨機 UUID，首次遙測發送時懶惰生成，存於全域設定檔。

```typescript
// ~/.config/openspec/config.json
{
  "telemetry": {
    "anonymousId": "f47ac10b-58cc-4372-a567-0e02b2c3d479"
  }
}
```

**理由：**
- 隨機 UUID 與個人無關無法反查
- 設定檔保存確保同一使用者跨會話同一 ID（必要於 DAU/WAU/MAU）
- 懶惰生成避免未使用前就建立 ID
- 使用者可刪除設定檔重置身分

**考慮替代方案：**
- 機器資訊雜湊（主機名、MAC）- 感覺侵入性高、像指紋
- 每次會話 UUID - 破壞使用者計數指標

### SDK 配置

**決策：** 使用 PostHog Node SDK，開啟即時送出並於退出時關閉。

```typescript
const posthog = new PostHog(API_KEY, {
  flushAt: 1,        // 立即送出，不批次
  flushInterval: 0   // 無計時器觸發送出
});

// CLI 退出前
await posthog.shutdown();
```

**理由：**
- CLI 程序生命周期短，批次可能丟事件
- `flushAt: 1` 確保事件立刻送出
- `shutdown()` 保證退出前清空事件
- 增加約 100-300ms，對一般 CLI 邏輯影響可忽略

**錯誤處理：**
- 網路失敗靜默忽略（遙測不得中斷 CLI）
- `shutdown()` 包含 try/catch 保護

### 鉤子位置

**決策：** 使用 Commander.js `preAction` 和 `postAction` 鉤子。

```typescript
program
  .hook('preAction', (thisCommand) => {
    maybeShowTelemetryNotice();
    trackCommand(thisCommand.name(), VERSION);
  })
  .hook('postAction', async () => {
    await shutdown();
  });
```

**理由：**
- 集中管理所有遙測邏輯
- 自動化追蹤，新增指令無需變更追蹤程式
- 指令處理函數與遙測解耦，乾淨

**子指令處理：**
- 追蹤完整指令路徑（如 `change:apply`）

### 首次執行通知

**決策：** 首次執行任一指令時一行提示，並在設定中記錄「已看過」旗標。

```
Note: OpenSpec collects anonymous usage stats. Opt out: OPENSPEC_TELEMETRY=0
```

**理由：**
- 非僅限 `init`，確保總會看到通知
- 非阻斷，無提示選擇，僅資訊性
- 一行字簡明且不擾人
- 在設定檔記錄「已看過」避免重複提示

**首次執行後設定：**
```json
{
  "telemetry": {
    "anonymousId": "...",
    "noticeSeen": true
  }
}
```

## 風險／取捨

| 風險                 | 緩解措施                                        |
|---------------------|----------------------------------------------|
| 用戶偏好主動加入         | 清楚披露、輕鬆退出、透明告知收集內容                        |
| GDPR 顧慮              | 無個人資料、無 IP，可刪除設定檔                             |
| CLI 退出較慢約 200ms     | 對大多工作流影響可忽略，若有需可優化                           |
| PostHog 服務中斷影響 CLI | 發送即忘機制且有限時，失敗不影響用戶體驗                      |

## 未解決問題

無—設計刻意極簡，未來可根據用戶反饋補充專用指令、工作流追蹤等功能。