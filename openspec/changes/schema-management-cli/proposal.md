## 為什麼

目前建立和管理專案區域的 schema 需要手動建立目錄、複製檔案，且必須依賴結構正確與否。使用者只有在執行指令失敗時，才會發現結構錯誤。此摩擦降低 schema 自訂的意願，也使得依專案需求調整 OpenSpec 工作流程更加困難。

主要痛點：
- **手動搭建骨架**：使用者必須手動建立正確結構的 `openspec/schemas/<name>/`
- **無驗證回饋**：schema 錯誤直到指令實際使用時才會被偵測出來
- **難以從既有基礎開始**：沒有簡單方式以現有 schema 為基礎建立自訂 schema
- **解析除錯不易**：當 schema 無法如預期解析時，無法得知解析路徑

## 變更內容

新增 `openspec schema` 指令群組，包含建立、複製、驗證以及檢視 schema 的子指令。

### 指令

1. **`openspec schema init <name>`** - 互動式精靈，協助搭建新專案 schema
   - 提示輸入 schema 描述
   - 提示選擇要包含的 artefacts（並附說明）
   - 建立含有 `schema.yaml` 與範本檔案的有效目錄結構
   - 可選擇將此 schema 設為專案預設，寫入 `openspec/config.yaml`

2. **`openspec schema fork <source> [name]`** - 複製現有 schema 作為起點
   - 從使用者覆寫或套件內建複製
   - 允許重新命名（預設為 `<source>-custom`）
   - 保留所有範本與設定檔

3. **`openspec schema validate [name]`** - 驗證 schema 結構與範本
   - 檢查 `schema.yaml` 是否有效
   - 驗證所有引用的範本是否存在
   - 回報缺失或格式錯誤的檔案
   - 不指定名稱則驗證專案中所有 schema

4. **`openspec schema which <name>`** - 顯示 schema 解析路徑
   - 顯示 schema 來源位置（專案/使用者/套件）
   - 顯示 schema 目錄完整路徑
   - 有助於除錯遮蔽問題

## 能力

### 新能力
- `schema-init-command`：透過引導提示互動式創建新專案 schema
- `schema-fork-command`：複製現有 schema 至專案進行客製化
- `schema-validate-command`：驗證 schema 結構並於執行前回報錯誤
- `schema-which-command`：展示使用的 schema 解析位置以除錯

### 修改能力
<!-- 無改動，僅新增指令 -->

## 影響

- **程式碼**：在 `src/commands/` 實作新指令，沿用現有解析器機制
- **CLI**：新增 `schema` 指令群組及其四個子指令
- **依賴**：可能於 `schema init` 使用 `enquirer` 或類似互動提示函式庫
- **文件**：需更新 CLI 指令參考與 schema 客製化指南