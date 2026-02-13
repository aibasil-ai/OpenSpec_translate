## 1. 防止回歸錯誤
- [x] 1.1 新增單元測試，將包含 CRLF 的變更文件輸入 `MarkdownParser.parseChange`，並斷言能正確偵測到 `Why`／`What Changes`。
- [x] 1.2 新增 CLI spawn／端對端測試，寫入 CRLF 變更文件，執行 `openspec validate` 並期待成功。

## 2. 正規化解析
- [x] 2.1 在建立 `MarkdownParser` 時正規化行尾字元，使標頭與內容比較時忽略 `\r`。
- [x] 2.2 確保所有 CLI 入口點（validate、view、spec 轉換）都重用此正規化的解析流程。

## 3. 文件與驗證
- [x] 3.1 更新 `cli-validate` 規格，加入涵蓋 CRLF 行尾的情境說明。
- [x] 3.2 執行解析器與 CLI 的測試套件（`pnpm test` 及相關 spawn 測試）以確認修正效果。