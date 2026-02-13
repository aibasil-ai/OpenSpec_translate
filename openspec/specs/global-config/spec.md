# global-config 規範

## 目的

本規範定義了 OpenSpec 如何解析、讀取以及寫入用戶層級的全域設定。此規範管理 `src/core/global-config.ts` 模組，該模組為儲存用戶偏好、功能旗標及跨專案持久設定提供基礎。規範藉由遵循 XDG Base Directory Specification 並搭配平台特定的備援路徑，確保跨平台相容性，並透過架構演進規則保證向前與向後相容性。

## 需求

### 需求：全域設定儲存

系統必須將全域設定儲存在 `~/.config/openspec/config.json`，其中包含帶有 `anonymousId` 與 `noticeSeen` 欄位的電信狀態。

#### 情境：初始設定建立
- **當** 全域設定檔不存在時
- **且** 即將傳送第一個電信事件時
- **則** 系統會建立 `~/.config/openspec/config.json` 並包含電信設定

#### 情境：電信設定結構
- **當** 讀取或寫入電信設定時
- **則** 設定物件中包含 `telemetry` 物件，其內有 `anonymousId`（字串 UUID）及 `noticeSeen`（布林值）欄位

#### 情境：設定檔格式
- **當** 儲存設定時
- **則** 系統會寫入有效 JSON，且用戶可讀取及修改該檔案

#### 情境：保留既有設定
- **當** 向現有設定檔新增電信欄位時
- **則** 系統會保留所有既有的設定欄位

### 需求：全域設定資料夾路徑

系統必須根據 XDG Base Directory Specification 並搭配平台特定的備援機制解析全域設定資料夾路徑。

#### 情境：Unix/macOS 且設定 `$XDG_CONFIG_HOME` 為自訂路徑
- **當** `$XDG_CONFIG_HOME` 環境變數設為 `/custom/config`
- **則** `getGlobalConfigDir()` 回傳 `/custom/config/openspec`

#### 情境：Unix/macOS 未設定 `$XDG_CONFIG_HOME`
- **當** `$XDG_CONFIG_HOME` 未設定
- **且** 平台為 Unix 或 macOS 時
- **則** `getGlobalConfigDir()` 回傳展開為絕對路徑的 `~/.config/openspec`

#### 情境：Windows 平台
- **當** 平台為 Windows
- **且** `%APPDATA%` 環境變數設定為 `C:\Users\User\AppData\Roaming`
- **則** `getGlobalConfigDir()` 回傳 `C:\Users\User\AppData\Roaming\openspec`

### 需求：全域設定讀取

系統必須從設定資料夾載入全域設定，當設定檔不存在或無法解析時，則使用合理的預設值。

#### 情境：設定檔存在且有效
- **當** 全域設定資料夾中存在 `config.json`
- **且** 檔案包含符合設定架構的有效 JSON
- **則** `getGlobalConfig()` 回傳解析後的設定內容

#### 情境：設定檔不存在
- **當** 全域設定資料夾中不存在 `config.json`
- **則** `getGlobalConfig()` 回傳預設設定
- **且** 不會建立資料夾或檔案

#### 情境：設定檔為無效 JSON
- **當** `config.json` 存在但內容為無效 JSON
- **則** `getGlobalConfig()` 回傳預設設定
- **且** 向標準錯誤輸出發出警告

### 需求：全域設定儲存

系統必須將全域設定儲存至設定資料夾，且當資料夾不存在時會先建立該資料夾。

#### 情境：儲存設定至新資料夾
- **當** 呼叫 `saveGlobalConfig(config)`
- **且** 尚未存在全域設定資料夾
- **則** 先建立該資料夾
- **且** 將提供的設定寫入 `config.json`

#### 情境：儲存設定至已存在資料夾
- **當** 呼叫 `saveGlobalConfig(config)`
- **且** 全域設定資料夾已存在
- **則** 將設定寫入（若 `config.json` 存在則覆蓋）

### 需求：預設設定

系統必須提供當設定檔不存在時使用的預設設定。

#### 情境：預設設定架構
- **當** 不存在設定檔時
- **則** 預設設定包含空的 `featureFlags` 物件

### 需求：設定架構演進

系統必須在讀取設定時將其與預設設定合併，確保即便載入較舊版本設定檔時也能取得新欄位。

#### 情境：設定檔缺少新欄位
- **當** `config.json` 僅包含 `{ "featureFlags": {} }`
- **且** 現行架構中加入了新欄位 `defaultAiTool`
- **則** `getGlobalConfig()` 回傳 `{ featureFlags: {}, defaultAiTool: <default> }`
- **且** 載入的欄位在同時存在欄位時優先於預設值

#### 情境：設定檔含有未知額外欄位
- **當** `config.json` 包含現行架構之外的欄位
- **則** 回傳的設定會保留這些未知欄位
- **且** 不會產生錯誤或警告