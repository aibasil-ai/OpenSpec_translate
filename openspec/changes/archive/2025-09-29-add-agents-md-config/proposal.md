# 新增 AGENTS.md 標準支援至 Init/Update

## 摘要
- 讓 `openspec init` 能管理根目錄的 `AGENTS.md` 檔案，使用與 `CLAUDE.md` 相同的標記系統。
- 讓 `openspec update` 可刷新或生成該根目錄的 `AGENTS.md`，確保相容 AGENTS 的工具隨時取得最新指示。
- 保持現有的 `openspec/AGENTS.md` 範本為權威來源，同時確保讀取 `AGENTS.md` 指示的助理能自動得到最新指南。

## 動機
README 現已指引團隊使用相容 AGENTS.md 的助理，但 CLI 目前僅管理 `CLAUDE.md`。專案必須自行建立根目錄的 `AGENTS.md` 檔案以利用此標準，且若管理者忘記手動複製內容，更新將會失效。擴充 `init` 與 `update` 將填補此缺口，使 OpenSpec 真正達成對一流 AGENTS 支援的承諾。

## 建議方案
1. 在 `openspec init` 選擇流程中新增「AGENTS.md 標準」選項，用以建立或刷新根目錄的 `AGENTS.md` 檔案，並以 OpenSpec 標記包覆，與現有的 CLAUDE 整合方式相同。
2. 建立檔案時，從 `openspec/AGENTS.md` 所使用的相同範本擷取管理內容，確保兩處同步。
3. 更新 `openspec update`，使其總是刷新根目錄的 `AGENTS.md`（遺失時則建立），同時更新 `openspec/AGENTS.md` 以及其他已設定助理檔案。
4. 在 CLI 規格中記錄新行為，並針對兩個指令編寫測試，驗證標記處理（避免重複標記，保留區塊外使用者內容）。

## 範圍外
- 除了共享指示區塊，更深入新增 AGENTS 專屬提示或工作流程。
- 非互動式旗標或一次設定多標準。
- 更廣泛重構範本的儲存或載入方式。

## 風險與緩解措施
- **風險：** 不慎覆寫管理區塊外的使用者編輯內容。
  - **緩解：** 重用與 `CLAUDE.md` 共用的標記更新輔助函式，並新增測試以涵蓋區塊前後含自訂文字的檔案。
- **風險：** `openspec/AGENTS.md` 與根目錄檔案內容不同步。
  - **緩解：** 根目錄檔案直接取自權威範本，而非內嵌重複字串。
- **風險：** 使用者對何時建立檔案存疑。
  - **緩解：** 記錄建立與更新操作，且在 `init` 的說明文字中提及 AGENTS 選項。