# 更新代理指令檔案名稱

## 問題
代理指令存放於 `openspec/README.md`，與專案慣用的 README 用途重疊，造成工具與貢獻者的混淆。

## 解決方案
將代理指令檔案重新命名為 `openspec/AGENTS.md`，並更新 OpenSpec 工具使用新檔名：
- `openspec init` 產生 `AGENTS.md` 取代 `README.md`
- 模板與程式碼引用 `AGENTS.md`
- 規範與文件作相應更新

## 好處
- 與專案文件清楚分離
- 命名與其他代理指令檔案一致
- 簡化工具與專案入門流程

## 實作
- 重新命名指令檔案與模板
- 更新 CLI 指令（`init`、`update`）以讀寫 `AGENTS.md`
- 調整規範與文件指向新路徑

## 風險
- 現有專案可能仍依賴 `README.md`
- 工具可能遺漏舊檔名的引用

## 成功指標
- `openspec init` 產生 `openspec/AGENTS.md`
- `openspec update` 更新 `AGENTS.md`
- 所有規範均引用 `openspec/AGENTS.md`