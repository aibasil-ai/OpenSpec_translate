# 技術設計

## 架構決策

### 簡易優先
- 無版本追蹤 — 始終在指令下達時更新
- 僅對 OpenSpec 管理的檔案（例如 `openspec/README.md`）進行完整替換
- 對使用者擁有的檔案（例如 `CLAUDE.md`）採用標記式更新
- 範本與套件綁定 — 無需網路
- 最小錯誤處理 — 僅檢查先決條件

### 範本策略
- 利用現有範本工具
  - `readmeTemplate` 來源於 `src/core/templates/readme-template.ts`，用於 `openspec/README.md`
  - `TemplateManager.getClaudeTemplate()` 用於 `CLAUDE.md`
- 目錄名稱固定為 `openspec`（來自 `OPENSPEC_DIR_NAME`）

### 檔案操作
- 使用非同步工具以保持一致性
  - `FileSystemUtils.writeFile` 用於 `openspec/README.md`
  - `FileSystemUtils.updateFileWithMarkers` 用於 `CLAUDE.md`
- 無需原子操作 — 使用者有 git 做版本控制
- 執行前檢查目錄是否存在

## 實作

### 更新指令 (`src/core/update.ts`)
```typescript
export class UpdateCommand {
  async execute(projectPath: string): Promise<void> {
    const openspecDirName = OPENSPEC_DIR_NAME;
    const openspecPath = path.join(projectPath, openspecDirName);

    // 1. 檢查 openspec 目錄是否存在
    if (!await FileSystemUtils.directoryExists(openspecPath)) {
      throw new Error(`找不到 OpenSpec 目錄。請先執行 'openspec init'。`);
    }

    // 2. 更新 README.md（完整替換）
    const readmePath = path.join(openspecPath, 'README.md');
    await FileSystemUtils.writeFile(readmePath, readmeTemplate);

    // 3. 更新 CLAUDE.md（標記管理）
    const claudePath = path.join(projectPath, 'CLAUDE.md');
    const claudeContent = TemplateManager.getClaudeTemplate();
    await FileSystemUtils.updateFileWithMarkers(
      claudePath,
      claudeContent,
      OPENSPEC_MARKERS.start,
      OPENSPEC_MARKERS.end
    );

    // 4. 成功訊息（ASCII 友善，勾勾由終端支援）
    console.log('已更新 OpenSpec 指令說明');
  }
}
```

## 為何採用此方式

### 優點
- **極簡**：總計約 40 行程式碼
- **快速**：無版本檢查、解析極少
- **可預期**：每次結果相同；具冪等性
- **易維護**：重複使用現有工具

### 可接受的取捨
- 無版本追蹤（避免不必要的複雜度）
- 僅對 OpenSpec 管理檔案執行完整覆蓋
- 對使用者檔案以標記管理方式更新

## 錯誤處理

僅處理關鍵錯誤：
- 找不到 `openspec` 目錄 → 丟出錯誤，由 CLI 取得並顯示友善訊息
- 檔案寫入失敗 → 讓錯誤往上拋至 CLI

## 測試策略

手動冒煙測試已足夠：
1. 在測試專案執行 `openspec init`
2. 修改兩個檔案（包含 `CLAUDE.md` 中標記外的自訂內容）
3. 執行 `openspec update`
4. 確認 `openspec/README.md` 已被完整替換；`CLAUDE.md` 中 OpenSpec 區塊更新且不影響標記外使用者內容
5. 執行兩次此命令，確保具有冪等性，且不會有重複標記
6. 測試缺少 `openspec` 目錄情形（預期失敗）