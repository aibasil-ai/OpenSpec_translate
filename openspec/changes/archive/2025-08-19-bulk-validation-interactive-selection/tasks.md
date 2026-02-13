# 實作任務清單

## 1. Change 命令：互動式驗證選擇
- [x] 1.1 在 `src/cli/index.ts` 的 `change validate` 中新增 `--no-interactive` 旗標
- [x] 1.2 在 `src/commands/change.ts` 實作互動式啟用條件，考慮 TTY 與環境變數 `OPEN_SPEC_INTERACTIVE=0`
- [x] 1.3 當未提供 `[change-name]` 且允許互動時，提示列出所有有效變更（排除 `archive/`），並驗證選擇的變更
- [x] 1.4 保留目前非互動備援：印出可用變更 ID 並提示，設定 `process.exitCode = 1`
- [x] 1.5 測試：新增互動與非互動流程相關測試
  - 新增檔案 `test/commands/change.interactive-validate.test.ts`

## 2. Spec 命令：互動式驗證選擇
- [x] 2.1 讓 `spec validate` 接受可選的 `[spec-id]` 參數（在 `src/commands/spec.ts` 註冊）
- [x] 2.2 新增 `--no-interactive` 旗標至 `spec validate`
- [x] 2.3 實作互動式啟用條件，考慮 TTY 與 `OPEN_SPEC_INTERACTIVE=0`
- [x] 2.4 當未提供 `[spec-id]` 且允許互動時，提示從 `openspec/specs/*/spec.md` 選擇並驗證選定項目
- [x] 2.5 保留目前非互動備援：印出錯誤並以非零退出碼結束
- [x] 2.6 測試：新增互動與非互動流程測試
  - 新增檔案 `test/commands/spec.interactive-validate.test.ts`

## 3. 新增頂層 `validate` 指令
- [x] 3.1 在 `src/cli/index.ts` 新增 `validate` 指令
  - 選項：`--all`、`--changes`、`--specs`、`--type <change|spec>`、`--strict`、`--json`、`--no-interactive`
  - 使用方式：`openspec validate [item-name]`
- [x] 3.2 建立 `src/commands/validate.ts`，實作以下功能：
  - [x] 3.2.1 未傳入參數時的互動式選擇器（選項：全部、變更、規格、特定項目）
  - [x] 3.2.2 非互動備援，印出提示訊息並以 1 為退出碼
  - [x] 3.2.3 直接驗證指定項目，並自動判斷類型
  - [x] 3.2.4 若名稱同時存在變更與規格，顯示不明確錯誤，建議使用 `--type` 或子命令
  - [x] 3.2.5 未知項目處理，顯示最近相似名稱建議
  - [x] 3.2.6 支援 `--all`、`--changes`、`--specs` 批次驗證（排除 `openspec/changes/archive/`）
  - [x] 3.2.7 支援 `--strict` 與 `--json` 選項；JSON 格式符合規範
  - [x] 3.2.8 若有任何驗證失敗，以退出碼 1 結束程序
  - [x] 3.2.9 批次驗證限制併發數（預設 4 到 8 個）
  - [x] 3.2.10 顯示批次執行進度（目前項目、執行計數）

## 4. 工具函式與共用輔助
- [x] 4.1 新增 `src/utils/interactive.ts`，含函式 `isInteractive(stdin: NodeJS.ReadStream, noInteractiveFlag?: boolean): boolean`
  - 依據條件：`process.stdin.isTTY`、`--no-interactive` 旗標、`OPEN_SPEC_INTERACTIVE=0`
- [x] 4.2 新增 `src/utils/item-discovery.ts`，包含：
  - `getActiveChangeIds(root = process.cwd()): Promise<string[]>`（排除 `archive/`）
  - `getSpecIds(root = process.cwd()): Promise<string[]>`（檢查有 `spec.md` 的資料夾）
- [ ] 4.3 （選擇性）新增 `src/utils/concurrency.ts`，輔助有限併發執行
- [x] 4.4 重新使用 `src/core/validation/validator.ts` 進行項目驗證

## 5. JSON 輸出（批次驗證）
- [x] 5.1 實作 JSON 架構：
  - `items: Array<{ id: string, type: "change"|"spec", valid: boolean, issues: Issue[], durationMs: number }>`
  - `summary: { totals: { items: number, passed: number, failed: number }, byType: { change?: { items: number, passed: number, failed: number }, spec?: { items: number, passed: number, failed: number } } }`
  - `version: "1.0"`
- [x] 5.2 確認若有 `items[].valid === false`，程序退出碼為 1
- [x] 5.3 測試涵蓋 JSON 結構（關鍵字、類型、計數）與退出碼行為
  - 新增檔案 `test/commands/validate.test.ts`

## 6. 進度與使用者體驗
- [x] 6.1 使用 `ora` 或簡易終端列印顯示目前處理項目與計數
- [x] 6.2 在 `--json` 模式下，保持輸出穩定（不輸出到 stdout，必要時在 stderr 顯示進度）
- [x] 6.3 確保併發限制下的回應性

## 7. 測試
- [x] 7.1 新增頂層 validate 測試：`test/commands/validate.test.ts`
  - 包含非互動提示、`--all` JSON 輸出、`--specs` 併發行為、不明確錯誤提示
- [ ] 7.2 新增 `isInteractive` 與項目發現輔助函式的單元測試
- [x] 7.3 擴充現有 change/spec 命令測試以涵蓋互動式 `validate`
  - 新增檔案 `test/commands/change.interactive-validate.test.ts`、`test/commands/spec.interactive-validate.test.ts`

## 8. CLI 幫助文件與說明
- [x] 8.1 更新 `src/cli/index.ts` 中指令描述與選項說明
- [x] 8.2 確認幫助輸出包含 `validate` 指令及其旗標
- [x] 8.3 確保 `openspec/changes/bulk-validation-interactive-selection/specs/*` 下既有規格依然符合

## 9. 非功能需求
- [x] 9.1 程式碼風格與型別：匯出 API 明確標註型別，避免使用 `any`
- [x] 9.2 無 linter 錯誤，格式穩定，避免無關重構
- [x] 9.3 對未受影響的指令維持現有行為

## 10. 驗收標準對應
- [x] AC-1：`openspec change validate` 互動式選擇（無參數時，僅限 TTY，尊重 `--no-interactive` 與環境設置）— 符合 cli-change 規範
- [x] AC-2：`openspec spec validate` 互動式選擇（無參數時，僅限 TTY，尊重 `--no-interactive` 與環境設置）— 符合 cli-spec 規範
- [x] AC-3：新 `openspec validate` 支援互動式選擇、批次與過濾驗證、JSON 架構、進度顯示、併發及退出碼 — 符合 cli-validate 規範