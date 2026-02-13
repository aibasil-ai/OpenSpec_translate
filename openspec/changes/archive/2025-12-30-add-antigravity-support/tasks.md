## 1. CLI init 支援
- [x] 1.1 在 native-tool 選單中顯示 Antigravity（互動式 + `--tools`），使其可與其他 IDE 一起切換。
- [x] 1.2 生成 `.agent/workflows/openspec-proposal.md`、`openspec-apply.md` 和 `openspec-archive.md`，YAML frontmatter 僅限每個階段的單一 `description` 欄位，且內容包裹在 OpenSpec 標記裡。
- [x] 1.3 確認工作區腳手架包含遺漏目錄的建立與重跑情境，以便重複 init 能刷新管理區塊。

## 2. CLI update 支援
- [x] 2.1 在執行 `openspec update` 時偵測已存在的 Antigravity 工作流程檔案，只刷新管理的內容區塊，缺檔時跳過建立。
- [x] 2.2 確保更新邏輯完整保留 init 時撰寫的 `description` frontmatter 區塊（包含大小寫與空格），並與其他工具一同刷新內容範本。

## 3. 範本與測試
- [x] 3.1 新增 Antigravity 的共用範本項目，重用 Windsurf 的內容，但目標改為 `.agent/workflows` 資料夾，且 frontmatter 僅包含描述欄位。
- [x] 3.2 擴充自動化覆蓋範圍（單元測試或整合測試），驗證 init 與 update 能產生預期的檔案路徑與 frontmatter + 內容標記。