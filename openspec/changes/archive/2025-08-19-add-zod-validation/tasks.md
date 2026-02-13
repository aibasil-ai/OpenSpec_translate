# 實作任務（基礎階段）

## 1. 核心 Schema
- [x] 1.1 在 package.json 添加 zod 依賴
- [x] 1.2 建立 src/core/schemas/base.schema.ts，包含 ScenarioSchema 與 RequirementSchema
- [x] 1.3 建立 src/core/schemas/spec.schema.ts，包含 SpecSchema
- [x] 1.4 建立 src/core/schemas/change.schema.ts，包含 DeltaSchema 與 ChangeSchema
- [x] 1.5 建立 src/core/schemas/index.ts，匯出所有 schemas

## 2. 解析器實作
- [x] 2.1 建立 src/core/parsers/markdown-parser.ts
- [x] 2.2 實作標題擷取（##、###、####）
- [x] 2.3 實作標題間內容擷取
- [x] 2.4 為解析器邊界案例新增測試

## 3. 驗證基礎架構
- [x] 3.1 建立 src/core/validation/types.ts，包含 ValidationLevel、ValidationIssue、ValidationReport 型別
- [x] 3.2 建立 src/core/validation/constants.ts，定義驗證規則與門檻
- [x] 3.3 建立 src/core/validation/validator.ts，包含 SpecValidator 與 ChangeValidator 類別

## 4. 強化驗證規則
- [x] 4.1 加入 RequirementValidation 精煉規則（必須有場景、必須包含 SHALL）
- [x] 4.2 加入 SpecValidation 精煉規則（必須有需求）
- [x] 4.3 加入 ChangeValidation 精煉規則（必須有變更量、why 區段長度）
- [x] 4.4 各規則實作自訂錯誤訊息

## 5. JSON 轉換器
- [x] 5.1 建立 src/core/converters/json-converter.ts
- [x] 5.2 實作 Spec 轉 JSON
- [x] 5.3 實作 Change 轉 JSON
- [x] 5.4 新增 metadata 欄位（version、format、sourcePath）

## 6. Archive 指令強化
- [x] 6.1 新增預先 archive 驗證檢查，使用新驗證器
- [x] 6.2 加入 --no-validate 旗標，並搭配必要的確認提示與警告訊息："⚠️  WARNING: Skipping validation may archive invalid specs. Continue? (y/N)"
- [x] 6.3 顯示驗證錯誤資訊後中止
- [x] 6.4 對所有使用 --no-validate 的情況，於主控台紀錄使用時間與影響檔案
- [x] 6.5 新增針對驗證場景及 --no-validate 確認流程的測試案例

## 7. Diff 指令強化
- [x] 7.1 新增 diff 前的驗證檢查，使用新驗證器
- [x] 7.2 顯示驗證警告（非阻斷行為）
- [x] 7.3 即使有警告也繼續執行 diff

## 8. 測試
- [x] 8.1 所有 schema 的單元測試
- [x] 8.2 解析器的單元測試
- [x] 8.3 驗證規則的單元測試
- [x] 8.4 驗證報告的整合測試
- [x] 8.5 測試各種不合法的 spec/change 格式
- [x] 8.6 測試嚴格模式行為
- [x] 8.7 測試預先 archive 驗證流程
- [x] 8.8 測試驗證報告的 JSON 輸出

## 9. 文件
- [x] 9.1 撰寫 schema 結構與驗證規則說明（openspec/VALIDATION.md）
- [x] 9.2 更新 CLI archive 指令說明（記錄 --no-validate 旗標及其警告）
- [x] 9.3 更新 CLI diff 指令說明（記錄驗證警告行為）
- [x] 9.4 建立未來指令整合的遷移指南（openspec/MIGRATION.md）