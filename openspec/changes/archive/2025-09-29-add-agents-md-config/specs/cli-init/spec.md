## 修改後需求  
### 需求：AI 工具配置  
指令必須根據使用者選擇，以 OpenSpec 指令來配置 AI 程式輔助工具。

#### 情境：提示用戶選擇 AI 工具  

- **當** 執行時  
- **則** 提示用戶選擇要配置的 AI 工具：  
  - Claude Code（✅ 可用 OpenSpec 自訂斜線命令）  
  - Cursor（✅ 可用 OpenSpec 自訂斜線命令）  
  - AGENTS.md（支援 Codex、Amp、Copilot 等）  

### 需求：AI 工具配置細節  
指令必須使用標記系統，妥善配置被選擇的 AI 工具加入 OpenSpec 專屬指示。

#### 情境：配置 Claude Code  

- **當** 選擇 Claude Code  
- **則** 建立或更新專案根目錄的 `CLAUDE.md`（非放在 openspec/ 目錄中）  

#### 情境：配置 AGENTS 標準  

- **當** 選擇 AGENTS.md 標準  
- **則** 建立或更新專案根目錄的 `AGENTS.md`（非放在 openspec/ 目錄中）  

#### 情境：首次建立 CLAUDE.md  

- **當** `CLAUDE.md` 不存在時  
- **則** 建立新檔案，內容以標記包覆 OpenSpec 指令：  
```markdown
<!-- OPENSPEC:START -->
# OpenSpec 專案

本文件提供 AI 程式輔助工具如何使用 OpenSpec 規範做規格驅動開發的指示。進行 OpenSpec 啟用專案時，請嚴格遵守這些規則。

本專案使用 OpenSpec 做為規格驅動開發，規格即為唯一真實來源。

詳細慣例與指引請參閱 @openspec/AGENTS.md。
<!-- OPENSPEC:END -->
```

#### 情境：首次建立 AGENTS.md  

- **當** 專案根目錄中不存在 `AGENTS.md`  
- **則** 使用與 CLAUDE.md 相同的樣板，並以標記包覆內容建立新檔案。  

#### 情境：更新既有 CLAUDE.md  

- **當** `CLAUDE.md` 已存在  
- **則** 保留所有既有內容  
- **且** 將 OpenSpec 內容以標記包覆，插入檔案開頭  
- **且** 確保不會重複插入標記區塊（若標記已存在）  

#### 情境：更新既有 AGENTS.md  

- **當** 專案根目錄已有 `AGENTS.md`  
- **則** 保留所有既有內容  
- **且** 確保檔案開頭的 OpenSpec 管理區塊可被刷新，而且不重複出現標記  

#### 情境：使用標記系統管理內容  

- **當** 使用標記系統時  
- **則** 使用 `<!-- OPENSPEC:START -->` 標記管理內容起點  
- **且** 使用 `<!-- OPENSPEC:END -->` 標記管理內容終點  
- **且** 允許 OpenSpec 在未影響使用者自訂內容的情況下更新區塊內容  
- **且** 保留標記外所有內容不變  

使用標記原因：  
- 使用者可能已有自定的 `CLAUDE.md` 或 `AGENTS.md` 指令內容想保留  
- OpenSpec 未來版本可以更新自身指令區塊  
- 清楚分隔 OpenSpec 管理內容與使用者管理內容的界線