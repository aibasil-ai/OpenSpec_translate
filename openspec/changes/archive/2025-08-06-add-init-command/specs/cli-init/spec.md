# CLI Init 規範

## 目的

`openspec init` 指令應建立完整的 OpenSpec 目錄結構於任意專案中，使其能立即採用 OpenSpec 規範，並支援多種 AI 程式輔助工具。

## 行為

### 進度指示器

當執行初始化步驟時  
則在背景靜默驗證環境（除非有錯誤否則不輸出）  
並以 ora 旋轉指示器顯示進度：  
- 顯示旋轉指示器：「⠋ Creating OpenSpec structure...」  
- 成功後顯示：「✔ OpenSpec structure created」  
- 顯示旋轉指示器：「⠋ Configuring AI tools...」  
- 成功後顯示：「✔ AI tools configured」

### 目錄建立

當執行 `openspec init` 時  
則建立以下目錄結構：  
```
openspec/
├── project.md
├── README.md
├── specs/
└── changes/
    └── archive/
```

### 檔案產生

指令應產生：  
- `README.md`，包含完整的 OpenSpec 指令給 AI 輔助工具  
- `project.md`，提供專案上下文範本

### AI 工具設定

當以互動模式執行時  
則提示使用者選擇要設定的 AI 工具：  
- Claude Code（更新/建立專案根目錄的`CLAUDE.md`，內含 OpenSpec 標記）  
- Cursor（未來支援）  
- Aider（未來支援）

### AI 工具設定細節

當選擇 Claude Code 時  
則在專案根目錄（非 openspec/ 目錄內）建立或更新 `CLAUDE.md`

當 `CLAUDE.md` 不存在時  
則建立新檔案包含以下用標記包裹的 OpenSpec 內容：  
```markdown
<!-- OPENSPEC:START -->
# OpenSpec Project

This document provides instructions for AI coding assistants on how to use OpenSpec conventions for spec-driven development. Follow these rules precisely when working on OpenSpec-enabled projects.

This project uses OpenSpec for spec-driven development. Specifications are the source of truth.

See @openspec/README.md for detailed conventions and guidelines.
<!-- OPENSPEC:END -->
```

當 `CLAUDE.md` 已存在時  
則保留所有現有內容  
並在檔案開頭插入上述帶標記的 OpenSpec 內容  
且確保標記不會重複出現

標記系統應：  
- 使用 `<!-- OPENSPEC:START -->` 標示受管理內容起點  
- 使用 `<!-- OPENSPEC:END -->` 標示受管理內容終點  
- 允許 OpenSpec 更新該段內容而不影響使用者自訂部分  
- 保留標記外所有內容不變

使用標記的原因：  
- 使用者可能已有自訂 CLAUDE.md 指令需要保留  
- OpenSpec 可在未來版本更新其指令內容  
- 清楚區分由 OpenSpec 管理與使用者管理的內容界線

### 互動模式

當執行時  
則提示使用者：「Which AI tool do you use?」  
並顯示單選選單提供可用工具：  
- Claude Code  
並顯示無法選擇但標記為「coming soon」的選項：  
- Cursor (coming soon)  
- Aider (coming soon)  
- Continue (coming soon)

使用者操作：  
- 使用方向鍵於選項間移動  
- 按 Enter 選擇目前高亮選項

### 安全檢查

當 `openspec/` 目錄已存在時  
則顯示錯誤並以 ora 失敗指示器標示：  
「✖ Error: OpenSpec seems to already be initialized. Use 'openspec update' to update the structure.」

當檢查初始化可行性時  
則靜默驗證目標目錄寫入權限  
僅在權限不足時顯示錯誤

### 成功輸出

當初始化成功完成時  
則顯示 AI 驅動工作流程的可操作提示：  
```
✔ OpenSpec initialized successfully!

Next steps - Copy these prompts to Claude:

────────────────────────────────────────────────────────────
1. Populate your project context:
   "Please read openspec/project.md and help me fill it out
    with details about my project, tech stack, and conventions"

2. Create your first change proposal:
   "I want to add [YOUR FEATURE HERE]. Please create an
    OpenSpec change proposal for this feature"

3. Learn the OpenSpec workflow:
   "Please explain the OpenSpec workflow from openspec/README.md
    and how I should work with you on this project"
────────────────────────────────────────────────────────────
```

提示內容應：  
- 可直接複製貼上用於 AI 工具  
- 引導使用者進行 AI 驅動工作流程  
- 將佔位文字 ([YOUR FEATURE HERE]) 替換為實際功能描述

### 離開代碼

- 0：成功  
- 1：一般錯誤（含 OpenSpec 目錄已存在時）  
- 2：權限不足（預留未來使用）  
- 3：使用者取消操作（預留未來使用）

## 原因

手動建立 OpenSpec 結構容易出錯且阻礙採用。統一的 init 指令確保：  
- 所有專案結構一致  
- 必要 AI 指示檔案確實包含其中  
- 新專案迅速上手  
- 從一開始即有清楚的規範