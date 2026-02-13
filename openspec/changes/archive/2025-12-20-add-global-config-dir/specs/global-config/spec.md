## 新增需求

### 需求：全域設定目錄路徑

系統應該依據 XDG 基本目錄規範解析全域設定目錄路徑，並提供平台特定的備援方案。

#### 情境：Unix/macOS 設定了 XDG_CONFIG_HOME
- **當** `$XDG_CONFIG_HOME` 環境變數被設定為 `/custom/config`
- **則** `getGlobalConfigDir()` 回傳 `/custom/config/openspec`

#### 情境：Unix/macOS 未設定 XDG_CONFIG_HOME
- **當** `$XDG_CONFIG_HOME` 環境變數未被設定
- **且** 執行平台為 Unix 或 macOS
- **則** `getGlobalConfigDir()` 回傳 `~/.config/openspec`（展開為絕對路徑）

#### 情境：Windows 平台
- **當** 執行平台為 Windows
- **且** `%APPDATA%` 環境變數被設定為 `C:\Users\User\AppData\Roaming`
- **則** `getGlobalConfigDir()` 回傳 `C:\Users\User\AppData\Roaming\openspec`

### 需求：全域設定載入

系統應自設定目錄載入全域設定，當設定檔案不存在或無法解析時，應載入合理的預設值。

#### 情境：設定檔案存在且有效
- **當** 全域設定目錄中存在 `config.json`
- **且** 該檔案包含符合設定結構的有效 JSON
- **則** `getGlobalConfig()` 回傳解析後的設定

#### 情境：設定檔案不存在
- **當** 全域設定目錄中不存在 `config.json`
- **則** `getGlobalConfig()` 回傳預設設定
- **且** 不會建立任何目錄或檔案

#### 情境：設定檔案為無效 JSON
- **當** 全域設定目錄中存在 `config.json`，但其內容為無效 JSON
- **則** `getGlobalConfig()` 回傳預設設定
- **且** 於標準錯誤輸出警告訊息

### 需求：全域設定儲存

系統應將全域設定存入設定目錄，若目錄不存在則先建立。

#### 情境：將設定儲存至新目錄
- **當** 呼叫 `saveGlobalConfig(config)`
- **且** 全域設定目錄不存在
- **則** 建立該目錄
- **且** 寫入 `config.json`，包含所提供的設定內容

#### 情境：將設定儲存至既有目錄
- **當** 呼叫 `saveGlobalConfig(config)`
- **且** 全域設定目錄已存在
- **則** 寫入（若存在即覆寫）`config.json`

### 需求：預設設定

系統應提供預設設定，當無設定檔存在時使用。

#### 情境：預設設定結構
- **當** 無設定檔存在
- **則** 預設設定包含一個空的 `featureFlags` 物件

### 需求：設定結構演進

系統應將載入的設定與預設值合併，確保即使舊版本設定檔載入，新設定欄位仍可用。

#### 情境：設定檔缺少新欄位
- **當** `config.json` 僅包含 `{ "featureFlags": {} }`
- **且** 目前結構新增欄位 `defaultAiTool`
- **則** `getGlobalConfig()` 回傳 `{ featureFlags: {}, defaultAiTool: <default> }`
- **且** 已載入欄位的值優先使用，預設值僅供缺少欄位填補

#### 情境：設定檔包含額外未知欄位
- **當** `config.json` 含有不在目前結構中的欄位
- **則** 回傳的設定會保留這些未知欄位
- **且** 不會因此產生錯誤或警告