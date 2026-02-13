# 實作任務（階段 2：建立於 add-zod-validation 之上）

## 1. 指令實作
- [x] 1.1 建立 src/commands/change.ts
- [x] 1.2 從 src/core/schemas/change.schema.ts 匯入 ChangeSchema 與 DeltaSchema
- [x] 1.3 從 src/core/parsers/markdown-parser.ts 匯入 markdown 解析器
- [x] 1.4 從 src/core/validation/validator.ts 匯入 ChangeValidator
- [x] 1.5 從 src/core/converters/json-converter.ts 匯入 JSON 轉換器
- [x] 1.6 實作 show 子指令並使用現有轉換器輸出 JSON
- [x] 1.7 實作 list 子指令
- [x] 1.8 實作 validate 子指令並使用現有的 ChangeValidator
- [x] 1.9 加入 --requirements-only 篩選選項
- [x] 1.10 支援 --strict 模式（利用現有驗證基礎建設）
- [x] 1.11 加入驗證報告的 --json 標誌

## 2. 針對 Change 擴充的解析器
- [x] 2.1 建立 src/core/parsers/change-parser.ts（擴充基礎 markdown 解析器）
- [x] 2.2 解析提案結構（Why、What Changes 區段）
- [x] 2.3 擷取 ADDED/MODIFIED/REMOVED/RENAMED 區段
- [x] 2.4 解析各區段內的 delta 操作
- [x] 2.5 為 change 解析器新增測試

## 3. 舊版相容性
- [x] 3.1 更新 src/core/list.ts 新增棄用通知
- [x] 3.2 確保現有 list 指令持續運作
- [x] 3.3 新增棄用指令使用時的終端警告

## 4. 整合
- [x] 4.1 在 src/cli/index.ts 註冊 change 指令
- [ ] 4.2 為所有子指令新增整合測試
- [x] 4.3 測試 changes 的 JSON 輸出
- [x] 4.4 測試舊版相容性
- [x] 4.5 測試嚴格模式下的驗證
- [x] 4.6 更新 CLI 幫助文件（將 'change' 指令加入主幫助，文件說明子指令：show、list、validate）