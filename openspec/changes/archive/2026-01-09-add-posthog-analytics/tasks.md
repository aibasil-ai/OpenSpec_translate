## 1. 設定

- [x] 1.1 新增 `posthog-node` 套件作為依賴
- [x] 1.2 建立 `src/telemetry/` 模組目錄
- [x] 1.3 新增 PostHog API 金鑰設定（環境變數或內嵌）

## 2. 全域設定

- [x] 2.1 建立或擴充全域設定模組，使用路徑為 `~/.config/openspec/config.json`
- [x] 2.2 實作讀取/寫入函式，並保留既有設定欄位
- [x] 2.3 定義遙測設定結構（`anonymousId`、`noticeSeen`）

## 3. 核心遙測模組

- [x] 3.1 實作 `isTelemetryEnabled()`，檢查環境變數 `OPENSPEC_TELEMETRY`、`DO_NOT_TRACK` 和 `CI`
- [x] 3.2 實作 `getOrCreateAnonymousId()`，延遲產生 UUID
- [x] 3.3 以 `flushAt: 1` 和 `flushInterval: 0` 初始化 PostHog 用戶端
- [x] 3.4 實作 `trackCommand(commandName, version)`，附帶 `$ip: null`
- [x] 3.5 實作 `shutdown()` 並使用 try/catch 保持靜默錯誤處理

## 4. 首次執行通知

- [x] 4.1 實作 `maybeShowTelemetryNotice()` 函式
- [x] 4.2 顯示通知前檢查 `noticeSeen` 標記
- [x] 4.3 顯示通知文字：「注意：OpenSpec 會蒐集匿名使用統計資料。若不願參與，可設定：OPENSPEC_TELEMETRY=0」
- [x] 4.4 首次顯示後更新設定檔中的 `noticeSeen`

## 5. CLI 整合

- [x] 5.1 新增 Commander.js 的 `preAction` 鉤子，顯示通知並追蹤指令
- [x] 5.2 新增 Commander.js 的 `postAction` 鉤子，呼叫 shutdown
- [x] 5.3 處理子指令路徑擷取（例如：`change:apply`）

## 6. 測試

- [x] 6.1 測試透過 `OPENSPEC_TELEMETRY=0` 退出追蹤
- [x] 6.2 測試透過 `DO_NOT_TRACK=1` 退出追蹤
- [x] 6.3 測試 CI 環境自動停用
- [x] 6.4 測試首次執行通知的顯示與 `noticeSeen` 持久化
- [x] 6.5 測試匿名 ID 的產生與持久化
- [x] 6.6 測試網路錯誤時靜默失敗行為（模擬 PostHog）

## 7. 文件

- [x] 7.1 在 README 添加遙測披露說明章節
- [x] 7.2 文件化退出方法（`OPENSPEC_TELEMETRY=0`、`DO_NOT_TRACK=1`）
- [x] 7.3 文件化所收集與未收集的資料內容