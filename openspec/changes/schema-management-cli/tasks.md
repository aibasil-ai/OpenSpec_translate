## 1. 設定與指令結構

- [x] 1.1 建立 `src/commands/schema.ts`，並實作 `registerSchemaCommand(program: Command)` 函式
- [x] 1.2 在 `src/cli/index.ts` 註冊 schema 指令（匯入並呼叫 `registerSchemaCommand`）
- [x] 1.3 新增 schema 指令群組，說明： "管理工作流程 schemas"

## 2. Schema Which 指令

- [x] 2.1 新增 `schema which <name>` 子指令，提供 `--json` 與 `--all` 選項
- [x] 2.2 使用專案根目錄透過 `getSchemaDir()` 實作解析路徑查找
- [x] 2.3 透過檢查三個位置（專案、使用者、套件）實作 shadow 偵測
- [x] 2.4 新增文字輸出：顯示來源、路徑與覆蓋資訊
- [x] 2.5 新增 JSON 輸出：`{ name, source, path, shadows: [] }`
- [x] 2.6 新增 `--all` 模式，列出所有 schemas 及其解析來源

## 3. Schema Validate 指令

- [x] 3.1 新增 `schema validate [name]` 子指令，提供 `--json` 與 `--verbose` 選項
- [x] 3.2 使用既有 `schema.ts` 中的 `parseSchema()` 實作單一 schema 驗證
- [x] 3.3 為每個 artifact 的模板檔案新增存在性檢查
- [x] 3.4 加入依賴圖循環偵測（重用拓撲排序邏輯）
- [x] 3.5 無指定名稱時啟動全驗證模式（掃描 `openspec/schemas/`）
- [x] 3.6 新增文字輸出，顯示通過/失敗標記及錯誤訊息
- [x] 3.7 新增與現有 `openspec validate` 格式相符的 JSON 輸出：`{ valid, issues: [] }`
- [x] 3.8 新增詳細模式，顯示每個驗證步驟

## 4. Schema Fork 指令

- [x] 4.1 新增 `schema fork <source> [name]` 子指令，提供 `--json` 與 `--force` 選項
- [x] 4.2 使用專案根目錄透過 `getSchemaDir()` 實作來源解析
- [x] 4.3 預設目標命名為 `<source>-custom`
- [x] 4.4 實作目錄與檔案遞迴複製
- [x] 4.5 更新複製後 `schema.yaml` 中的 `name` 欄位
- [x] 4.6 加入覆寫保護：檢查目標是否存在，需 `--force` 或使用者確認
- [x] 4.7 新增文字輸出，顯示來源與目標路徑
- [x] 4.8 新增 JSON 輸出：`{ forked, source, destination, sourceLocation }`

## 5. Schema Init 指令

- [x] 5.1 新增 `schema init <name>` 子指令，提供 `--json`、`--description`、`--artifacts`、`--default`、`--no-default`、`--force` 選項
- [x] 5.2 實作 schema 名稱驗證（kebab-case，不得有空白）
- [x] 5.3 使用 `@inquirer/prompts` 實作描述欄位互動式詢問
- [x] 5.4 使用多選式互動提示讓使用者選擇 artifact 並顯示說明
- [x] 5.5 建立 schema 目錄與 `schema.yaml`，並寫入選定設定
- [x] 5.6 為選擇的 artifacts 建立預設模板檔案
- [x] 5.7 加入 `--default` 標誌時，更新 `openspec/config.yaml` 指定新 schema 為預設
- [x] 5.8 加入覆寫保護，檢查 schema 是否已存在，需 `--force`
- [x] 5.9 新增文字輸出，顯示建立路徑與下一步操作提示
- [x] 5.10 新增 JSON 輸出：`{ created, path, schema }`
- [x] 5.11 實作非互動模式，搭配 `--description` 與 `--artifacts` 旗標

## 6. 測試

- [x] 6.1 在 `test/commands/schema.test.ts` 中新增 `schema which` 指令的單元測試
- [x] 6.2 新增 `schema validate` 指令的單元測試
- [x] 6.3 新增 `schema fork` 指令的單元測試
- [x] 6.4 新增 `schema init` 指令的單元測試
- [x] 6.5 使用 `@inquirer/prompts` 測試互動模式的模擬
- [x] 6.6 測試所有指令的 JSON 輸出格式
- [x] 6.7 測試錯誤案例：無效名稱、找不到、已存在、循環偵測

## 7. 文件與優化

- [x] 7.1 新增所有 schema 子指令的 CLI 幫助文字
- [x] 7.2 更新 shell 補全以包含 schema 指令
- [x] 7.3 進行 lint 檢查並修復問題（`npm run lint`）
- [x] 7.4 執行完整測試套件（`npm test`）