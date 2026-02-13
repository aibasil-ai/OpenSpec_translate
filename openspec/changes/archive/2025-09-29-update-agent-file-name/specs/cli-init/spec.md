## 修改後的需求

### 需求：目錄建立  
此指令必須建立完整的 OpenSpec 目錄結構，包含所有必要目錄與檔案。

#### 場景：建立 OpenSpec 結構  
- **當** 執行 `openspec init`  
- **則** 建立以下目錄結構：  
```
openspec/
├── project.md
├── AGENTS.md
├── specs/
└── changes/
    └── archive/
```

### 需求：檔案生成  
此指令必須產生適用於立即使用的範本檔案，且內容應恰當。

#### 場景：生成範本檔案  
- **當** 初始化 OpenSpec  
- **則** 產生包含完整 OpenSpec AI 助手指令的 `AGENTS.md`  
- **且** 產生含專案背景範本的 `project.md`

### 需求：AI 工具配置細節  
此指令必須使用標記系統，妥善配置指定 AI 工具（如 CLAUDE.md），並載入 OpenSpec 專屬指令。

#### 場景：建立新的 CLAUDE.md  
- **當** `CLAUDE.md` 不存在  
- **則** 新增該檔案，內容為包覆在標記中的 OpenSpec 指令，且參考 `@openspec/AGENTS.md`

### 需求：成功輸出訊息  
成功初始化後，此指令必須提供清晰且可執行的後續步驟提示。

#### 場景：顯示成功訊息  
- **當** 初始化成功完成  
- **則** 顯示提示訊息：「請說明 openspec/AGENTS.md 中的 OpenSpec 工作流程，以及我該如何在此專案中與你協作」