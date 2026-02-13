# Shell 補全設計

## 概述

本設計提出以插件化架構打造 Shell 補全系統，著重乾淨且可維護的 TypeScript 編碼模式，具備可擴展性與可維護性。系統將 Shell 特定的生成邏輯、動態補全資料提供者與安裝自動化相互分離。

**範圍：** 本提案實作**僅限 Zsh 補全**（以 Oh My Zsh 優先支援）。架構設計考慮未來可擴充 bash、fish 及 PowerShell。

## 原生 Shell 補全行為

**設計理念：** 與每個 Shell 原生補全系統整合，而非嘗試客製化或統一行為。如此可確保用戶體驗熟悉且降低維護複雜度。

**注意：** 以下四種 Shell 行為皆有說明以作架構參考，但本提案**僅實作 Zsh**，bash、fish 與 PowerShell 為未來拓展指南。

### Bash 補全行為

**互動模式：**
- **單次 TAB：** 若只有唯一符合結果則完成，否則無反應
- **雙次 TAB：** 顯示所有可選補全列表
- **輸入更多字元 + TAB：** 縮小符合範圍並完成或顯示精煉清單

**OpenSpec 範例：**
```bash
# 安裝後： openspec completion install bash
openspec val<TAB>           # 補全成 "openspec validate"
openspec validate <TAB><TAB>  # 顯示：--all --changes --specs --strict --json [change-ids] [spec-ids]
openspec show add-<TAB><TAB>  # 顯示所有以 "add-" 開頭的變更
```

**實作：** 採用 bash-completion 套件框架，使用 `_init_completion`、`compgen` 及 `COMPREPLY` 陣列。

### Zsh 補全行為（含 Oh My Zsh）

**互動模式：**
- **單次 TAB：** 立即以互動選單呈現所有符合項
- **TAB / 方向鍵：** 瀏覽補全選項
- **Enter 鍵：** 選擇高亮項目
- **Ctrl+C / Esc：** 取消補全選單

**OpenSpec 範例：**
```zsh
# 安裝後： openspec completion install zsh
openspec val<TAB>    # 顯示包含 "validate" 與 "view" 的選單
openspec show <TAB>  # 顯示所有變更 ID 與規範 ID，並分類展示
```

**實作：** 使用 Zsh 補全系統，藉由 `_arguments`、`_describe` 與 `compadd` 內建指令。Oh My Zsh 還會自動呈現增強的選單樣式。

### Fish 補全行為

**互動模式：**
- **即時輸入建議：** 以灰色預測文字即時顯示
- **右箭頭 / Ctrl+F：** 接受建議
- **TAB：** 顯示多重補全時會彈出選單
- **再按 TAB：** 循環或導航選單
- **Enter：** 採納當前選擇

**OpenSpec 範例：**
```fish
# 安裝後：openspec completion install fish
openspec val       # 立即顯示灰色建議 "validate"
openspec show a    # 針對以 "a" 開頭的變更實時建議
openspec <TAB>     # 顯示所有命令與描述的分頁選單
```

**實作：** 使用 Fish 的宣告式 `complete -c` 語法，補全檔案自動載入於 `~/.config/fish/completions/`。

### PowerShell 補全行為

**互動模式：**
- **TAB：** 單一循環往前替換完成字串
- **Shift+TAB：** 循環往後
- **Ctrl+Space：** 顯示 IntelliSense 風格選單（PSReadLine v2.2+）
- **方向鍵：** 若顯示選單，可導航

**OpenSpec 範例：**
```powershell
# 安裝後：openspec completion install powershell
openspec val<TAB>       # 循環切換：validate → view → validate
openspec show <TAB>     # 逐個循環變更 ID
openspec <Ctrl+Space>   # 顯示包含所有命令的 IntelliSense 選單
```

**實作：** 使用 `Register-ArgumentCompleter` 並回傳 `[System.Management.Automation.CompletionResult]` 物件。

### 比較表

| Shell       | 觸發方式      | 顯示方式          | 導航            | 選取          |
|-------------|---------------|-------------------|-----------------|---------------|
| Bash        | TAB TAB       | 列表（只列印一次） | 輸入更多+TAB    | 自動完成      |
| Zsh         | TAB           | 互動選單          | TAB / 方向鍵    | Enter         |
| Fish        | TAB / 即時    | 即時建議 + 選單   | TAB / 方向鍵    | Enter / 右鍵  |
| PowerShell  | TAB           | 行內循環替換      | TAB / Shift+TAB | 停止循環      |

**關鍵洞察：** 每種 Shell 補全 UX 反映其設計哲學，我們尊重這些原生慣例，不強求統一。

## 架構原則

### 1. 插件化產生器系統

各 Shell 補全語法與慣例不同。與其寫單一巨型產生器並大量分支，不如採用插件化模式，令每種 Shell 實現統一介面：

```typescript
interface CompletionGenerator {
  generate(): string;
  getInstallPath(): string;
  getConfigFile(): string;
}
```

**優點：**
- 新 Shell 可新增插件，無須更動既有產生器
- Shell 特定邏輯明確分離且易測試
- TypeScript 型別檢查保證介面實作完整
- 易於維護、理解（符合單一職責原則）

**實現類別舉例：**
- `ZshCompletionGenerator` - 利用 Zsh `_arguments` 與 `_describe` 功能
- `BashCompletionGenerator` - 使用 `_init_completion` 與 `compgen`
- `FishCompletionGenerator` - 採用 `complete -c` 宣告式語法
- `PowerShellCompletionGenerator` - 使用 `Register-ArgumentCompleter`

### 2. 集中指令註冊表

補全必須與 CLI 指令同步。避免重複定義與同步問題，維護單一指令資料源：

```typescript
type CommandDefinition = {
  name: string;
  description: string;
  flags: FlagDefinition[];
  acceptsChangeId: boolean;
  acceptsSpecId: boolean;
  subcommands?: CommandDefinition[];
};

const COMMAND_REGISTRY: CommandDefinition[] = [
  {
    name: 'init',
    description: '初始化 OpenSpec 至專案',
    flags: [
      { name: '--tools', description: '非互動式配置 AI 工具', hasValue: true }
    ],
    acceptsChangeId: false,
    acceptsSpecId: false
  },
  // ... 其他命令
];
```

**優點：**
- 所有產生器共用相同指令定義
- 新增命令自動推展至所有 Shell 補全
- Flag 差異只需維護一處
- 型別安全防止錯字或遺漏欄位
- 易於測試（可模擬註冊表）

**TypeScript 用法提案：**
- 使用 `const` 斷言確保不可變
- 利用判別聯合型別區分命令類型
- `satisfies` 操作子驗證資料結構

### 3. 動態補全提供者

變更與規範 ID 具專案依賴且運行時才會發現，使用專門提供者封裝：

```typescript
class CompletionProvider {
  private changeCache: { ids: string[]; timestamp: number } | null = null;
  private specCache: { ids: string[]; timestamp: number } | null = null;
  private readonly CACHE_TTL_MS = 2000;

  async getChangeIds(): Promise<string[]> {
    if (this.changeCache && Date.now() - this.changeCache.timestamp < this.CACHE_TTL_MS) {
      return this.changeCache.ids;
    }

    const ids = await discoverActiveChangeIds();
    this.changeCache = { ids, timestamp: Date.now() };
    return ids;
  }

  async getSpecIds(): Promise<string[]> {
    // 類似快取邏輯
  }

  isOpenSpecProject(): boolean {
    // 檢查 openspec/ 目錄存在性
  }
}
```

**優點：**
- 快取減少快速補全時的檔案系統負擔
- 封裝專案檢測邏輯
- 易測試（可模擬檔案系統）
- 多產生器間共用

**設計考量：**
- 2 秒快取週期，在效能與即時性間取得平衡
- 進程內快取避免跨次執行緒殘留
- 非 OpenSpec 專案時優雅降階

### 4. 分離安裝邏輯

安裝過程牽涉對 Shell 設定檔改寫，與產生器行為不同，分離該邏輯：

```typescript
interface CompletionInstaller {
  install(): Promise<InstallResult>;
  uninstall(): Promise<UninstallResult>;
  isInstalled(): Promise<boolean>;
}
```

**Shell 特定安裝程式：**
- `ZshInstaller` - 對應 Oh My Zsh（客製化路徑）和標準 Zsh（fpath）
- `BashInstaller` - 偵測完成資料夾並修改 `.bashrc`
- `FishInstaller` - 寫入 `~/.config/fish/completions/`（自動載入）
- `PowerShellInstaller` - 附加至 PowerShell profile

**優點：**
- 安裝邏輯不污染產生器程式碼
- 可獨立測試安裝流程
- 可應付特殊狀況（目錄不存在、權限不足、重複安裝）

### 5. 型別安全 Shell 偵測

採用 TypeScript 字面型別與型別守衛進行 Shell 偵測：

```typescript
type SupportedShell = 'bash' | 'zsh' | 'fish' | 'powershell';

function detectShell(): SupportedShell {
  const shellPath = process.env.SHELL || '';
  const shellName = path.basename(shellPath).toLowerCase();

  // PowerShell 名稱標準化
  if (shellName === 'pwsh' || shellName === 'powershell') {
    return 'powershell';
  }

  const supported: SupportedShell[] = ['bash', 'zsh', 'fish', 'powershell'];
  if (supported.includes(shellName as SupportedShell)) {
    return shellName as SupportedShell;
  }

  throw new Error(`Shell '${shellName}' 不支援。支援列表：${supported.join(', ')}`);
}
```

**優點：**
- 編譯時可檢查錯誤 Shell 名稱
- 容易擴充新 Shell（加入聯合型別即可）
- switch 語法自動 Exhaustiveness 檢查
- 不支援時給出清楚錯誤訊息

### 6. 工廠函式實例化

使用工廠函式根據 Shell 類型回傳對應產生器/安裝器：

```typescript
function createGenerator(shell: SupportedShell, provider: CompletionProvider): CompletionGenerator {
  switch (shell) {
    case 'bash': return new BashCompletionGenerator(COMMAND_REGISTRY, provider);
    case 'zsh': return new ZshCompletionGenerator(COMMAND_REGISTRY, provider);
    case 'fish': return new FishCompletionGenerator(COMMAND_REGISTRY, provider);
    case 'powershell': return new PowerShellCompletionGenerator(COMMAND_REGISTRY, provider);
  }
}
```

**優點：**
- 單一統一實例化點
- TypeScript 可協助完整性檢查
- 易於注入相依，如 registry 與 provider

## 命令結構

**本提案（只限 Zsh）：**
```
openspec completion
├── zsh               # 產生 Zsh 補全腳本
├── install [shell]   # 安裝 Zsh 補全（自動偵測或明確指定 zsh）
└── uninstall [shell] # 移除 Zsh 補全（自動偵測或明確指定 zsh）
```

**未來擴充：**
```
openspec completion
├── bash              # 產生 Bash 補全（未來）
├── zsh               # 產生 Zsh 補全（本提案）
├── fish              # 產生 Fish 補全（未來）
├── powershell        # 產生 PowerShell 補全（未來）
├── install [shell]   # 安裝任何補全（自動偵測或明確指定）
└── uninstall [shell] # 移除任何補全（自動偵測或明確指定）
```

## 檔案組織

**本提案（只限 Zsh）：**
```
src/
├── commands/
│   └── completion.ts              # CLI 指令註冊 (zsh, install, uninstall)
├── core/
│   └── completions/
│       ├── types.ts               # 介面：CompletionGenerator、CommandDefinition 等
│       ├── command-registry.ts    # OpenSpec 指令唯一資料源
│       ├── completion-provider.ts # 動態變更/規範 ID 發現與快取
│       ├── factory.ts             # Zsh 產生器/安裝器工廠函式
│       ├── generators/
│       │   └── zsh-generator.ts   # Zsh 補全腳本產生器
│       └── installers/
│           └── zsh-installer.ts   # Oh My Zsh & 標準 Zsh 安裝管理
└── utils/
    └── shell-detection.ts         # Shell 偵測函式（回傳 'zsh' 或拋錯）
```

**未來新增：**
- `generators/bash-generator.ts`, `fish-generator.ts`, `powershell-generator.ts`
- `installers/bash-installer.ts`, `fish-installer.ts`, `powershell-installer.ts`
- `shell-detection.ts` 支援更多 shell 類型

## Oh My Zsh 優先策略

Zsh 補全優先支援 Oh My Zsh 因：
1. **普及性：** Oh My Zsh 為最盛行的 Zsh 配置框架
2. **慣例：** 有標準補全路徑 (`~/.oh-my-zsh/custom/completions/`)
3. **偵測：** 藉由 `$ZSH` 環境變數容易判斷
4. **備援：** 標準 Zsh 支援可作為 Oh My Zsh 不在時的 fallback

**安裝邏輯：**
```typescript
if (isOhMyZshInstalled()) {
  // 安裝至 ~/.oh-my-zsh/custom/completions/_openspec
  // Oh My Zsh 自動載入
} else {
  // 安裝至 ~/.zsh/completions/_openspec
  // 更新 ~/.zshrc，加入 fpath 與 compinit（如有需要）
}
```

## 快取策略

動態補全結果快取 2 秒，以兼顧即時性與效能：

**為何 2 秒？**
- 常見補全連打時間通常 < 2 秒
- 防止快速切換時重複訪問檔案系統
- 2 秒視作接近「即時」的延遲更新
- 無需複雜失效策略，依執行緒自動過期

**實作範例：**
```typescript
private changeCache: { ids: string[]; timestamp: number } | null = null;
private readonly CACHE_TTL_MS = 2000;

if (this.changeCache && Date.now() - this.changeCache.timestamp < this.CACHE_TTL_MS) {
  return this.changeCache.ids; // 使用快取結果
}
// 否則重新查詢並更新快取
```

## 錯誤處理理念

補全應盡量優雅降階，避免阻塞主要流程：

1. **不支援的 shell** — 顯示明確錯誤並列出支援列表
2. **非 OpenSpec 專案** — 不提供動態補全，只顯示靜態命令
3. **權限錯誤** — 提示可用其他安裝方式
4. **遺失設定資料夾** — 自動建立並通知用戶
5. **已安裝** — 提供重新安裝、更新選項
6. **未安裝（卸載時）** — 友善退出並提供資訊訊息

## 測試策略

各組件均可獨立測試：

1. **單元測試**
   - 使用模擬 `$SHELL` 環境變數測試 Shell 偵測
   - 驗證產生器輸出符合預期（例如正則比對）
   - 測試 CompletionProvider 的快取行為
   - 驗證命令註冊表結構與完整性

2. **整合測試**
   - 安裝到臨時目錄測試安裝流程
   - 測試配置檔改寫行為
   - 端到端命令流測試（生成 → 安裝 → 確認）

3. **手動測試**
   - 實際 Shell 環境中測試 (Oh My Zsh、Bash、Fish、PowerShell)
   - 在 OpenSpec 專案中測試 Tab 補全行為
   - 動態變更及規範 ID 建議測試
   - 安裝與卸載流程體驗

## TypeScript 實用模式

### 1. 用 Const 斷言建構不可變資料

```typescript
const COMMAND_REGISTRY = [
  { name: 'init', ... },
  { name: 'list', ... }
] as const;
```

### 2. 判別聯合型別定義指令類型

```typescript
type Command =
  | { type: 'simple'; name: string }
  | { type: 'with-subcommands'; name: string; subcommands: Command[] };
```

### 3. 模板字面類型表示字串

```typescript
type ShellConfigFile = `~/.${SupportedShell}rc` | `~/.${SupportedShell}_profile`;
```

### 4. satisfies 操作子進行型別驗證

```typescript
const config = {
  shell: 'zsh',
  path: '~/.zshrc'
} satisfies ShellConfig;
```

### 5. 可選鏈與空值合併運算子

```typescript
const path = process.env.ZSH ?? `${os.homedir()}/.oh-my-zsh`;
```

### 6. Async/Await 配合 Promise.all 併行

```typescript
const [changes, specs] = await Promise.all([
  provider.getChangeIds(),
  provider.getSpecIds()
]);
```

## 擴充性考量

### 新增 Shell 流程

1. 將新 Shell 新增至 `SupportedShell` 聯合型別
2. 編寫實作 `CompletionGenerator` 的產生器類別
3. 編寫實作 `CompletionInstaller` 的安裝器類別
4. 更新工廠函式 switch 分支
5. 在 CLI 註冊新命令
6. 撰寫測試

**TypeScript 強制檢查 switch 完整性。**

### 新增命令流程

1. 將指令加入 `COMMAND_REGISTRY` 並補足元資料
2. 所有產生器自動包含新增命令
3. 更新測試確保命令正確展現

### 改變補全行為

動態補全邏輯集結於 `CompletionProvider`，可輕鬆修改而不需 touch shell 特定程式。

## 抉擇與決策

### 抉擇：分離產生器 vs 模板引擎

**選擇：** 分離 Shell 專屬產生器類別

**備選：** 用模板引擎生成 Shell 指令碼

**原因：**
- Shell 補全語法本質差異大，非僅文字替換
- 類別較模板更具型別安全
- 複雜邏輯（快取、動態補全）難以用模板封裝
- 嚴謹且易除錯的類別結構

### 抉擇：快取週期 2 秒

**選擇：** 2 秒快取

**備選：** 無快取（效能差）、較長快取（資訊過時）、持久快取（複雜）

**理由：**
- 平衡效能與即時性
- 符合使用者操作習慣
- 實作簡單無複雜失效策略
- 程序結束自動釋放快取資訊

### 抉擇：Oh My Zsh 偵測

**選擇：** 優先偵測 `$ZSH` 環境變數，然後再檢查 `~/.oh-my-zsh/` 目錄

**理由：**
- `$ZSH` 由 Oh My Zsh 初始化腳本設定，可靠
- 目錄檢查為非互動式環境退路
- 標準 Zsh 做最終 fallback

### 抉擇：安裝自動化 vs 手動說明

**選擇：** 透過 install/uninstall 命令自動安裝卸載

**備選：** 僅產生腳本，交由用戶自行手動安裝

**理由：**
- 用戶體驗提升（單一命令搞定）
- 降低手動配置錯誤機率
- 適合現代 CLI 使用習慣
- 仍可用產生腳本輸出作為手動模式

## 未來增強

1. **語境旗標補全** — 依目前命令提供有效旗標建議
2. **模糊匹配** — 支援部分字串匹配變更／規範 ID
3. **豐富描述** — 在建議中附加「原因」說明（依 Shell 而定）
4. **補全統計** — 蒐集補全使用資料作分析
5. **自訂補全鉤子** — 允許專案擴充補全邏輯
6. **MCP 整合** — 透過 Model Context Protocol 提供補全

## 參考資料

- [Bash Programmable Completion](https://www.gnu.org/software/bash/manual/html_node/Programmable-Completion.html)
- [Zsh Completion System](https://zsh.sourceforge.io/Doc/Release/Completion-System.html)
- [Fish Completions](https://fishshell.com/docs/current/completions.html)
- [PowerShell Argument Completers](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/register-argumentcompleter)
- [Oh My Zsh Custom Completions](https://github.com/ohmyzsh/ohmyzsh/wiki/Customization#adding-custom-completions)