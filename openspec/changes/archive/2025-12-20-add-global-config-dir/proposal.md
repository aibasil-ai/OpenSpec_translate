## 為什麼

OpenSpec 目前沒有用戶層級的全域設定或功能旗標機制。隨著 CLI 的成長，我們需要一個標準位置來存放用戶偏好、實驗性功能以及其他可以跨專案持續存在的設定。遵循 XDG 基本目錄規範提供了一種公認且跨平台的方法。

## 變更內容

- 新增 `src/core/global-config.ts` 模組，內容包含：
  - 路徑解析遵循 XDG 基本目錄規範（`$XDG_CONFIG_HOME/openspec/` 或備用路徑）
  - 跨平台支援（Unix、macOS、Windows）
  - 延遲載入設定並提供合理的預設值
  - Config 結構的 TypeScript 型別定義
- 匯出全域設定目錄路徑取得器，供未來使用（工作流程、範本、快取）
- 初始設定結構僅支援 1-2 項設定/功能旗標

## 影響範圍

- 影響規格：新增 `global-config` 功能（未修改既有規格）
- 影響程式碼：
  - 新增 `src/core/global-config.ts`
  - 更新 `src/core/index.ts` 以匯出新模組