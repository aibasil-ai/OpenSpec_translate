## 內容背景

`artifact-experimental-setup` 指令會為 AI 編碼助手產生技能檔案與 opsx 指令。目前它將路徑硬編碼為 `.claude/skills` 與 `.claude/commands/opsx`。

現有 `config.ts` 中的 `AI_TOOLS` 陣列列了 22 個 AI 工具，但缺少路徑相關資訊。已有的 `SlashCommandConfigurator` 系統用於舊的工作流程指令，但它與舊有的 3 個指令（proposal、apply、archive）緊密耦合，難以擴展到 9 個 opsx 指令。

每個 AI 工具的特色有：
- 不同的技能目錄慣例（例如 `.claude/skills/`、`.cursor/skills/` 等）
- 不同的指令檔案路徑（如 `.claude/commands/opsx/`、`.cursor/commands/` 等）
- 不同的前置章格式（YAML 關鍵字與結構依工具而異）

## 目標／非目標

**目標：**
- 支援任何符合 Agent Skills 規格的 AI 工具技能產生
- 支援工具特定格式的指令產生，透過適配器（adapter）
- 強制必須明確指定工具，無預設
- 建立通用且可擴充的指令產生系統

**非目標：**
- 除 Codex 外，不執行全域路徑安裝（Codex adapter 目前用絕對路徑）
- 一次指令產生多工具（未來功能）
- 與現有 SlashCommandConfigurator 統一（目前分開）

## 決策

### 1. 新增 `skillsDir` 屬性至 `AIToolOption` 介面

**決策**：於既有介面新增單一 `skillsDir` 欄位。不新增 `commandsDir` 或 `globalSkillsDir`。

```typescript
interface AIToolOption {
  name: string;
  value: string;
  available: boolean;
  successLabel?: string;
  skillsDir?: string;  // 例如 '.claude' - /skills 為 Agent Skills 規範的固定後綴
}
```

**理由**：
- 技能目錄遵照 Agent Skills 規範：`<工具目錄>/skills/`，後綴固定
- 指令需不同工具格式，由適配器處理，不是單純路徑問題
- 全域路徑支援由 Codex adapter 回傳絕對路徑 (通常透過 os.homedir())

### 2. 使用策略／適配器模式產生指令

**決策**：建立通用的指令產生機制，具工具專屬適配器。

```text
┌─────────────────────────────────────────────────────────────────┐
│                      CommandContent                              │
│  (工具無關：id, name, description, category, tags, body)        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   generateCommand(content, adapter)              │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │  Claude  │   │  Cursor  │   │ Windsurf │
        │ Adapter  │   │ Adapter  │   │ Adapter  │
        └──────────┘   └──────────┘   └──────────┘
```

**介面：**

```typescript
// 與工具無關的指令資料
interface CommandContent {
  id: string;           // 如 'explore', 'new', 'apply'
  name: string;         // 如 'OpenSpec Explore'
  description: string;  // 如 'Enter explore mode...'
  category: string;     // 如 'OpenSpec'
  tags: string[];       // 如 ['openspec', 'explore']
  body: string;         // 指令內容說明
}

// 每個工具指令格式策略
interface ToolCommandAdapter {
  toolId: string;
  getFilePath(commandId: string): string;
  formatFile(content: CommandContent): string;
}
```

**理由**：
- 將「產生什麼」與「如何格式化」分離
- 各工具的前置章特殊需求封裝於適配器
- 實作適配器即可加入新工具，方便擴充
- 內容（body）一致分享給所有工具

**考慮過的替代方案**：
- 擴充現有 SlashCommandConfigurator  
  → 拒絕原因：緊密依賴舊有 3 指令，需大改

### 3. 適配器註冊中心模式

**決策**：創建 `CommandAdapterRegistry`，類似現有的 `SlashCommandRegistry`。

```typescript
class CommandAdapterRegistry {
  private static adapters: Map<string, ToolCommandAdapter> = new Map();

  static get(toolId: string): ToolCommandAdapter | undefined;
  static getAll(): ToolCommandAdapter[];
}
```

**理由**：
- 與現有程式碼庫風格一致
- 可透過工具 ID 快速查找適配器
- 登記集中管理

### 4. 強制指定工具旗標

**決策**：務必使用 `--tool` 參數，缺少時報錯。

**理由**：
- 明確指定避免預設假設
- 與本專案慣例一致，不含預設值
- 使用者必須有意識選擇目標工具

## 風險／取捨

**[風險] 適配器維護負擔**  
→ 每新增工具需實作適配器。降低負擔方式為簡單介面，大多數適配器約20行。

**[風險] 前置章格式變動**  
→ 工具格式可能調整。封裝在適配器內，維護與修改集中。

**[取捨] 兩套指令系統共存**  
→ 舊 SlashCommandConfigurator 與新 CommandAdapterRegistry 並存。暫時可接受，日後可考慮統一。

**[取捨] `skillsDir` 是選填**  
→ 沒有設定者會報錯。接受該情況，後續測試時逐步補足。

## 實作流程

1. 在 `AIToolOption` 新增 `skillsDir`，並為已知工具填入
2. 建立 `CommandContent` 與 `ToolCommandAdapter` 介面
3. 實作 Claude、Cursor、Windsurf 三個適配器（先從三個開始）
4. 建立 `CommandAdapterRegistry`
5. 建立 `generateCommand()` 函式
6. 修改 `artifact-experimental-setup` 指令採用新架構
7. 新增並驗證必填 `--tool` 旗標