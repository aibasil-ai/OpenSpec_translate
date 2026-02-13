# 更新代理指令檔案名稱 - 任務

## 1. 重新命名指令檔案
- [x] 將 `openspec/README.md` 重新命名為 `openspec/AGENTS.md`
- [x] 更新根目錄中所有對新路徑的引用

## 2. 更新範本
- [x] 將 `src/core/templates/readme-template.ts` 重新命名為 `agents-template.ts`
- [x] 更新匯出常數名稱從 `readmeTemplate` 改為 `agentsTemplate`

## 3. 調整 CLI 指令
- [x] 修改 `openspec init` 指令，以生成 `AGENTS.md`
- [x] 更新 `openspec update` 指令，以刷新 `AGENTS.md`
- [x] 確保 CLAUDE.md 標記連結至 `@openspec/AGENTS.md`

## 4. 更新規格說明
- [x] 修改 `cli-init` 規格，引用 `AGENTS.md`
- [x] 修改 `cli-update` 規格，引用 `AGENTS.md`
- [x] 修改 `openspec-conventions` 規格，將 `AGENTS.md` 加入專案結構

## 5. 驗證
- [x] 執行 `pnpm test`