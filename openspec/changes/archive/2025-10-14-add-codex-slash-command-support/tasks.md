## 1. CLI 整合
- [x] 1.1 將 Codex 加入 init 工具選擇器，顯示文字說明提示詞位於全域 `.codex/prompts/` 目錄，並實作「已配置」偵測，透過檢查受管理的 Codex 提示詞檔案來判斷。
- [x] 1.2 實作 `CodexSlashCommandConfigurator`，寫入 `.codex/prompts/openspec-{proposal,apply,archive}.md`，確保提示詞目錄存在，並將內容包裹在 OpenSpec 標記中。
//（不需要輔助命令）
- [x] 1.3 在斜線命令註冊表中註冊此 configurator，並在 init/update 程序中納入 Codex，使兩個指令在合適時候都會呼叫新的 configurator。

## 2. 提示詞範本
- [x] 2.1 擴充共用的斜線命令範本（或新增 Codex 專用包裝），注入編號佔位符（`$1`、`$2`、…），以符合 Codex 對用戶輸入參數的期待。
- [x] 2.2 確認產出的 Markdown 符合 Codex 格式規範（無前置欄位，首段為標題布局），並且符合參考截圖中問題分析器風格。

## 3. 更新支援與測試
- [x] 3.1 更新 `openspec update` 流程，使其在檔案缺失時更新現有 Codex 提示詞而不新增新檔。
- [x] 3.2 新增整合測試，透過設定 `CODEX_HOME` 使用臨時的全域 Codex 提示詞目錄，斷言標記保留且更新過程能保持幂等。
- [x] 3.3 在 README 與 CHANGELOG 中說明 Codex 僅全域探索與自動安裝。
- [x] 3.3 確認錯誤處理能在 CLI 無法寫入 Codex 提示詞目錄（權限、找不到家目錄等狀況）時提供清楚路徑提示。

## 4. 文件說明
- [x] 4.1 在 README 與更新日誌中記錄 Codex 斜線命令支援，與其他助理整合並列說明。
- [x] 4.2 新增版本公告摘要，提醒 Codex 使用者可使用產生的 `/openspec-proposal`、`/openspec-apply` 與 `/openspec-archive` 指令。