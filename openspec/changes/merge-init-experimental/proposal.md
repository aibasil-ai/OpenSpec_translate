## 為什麼

現有設置有兩個獨立指令 (`openspec init` 與 `openspec experimental`)，分別配置 OpenSpec 工作流程的不同部分。這導致用戶困惑於該執行哪個指令，造成部分設置未完成，並維持兩套並行系統（設定檔＋舊版斜線指令 vs 技能＋opsx 指令）。將以技能為基礎的工作流程設為預設，可簡化上手流程，建立單一且一致的 OpenSpec 使用方式。

## 有哪些變更

- **重大變更**：`openspec init` 現改為生成技能與 `/opsx:*` 指令，取代原有生成設定檔與 `/openspec:*` 指令
- **重大變更**：不再生成設定檔（例如 `CLAUDE.md`、`.cursorrules` 等）
- **重大變更**：不再生成舊版斜線指令（`/openspec:proposal`、`/openspec:apply`、`/openspec:archive`）
- **重大變更**：不再生成 `openspec/AGENTS.md` 與 `openspec/project.md`
- 將 `experimental` 指令功能合併至 `init`
- 新增舊版本偵測與自動清理功能，並要求使用者 Y/N 確認
- `openspec experimental` 改為隱藏別名維持向下相容
- 統一 `init` 指令使用原 `experimental` 的動畫歡迎畫面

## 功能

### 新增功能

- `legacy-cleanup`：於初始化時偵測並移除舊版 OpenSpec 產物（設定檔、舊斜線指令、AGENTS.md）

### 變更功能

- `cli-init`：重新設計，改生成技能與 opsx 指令，捨棄設定檔與舊斜線指令的產生；移除 AGENTS.md/project.md 的生成；加入舊版本清理；採用 `experimental` 的動畫歡迎畫面

## 影響範圍

- **程式碼移除**：`ToolRegistry`、`SlashCommandRegistry`、設定檔生成器、舊斜線指令範本、AGENTS.md/project.md 範本
- **程式碼移動**：將技能生成與命令轉換邏輯從 `experimental/setup.ts` 移至 `init.ts`
- **相關指令**：`init`（重寫）、`experimental`（改成隱藏別名）、`update`（可能須調整）
- **使用者遷移**：現有執行 `init` 的使用者將被提示清理舊版檔案
- **破壞性變動影響**：依賴設定檔觸發的使用者、使用 `/openspec:*` 指令的使用者將受影響