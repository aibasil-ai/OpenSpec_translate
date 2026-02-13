## 內容背景

目前 `openspec init` 與 `openspec experimental` 是兩個分開的指令，且各自用途不同：

- **init**：建立 `openspec/` 目錄，生成 `AGENTS.md` / `project.md`，設定工具配置檔案（如 `CLAUDE.md` 等），產生舊版斜線指令（例如 `/openspec:proposal` 等）
- **experimental**：產生技能（每個工具 9 個），產生 opsx 斜線指令（例如 `/opsx:new` 等），建立 `config.yaml`

技能為基礎的工作流程（experimental）是未來方向，我們將透過把它合併進 `init` 使其成為預設。

## 目標與非目標

**目標：**

- 單一 `openspec init` 指令完成整套技能基礎工作流程設置
- 為使用舊版本項目的用戶提供乾淨的升級路徑
- 移除與舊版配置檔及舊斜線指令的所有相關程式碼
- 保留 experimental 的優雅使用者體驗（動畫歡迎介面、可搜尋多選清單）

**非目標：**

- 同時支援兩種工作流程
- 提供使用舊工作流程的選項
- 保留 `/openspec:*` 指令的相容性（此為破壞性變更）

## 決策

### 決策 1：合併到 init，而非 experimental

**選擇**：重寫 `init` 指令，實作 `experimental` 的功能，然後刪除 `experimental`。

**理由**：`init` 是正牌的設置指令，用戶預期用 `init` 來啟動專案，`experimental` 原本就是暫時選項。

**考慮過的替代方案**：
- 維持 `experimental` 為主指令 → 名稱混淆，並非預設行為
- 新增新指令 → 不必要，因為已經有 `init`

### 決策 2：遺留檔案清理時提供 Y/N 提示

**選擇**：偵測遺留檔案，顯示檔案清單，提示「Legacy files detected. Upgrade and clean up? [Y/n]」，確認後才刪除。

**理由**：讓用戶知道將刪除哪些檔案。一個 Y/N 提示簡潔且明快，無需多選。

**考慮過的替代方案**：
- 多選項（保留 / 刪除 / 取消）→ 過於複雜
- 靜默刪除 → 用戶會意外
- 只警告不刪除 → 留下垃圾檔案

### 決策 3：精準移除遺留內容

**選擇**：對於混合檔案（OpenSpec 標記 + 用戶內容），只移除 OpenSpec 標記區塊；對於完全是 OpenSpec 內容的檔案，刪除整個檔案。

**理由**：尊重用戶自訂內容。以 CLAUDE.md 為例，可能包含額外使用者指示。

**邊界狀況**：
- **混合內容的配置檔**：只移除 `<!-- OPENSPEC:START -->` 到 `<!-- OPENSPEC:END -->` 區塊
- **純 OpenSpec 內容的配置檔**：刪除整個檔案（判斷標記外的內容是否全為空白或空白行）
- **舊版斜線指令資料夾**（`.claude/commands/openspec/`）：刪除整個資料夾（為我們產生的）
- **`openspec/AGENTS.md`**：刪除整個檔案（為我們產生的）
- **根目錄 `AGENTS.md`**：只移除 OpenSpec 標記區塊，保留其它部分

### 決策 6：保留 project.md 並提示遷移

**選擇**：不自動刪除 `openspec/project.md`，保留檔案並於輸出中提示用戶手動將內容遷移至 `config.yaml` 的 `context:` 欄位。

**理由**：

- `project.md` 可能包含用戶撰寫的重要專案文件
- 新工作流程改用 `config.yaml.context` 來存放相似內容（會自動注入至產物）
- 自動刪除會遺失用戶內容；自動遷移較複雜（需 LLM 壓縮）
- 用戶可手動遷移或使用 `/opsx:explore` 請 AI 協助

**遷移路徑**：

1. 遺留清理期間偵測到 `openspec/project.md` 但不刪除
2. 在輸出中顯示：「openspec/project.md 仍存在，請將其內容遷移至 config.yaml 的 context: 欄位，然後刪除」
3. 用戶手動遷移，或在探勘模式中請 Claude 幫忙：「幫我把 project.md 遷移到 config.yaml」
4. 用戶準備好後刪除 `project.md`

**為何不自動遷移？**

- `project.md` 常包含大量文字（章節、標題、佔位符）
- `config.yaml.context` 要求簡潔且高密度
- LLM 壓縮理想但增加 init 程式複雜度且結果不確定
- 手動遷移讓用戶決定真正重要內容

### 決策 4：設定 experimental 為隱藏捷徑命令

**選擇**：保留 `openspec experimental`，設為隱藏指令，實際呼叫 `init`。

**理由**：用戶熟悉 experimental 期間可繼續使用，設為隱藏不會在說明中出現。

### 決策 5：重用既有實作

**選擇**：重用 experimental 的技能模板、指令轉換器、歡迎畫面和多選功能。

**理由**：功能已成熟穩定，只需從 init 呼叫。

## 風險與權衡

| 風險 | 緩解措施 |
|-------|----------|
| 用戶自訂 `/openspec:*` 指令消失 | 在發行說明中提醒；舊有指令存在 git 紀錄中 |
| 混合內容偵測可能不完美 | 採保守策略，有疑慮則保留並警告 |
| 用戶對缺少配置檔案感到困惑 | init 輸出明確說明變更 |
| `openspec update` 可能失效 | 檢討並更新 `update` 指令以符合新架構 |

## 架構

### init 現行產出（合併後）

```
openspec/
  ├── config.yaml           # 架構設定（來自 experimental）
  ├── specs/                # 空資料夾供用戶放規格
  └── changes/              # 空資料夾供用戶放更動
      └── archive/

.<tool>/skills/             # 每個選擇工具 9 個技能
  ├── openspec-explore/SKILL.md
  ├── openspec-new-change/SKILL.md
  ├── openspec-continue-change/SKILL.md
  ├── openspec-apply-change/SKILL.md
  ├── openspec-ff-change/SKILL.md
  ├── openspec-verify-change/SKILL.md
  ├── openspec-sync-specs/SKILL.md
  ├── openspec-archive-change/SKILL.md
  └── openspec-bulk-archive-change/SKILL.md

.<tool>/commands/opsx/      # 每個選擇工具 9 個斜線指令
  ├── explore.md
  ├── new.md
  ├── continue.md
  ├── apply.md
  ├── ff.md
  ├── verify.md
  ├── sync.md
  ├── archive.md
  └── bulk-archive.md
```

### init 不再產生

- `CLAUDE.md`、`.cursorrules`、`.windsurfrules` 等配置檔案
- `openspec/AGENTS.md`
- `openspec/project.md`
- 根目錄的 `AGENTS.md` 範本
- `.claude/commands/openspec/` 舊斜線指令

### 遺留偵測目標

| 物件類型 | 偵測方式 | 移除方式 |
|----------|----------|----------|
| 配置檔（如 CLAUDE.md 等） | 檔案存在且包含 OpenSpec 標記 | 移除標記區塊；若刪除後空檔則刪除檔案 |
| 舊斜線指令資料夾 | 目錄存在於 `.<tool>/commands/openspec/` | 刪除整個資料夾 |
| `openspec/AGENTS.md` | 檔案存在於 `openspec/AGENTS.md` | 刪除檔案 |
| `openspec/project.md` | 檔案存在於 `openspec/project.md` | **保留**，僅顯示遷移提示 |
| 根目錄 `AGENTS.md` | 檔案存在於 `AGENTS.md` 且包含 OpenSpec 標記 | 移除標記區塊；若刪除後空檔則刪除檔案 |

### 將移除的程式碼

- `src/core/configurators/` 整個目錄（包含 ToolRegistry、所有配置檔生成器）
- `src/core/configurators/slash/` 整個目錄（包含 SlashCommandRegistry 與舊指令生成器）
- `src/core/templates/slash-command-templates.ts`（舊 `/openspec:*` 內容）
- `src/core/templates/claude-template.ts`
- `src/core/templates/cline-template.ts`
- `src/core/templates/costrict-template.ts`
- `src/core/templates/agents-template.ts`
- `src/core/templates/agents-root-stub.ts`
- `src/core/templates/project-template.ts`
- `src/commands/experimental/` 整個目錄（併入 init）
- 相關測試檔案

### 將整合進 init 的程式碼

- 動畫歡迎畫面（`src/ui/welcome-screen.ts`），保留並於 init 呼叫
- 可搜尋多選清單（`src/prompts/searchable-multi-select.ts`），保留並於 init 呼叫
- 技能模板（`src/core/templates/skill-templates.ts`），保留
- 指令生成（`src/core/command-generation/`），保留
- 工具狀態偵測（從 `experimental/setup.ts` 移至 init）

## 未決議題

1. **`openspec update` 要怎麼處理？** – 已解決

   **現行行為**：更新 `openspec/AGENTS.md`，配置檔（如 `CLAUDE.md` 等）使用 `ToolRegistry`，與舊斜線指令 (`/openspec:*`) 使用 `SlashCommandRegistry`。

   **新行為**：
   - 偵測哪些工具已安裝技能（檢查 `.claude/skills/openspec-*/` 等目錄）
   - 為已安裝工具重新產生所有 9 個技能檔案，使用 `skill-templates.ts`
   - 重新產生所有 9 個 opsx 指令檔案，使用 `command-generation/` 轉換器
   - 移除 `ToolRegistry`、`SlashCommandRegistry`、`agentsTemplate` 的匯入
   - 輸出訊息改為反映技能與指令更新

   **核心原則**：與現有更新相同－只刷新現有工具，不新增新工具。

2. **要保留 `openspec schemas` 與其他 experimental 子指令嗎？** – 已解決

   **決定**：保留它們，且移除所有子指令的「[Experimental]」標籤（含 status、instructions、schemas 等），詳見任務 4.3。