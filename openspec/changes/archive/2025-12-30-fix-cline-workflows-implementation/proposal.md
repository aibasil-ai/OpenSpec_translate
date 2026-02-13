## 為什麼  
Cline 的實作在架構上有誤。根據 Cline 官方文件，Cline 使用 workflows 來做即時自動化，rules 則是作為行為準則。OpenSpec 的 slash 命令是程序式的 workflow（支架 → 實作 → 封存），而非行為規則，因此應該放在 `.clinerules/workflows/`，而非 `.clinerules/`。

## 變更內容  
- 更新 ClineSlashCommandConfigurator，改用 `.clinerules/workflows/` 路徑取代 `.clinerules/` 路徑  
- 更新所有測試，以期待正確的 workflow 檔案位置  
- 更新 README.md 文件，改為描述 workflows 而非 rules  
- **重大更新**：現有 Cline 使用者需重新執行 `openspec init` 以取得修正後的 workflow 檔案  

## 影響  
- 受影響的規格：cli-init、cli-update（修正 Cline workflow 路徑）  
- 受影響的程式碼：`src/core/configurators/slash/cline.ts`、測試檔案、README.md  
- 修改的檔案：`.clinerules/workflows/openspec-*.md`（由 `.clinerules/openspec-*.md` 移動）