## MODIFIED 要求

### 要求：專案結構  
OpenSpec 專案應保持規範與變更的一致目錄結構。

#### 情境：初始化專案結構  
- **當** OpenSpec 專案被初始化時  
- **則** 應具備以下結構：
```
openspec/
├── project.md              # 專案特定背景說明
├── AGENTS.md               # AI 助理指令
├── specs/                  # 目前部署的功能
│   └── [capability]/       # 單一、聚焦的功能
│       ├── spec.md         # 內容與目的 (WHAT 與 WHY)
│       └── design.md       # 實作方式 (HOW，可選，針對已建立的模式)
└── changes/                # 提議變更
    ├── [change-name]/      # 具描述性的變更識別名稱
    │   ├── proposal.md     # 為何、內容與影響
    │   ├── tasks.md        # 實作待辦清單
    │   ├── design.md       # 技術決策（可選）
    │   └── specs/          # 完整未來狀態
    │       └── [capability]/ 
    │           └── spec.md # 簡潔 Markdown（無差異語法）
    └── archive/            # 已完成變更
        └── YYYY-MM-DD-[name]/
```