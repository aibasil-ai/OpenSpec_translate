# 實作任務 — 新增互動式 show 指令

## 目標
- 新增頂層 `show` 指令，具有智慧選擇與類型檢測功能。
- 在 `change show` 和 `spec show` 中，若未提供 ID，新增互動選擇功能。
- 保留原始優先輸出行為與現有的 JSON 格式及過濾機制。
- 一致尊重 `--no-interactive` 參數與環境變數 `OPEN_SPEC_INTERACTIVE=0`。

---

## 1) CLI 接線設定
- [x] 在 `src/cli/index.ts` 中新增頂層指令：`program.command('show [item-name]')`
  - 選項：
    - `--json`
    - `--type <type>` ，`<type>` 為 `change|spec`
    - `--no-interactive`
    - 允許透過 `.allowUnknownOption(true)` 傳遞未知類型參數給底層類型處理器。
  - 執行動作：實例化 `new ShowCommand().execute(itemName, options)`。
- [x] 更新 `change show` 子指令，接受 `--no-interactive` 並傳遞給 `ChangeCommand.show(...)`。
- [x] 變更 `spec show` 子指令，參數改為可選 ID（`show [spec-id]`），新增 `--no-interactive`，並傳遞給 spec show 實作。

驗收標準：
- `openspec show` 指令存在，非互動環境無參數時印出友善提示。
- 其他類型的未知參數不會造成解析崩潰，會適當警告或忽略。

---

## 2) 新模組：`src/commands/show.ts`
- [x] 建立 `ShowCommand`：
  - 方法：`execute(itemName?: string, options?: { json?: boolean; type?: string; noInteractive?: boolean; [k: string]: any })`
  - 無 `itemName` 且啟用互動：
    - 提示：「What would you like to show?」選擇 `change` 或 `spec`。
    - 讀取所選類型可用 ID，提示選擇。
    - 委派至類型專屬 show 實作。
  - 無 `itemName` 且非互動：
    - 印出示範提示：
      - `openspec show <item>`
      - `openspec change show`
      - `openspec spec show`
    - 退出碼 1。
  - 直接指定 `itemName`：
    - 由 `--type` 強制指定類型優先。
    - 否則以 `getActiveChangeIds()` 和 `getSpecIds()` 來偵測。
    - 不明確且無指定覆寫：印錯誤並建議用 `--type` 或子指令，退出碼 1。
    - 未找到：印未找到訊息及最近匹配建議，退出碼 1。
    - 成功：委派至對應類型的 show。
- [x] 旗標分域與穿透：
  - 通用：`--json` → 傳給兩種型別。
  - 變更專屬：`--deltas-only`，`--requirements-only`（舊別名）。
  - 規格專屬：`--requirements`，`--no-scenarios`，`-r/--requirement`。
  - 對解析後類型無關旗標需警告並忽略。

驗收標準：
- `openspec show <change-id> --json --deltas-only` 輸出與 `openspec change show <id> --json --deltas-only` 匹配。
- `openspec show <spec-id> --json --requirements` 輸出與 `openspec spec show <id> --json --requirements` 匹配。
- 不明確與未找到的行為符合 cli-show 規範。

---

## 3) 重構 spec show 成可重用 API
- [x] 於 `src/commands/spec.ts` 將 show 邏輯提取成可匯出的 `SpecCommand`：
  - 方法：`show(specId?: string, options?: { json?: boolean; requirements?: boolean; scenarios?: boolean; requirement?: string; noInteractive?: boolean })`
  - 重用現有輔助函式 (`parseSpecFromFile`, `filterSpec`、原始優先輸出)。
  - 保留 `registerSpecCommand`，調用 `new SpecCommand().show(...)`。
- [x] CLI 中 spec show 子指令更新為可選參數與互動行為（參見第 4 節）。

驗收標準：
- 現有 spec show 測試通過。
- 新增 `SpecCommand.show` 可供 `ShowCommand` 使用。

---

## 4) 向後相容的子指令互動行為
- [x] `src/commands/change.ts` → 擴充 `show(changeName?: string, options?: { json?: boolean; requirementsOnly?: boolean; deltasOnly?: boolean; noInteractive?: boolean })`：
  - 無 `changeName` 且開啟互動：提示可用 `getActiveChangeIds()` 供選擇，然後 show 該變更。
  - 非互動則維持現有行為（列出 ID + `openspec change list` 提示，設置 `process.exitCode = 1`）。
- [x] `src/commands/spec.ts` → `SpecCommand.show` 同理：
  - 無 `specId` 且互動：提示 `getSpecIds()`，讓用戶選擇後 show。
  - 非互動：印出缺少 `<spec-id>` 錯誤，非零退出。

驗收標準：
- 非互動環境中的 `openspec change show` 印出 ID 清單與 list 提示並非零退出。
- 非互動的 `openspec spec show` 印出缺參錯誤並非零退出。

---

## 5) 共用工具函式
- [x] 將 `nearestMatches` 和 `levenshtein` 從 `src/commands/validate.ts` 提煉至 `src/utils/match.ts` (匯出函式)。
- [x] 更新 `ValidateCommand` 和 `ShowCommand` 引用新路徑。

驗收標準：
- 建置成功，函式共享且無重複。

---

## 6) 提示、警告與訊息
- [x] 頂層 `show` 指令非互動無參提示：
  - 包含：
    - `openspec show <item>`
    - `openspec change show`
    - `openspec spec show`
    - 「Or run in an interactive terminal.」。
- [x] 不明確錯誤訊息建議使用 `--type change|spec` 或子指令。
- [x] 未找到時顯示最多 5 個最接近的匹配建議。
- [x] 無關旗標對於解析後的類型會於 stderr 警告，不崩潰。

驗收標準：
- 訊息符合 cli-show 規範的措辭、樣式且與其他部份風格統一。

---

## 7) 測試
新增測試，模擬現有使用模式（非 TTY 模擬用 `OPEN_SPEC_INTERACTIVE=0`）。

- [x] `test/commands/show.test.ts`
  - 非互動無參 → 印提示並非零退出。
  - 指定 item 偵測 change 與 spec。
  - 同時存在模糊狀況 → 報錯並建議 `--type`。
  - 未找到示範 → 顯示最近匹配。
  - 參數透傳：change 用 `--json --deltas-only`，spec 用 `--json --requirements`。
- [x] `test/commands/change.interactive-show.test.ts` (非互動 fallback)
  - 確認 `openspec change show` 無參時印 ID 與 list 提示並非零退出。
- [x] `test/commands/spec.interactive-show.test.ts` (非互動 fallback)
  - 確認 `openspec spec show` 無參時印缺參錯誤並非零退出。

驗收標準：
- 新增測試全通且現有測試無回歸。

---

## 8) 文件（非必須但建議）
- [x] 更新 `openspec/README.md`，使用範例新增新 `show` 指令，展示類型檢測與參數。

---

## 9) 非功能檢查
- [x] 執行 `pnpm build` 與 `pnpm test` 全部通過。
- [x] 無 linter/type 錯誤，訊息符合現有風格。

---

## 一致性備註
- 對文字輸出維持原始優先(raw-first)行為：直接輸出檔案內容，無格式化，與現有 `change show`、`spec show` 行為一致。
- 互動行為使用 `isInteractive` 及 `item-discovery` 輔助函式，保持一致。
- JSON 輸出保持與現有 `ChangeCommand.show` 和 `spec show` 形狀相同。