# Init 指令技術設計

## 架構概覽

init 指令採用模組化架構，具有明確的職責分離：

```
CLI 層 (src/cli/index.ts)
    ↓
核心邏輯 (src/core/init.ts)
    ↓
範本 (src/core/templates/)
    ↓
檔案系統工具 (src/utils/file-system.ts)
```

## 主要設計決策

### 1. 範本管理

**決策**：將範本以 TypeScript 模組形式儲存，而非獨立檔案  
**理由**：  
- 確保範本與編譯後程式碼打包在一起  
- 允許動態內容插入  
- 範本處理具型別安全  
- 無需複雜的檔案路徑解析  

### 2. 互動模式與非互動模式

**決策**：支援互動（預設）與非互動兩種模式  
**理由**：  
- 互動模式提升開發者體驗  
- 非互動模式適用 CI/CD 及自動化流程  
- 參數：`--yes` 接受所有預設值，`--no-input` 完全自動化  

### 3. 目錄結構建立

**決策**：先建立所有目錄，再寫入檔案  
**理由**：  
- 權限問題時能快速失敗  
- 明確交易邊界  
- 失敗時較易清理  

### 4. 錯誤處理策略

**決策**：發生失敗時實施回滾  
**理由**：  
- 避免部份安裝造成狀態不完整  
- 清楚錯誤狀態  
- 改善使用者體驗  

## 實作細節

### 檔案系統操作

```typescript
// 原子性目錄建立與回滾機制
interface InitTransaction {
  createdPaths: string[];
  rollback(): Promise<void>;
  commit(): Promise<void>;
}
```

### 範本系統

```typescript
interface Template {
  path: string;
  content: string | ((context: ProjectContext) => string);
}

interface ProjectContext {
  projectName: string;
  description: string;
  techStack: string[];
  conventions: string;
}
```

### CLI 指令結構

```bash
openspec init [path]           # 在指定路徑初始化（預設：目前目錄）
  --yes                       # 接受所有預設值
  --no-input                  # 跳過所有提示
  --force                     # 覆寫已存在的 OpenSpec 目錄
  --dry-run                   # 顯示將會建立的內容
```

## 安全考量

1. **路徑穿越攻擊**：清理所有使用者提供的路徑  
2. **檔案權限**：開始前檢查寫入權限  
3. **已存在檔案**：未明確 `--force` 不覆寫  
4. **範本注入**：範本中清理使用者輸入  

## 未來擴充性

本設計支援以下未來增強功能：  
- 自訂範本來源  
- 專案類型預設（API、網頁應用、函式庫）  
- 其他文件系統的遷移支援  
- 與版本控管系統整合