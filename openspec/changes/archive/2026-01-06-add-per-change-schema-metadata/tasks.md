## 1. Zod 方案與類型

- [x] 1.1 在 `src/core/artifact-graph/types.ts` 新增 `ChangeMetadataSchema` 的 Zod 方案
- [x] 1.2 匯出由方案推斷出的 `ChangeMetadata` 類型

## 2. 核心元資料功能

- [x] 2.1 建立 `src/utils/change-metadata.ts`，實作 `writeChangeMetadata()` 函式
- [x] 2.2 新增帶有 Zod 驗證的 `readChangeMetadata()` 函式
- [x] 2.3 修改 `createChange()` 以接受可選的 `schema` 參數並寫入元資料

## 3. 指令載入器的自動偵測

- [x] 3.1 修改 `loadChangeContext()` 以從 `.openspec.yaml` 讀取方案名稱
- [x] 3.2 將 `schemaName` 參數設為可選（先使用元資料，再使用預設值）

## 4. CLI 更新

- [x] 4.1 為 `openspec new change` 命令新增 `--schema <name>` 選項
- [x] 4.2 驗證現有命令（`status`、`instructions`）能正常搭配自動偵測工作

## 5. 測試

- [x] 5.1 測試 `ChangeMetadataSchema` 的正確驗證（有效與無效案例）
- [x] 5.2 測試 `writeChangeMetadata()` 能產生有效的 YAML
- [x] 5.3 測試 `readChangeMetadata()` 能解析並驗證方案
- [x] 5.4 測試 `loadChangeContext()` 可自動從元資料偵測方案
- [x] 5.5 測試在無元資料時會使用預設方案
- [x] 5.6 測試 `--schema` 參數會覆蓋元資料方案