## 1. 核心實作

- [x] 1.1 建立 `src/core/global-config.ts` 並實作路徑解析
  - 根據 XDG 規範實作 `getGlobalConfigDir()`
  - 支援 `$XDG_CONFIG_HOME` 環境變數覆蓋
  - 平台特定預設路徑（Unix：`~/.config/`，Windows：`%APPDATA%`）
- [x] 1.2 定義 TypeScript 介面描述設定結構
  - `GlobalConfig` 介面，可選欄位
  - 初始簡化：僅包含 `featureFlags?: Record<string, boolean>`
- [x] 1.3 實作設定載入並帶預設值
  - `getGlobalConfig()` - 若有 config.json 就讀取並與預設合併
  - 讀取時不建立目錄或檔案（延遲初始化）
- [x] 1.4 實作設定儲存
  - `saveGlobalConfig(config)` - 寫入 config.json，必要時建立目錄

## 2. 整合

- [x] 2.1 從 `src/core/index.ts` 匯出新模組
- [x] 2.2 新增設定檔名及目錄名稱常數

## 3. 測試

- [x] 3.1 手動測試目前平台的路徑解析
- [x] 3.2 測試有無設定 `$XDG_CONFIG_HOME` 時的行為
- [x] 3.3 測試設定檔不存在時載入（應回傳預設）
- [x] 3.4 在 `test/core/global-config.test.ts` 撰寫單元測試（18 個測試）