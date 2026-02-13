# 新增更新指令

## 為什麼

用戶需要一種方式，在 OpenSpec 套件釋出新版本並改進 AI 代理指令或結構規範時，更新本地的 OpenSpec 指令檔（README.md 與 CLAUDE.md）。

## 變更內容

- 新增 `openspec update` CLI 指令，用來更新 OpenSpec 指令檔
- 用最新模板取代 `openspec/README.md`
  - 安全，因為該檔案完全由 OpenSpec 管理
- 只更新 `CLAUDE.md` 中由 OpenSpec 管理的區塊，使用標記符號
  - 保留標記符號外所有使用者內容
  - 若缺少 `CLAUDE.md`，則建立並填入管理區塊
- 更新後顯示成功訊息（僅 ASCII 安全）："Updated OpenSpec instructions"
  - 若終端支援，開頭可顯示勾勾符號
  - 操作具有冪等性（重複執行結果相同）

## 影響範圍

- 影響規格：`cli-update` （新增功能）
- 影響程式碼：
  - `src/core/update.ts`（新指令類別，結構與 `InitCommand` 相似）
  - `src/cli/index.ts`（註冊新指令）
  - 使用現有模板，由 `TemplateManager` 與 `readmeTemplate` 提供

## 不在此範圍

- 本變更不引入 `.openspec/config.json`，仍使用預設目錄名稱 `openspec`