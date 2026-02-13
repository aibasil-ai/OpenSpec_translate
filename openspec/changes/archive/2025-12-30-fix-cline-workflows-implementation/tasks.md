## 1. 更新 ClineSlashCommandConfigurator
- [x] 在 `src/core/configurators/slash/cline.ts` 中將 FILE_PATHS 從 `.clinerules/openspec-*.md` 修改為 `.clinerules/workflows/openspec-*.md`

## 2. 更新測試
- [x] 將 `test/core/update.test.ts` 中的 "should refresh existing Cline rule files" 測試修改為使用 workflow 路徑
- [x] 將 `test/core/init.test.ts` 中的 "should create Cline rule files with templates" 測試修改為使用 workflow 路徑

## 3. 更新文件說明
- [x] 在 README.md 表格中更新 Cline 的說明為「位於 `.clinerules/workflows/` 目錄中的 Workflows」

## 4. 驗證變更
- [x] 確保所有測試在新路徑下皆通過
- [x] 驗證變更符合 OpenSpec 約定