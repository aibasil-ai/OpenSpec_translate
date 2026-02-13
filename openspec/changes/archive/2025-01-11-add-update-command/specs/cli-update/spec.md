# 更新指令規範

## 目的

作為使用 OpenSpec 的開發者，我希望在新版本釋出時更新我專案中的 OpenSpec 指令，藉此受惠於對 AI 代理指令的改進。

## 核心需求

### 更新行為

update 指令應更新 OpenSpec 指令檔案至最新範本版本。

當使用者執行 `openspec update` 時，指令應該：
- 檢查 `openspec` 目錄是否存在
- 將 `openspec/README.md` 完整替換為最新範本
- 使用標記更新 `CLAUDE.md` 中 OpenSpec 管理的區塊
  - 保留標記外的使用者內容
  - 若 `CLAUDE.md` 不存在，則建立檔案
- 顯示 ASCII 安全的成功訊息：「Updated OpenSpec instructions」

### 前置條件

指令應要求：
- 必須存在已建立的 `openspec` 目錄（由 `openspec init` 建立）

若 `openspec` 目錄不存在，則：
- 顯示錯誤訊息：「No OpenSpec directory found. Run 'openspec init' first.」
- 以代碼 1 結束執行

### 檔案處理

更新指令應：
- 完全替換 `openspec/README.md` 為最新範本
- 僅更新 `CLAUDE.md` 中 OpenSpec 管理區塊（以標記界定）
- 使用預設目錄名稱 `openspec`
- 具有冪等性（多次執行不產生額外影響）

## 邊緣狀況

### 檔案權限
若寫入檔案失敗，則允許錯誤自然冒出並攜帶檔案路徑資訊。

### 缺少 CLAUDE.md
若 `CLAUDE.md` 不存在，則使用範本內容建立該檔案。

### 自訂目錄名稱
此版本不支援自訂，僅使用預設目錄名稱 `openspec`。

## 成功標準

使用者應能：
- 單指令更新 OpenSpec 指令內容
- 取得最新的 AI 代理指令
- 清楚看到更新成功的確認訊息

更新程序應：
- 簡單且快速（不進行版本檢查）
- 可預期（每次結果相同）
- 自足（不需網路）