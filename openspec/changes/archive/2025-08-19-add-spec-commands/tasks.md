# 實作任務（階段 3：建立於 add-zod-validation 和 add-change-commands 之上）

## 1. 指令實作
- [x] 1.1 建立 src/commands/spec.ts
- [x] 1.2 從 src/core/schemas/ 匯入 RequirementSchema、ScenarioSchema、SpecSchema
- [x] 1.3 從 src/core/parsers/markdown-parser.ts 匯入 markdown 解析器
- [x] 1.4 從 src/core/validation/validator.ts 匯入 SpecValidator
- [x] 1.5 從 src/core/converters/json-converter.ts 匯入 JSON 轉換器
- [x] 1.6 使用現有轉換器實作帶有 JSON 輸出的 show 子指令
- [x] 1.7 實作 list 子指令
- [x] 1.8 使用現有 SpecValidator 實作 validate 子指令
- [x] 1.9 新增過濾選項（--requirements、--no-scenarios、-r）
- [x] 1.10 新增 --strict 模式支援（利用現有驗證架構）
- [x] 1.11 新增驗證報告 --json 標記

## 2. 整合
- [x] 2.1 在 src/cli/index.ts 註冊 spec 指令
- [x] 2.2 為所有子指令新增整合測試
- [x] 2.3 測試 JSON 輸出驗證
- [x] 2.4 測試過濾選項
- [x] 2.5 測試嚴格模式下的驗證
- [x] 2.6 更新 CLI 幫助文件（於主幫助中加入 'spec' 指令，並記載子指令：show、list、validate）