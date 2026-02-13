# cli-completion 規格說明

## 目的  
為 OpenSpec CLI 提供 shell 補全腳本，支援多種 shell 透過按 Tab 進行指令、參數旗標及動態值（如變更 ID、規格 ID）補全。支援 Zsh、Bash、Fish 與 PowerShell。

## 需求
### 需求：原生 Shell 行為整合

補全系統必須尊重並整合各支援 shell 之原生補全模式及使用者交互模型。

#### 情境：Zsh 原生補全

- **當** 產生 Zsh 補全腳本時
- **應** 使用 Zsh 補全系統的 `_arguments`、`_describe` 及 `compadd`
- **且** 補全應在單次 TAB 觸發（標準 Zsh 行為）
- **且** 以互動選單呈現，使用者可用 TAB 或方向鍵選擇
- **且** 自動支援 Oh My Zsh 的增強式選單樣式

#### 情境：Bash 原生補全

- **當** 產生 Bash 補全腳本時
- **應** 使用 Bash 內建 `complete` 及 `COMPREPLY` 陣列
- **且** 補全應在雙次 TAB 觸發（標準 Bash 行為）
- **且** 以以空格分隔列表或欄位格式顯示
- **且** 支援 bash-completion v1 與 v2 兩種模式

#### 情境：Fish 原生補全

- **當** 產生 Fish 補全腳本時
- **應** 使用 Fish 的 `complete` 指令搭配判斷條件
- **且** 補全應在單次 TAB 觸發並具有自動建議預覽
- **且** 以 Fish 原生著色與說明對齊方式呈現
- **且** 自動使用 Fish 內建快取機制

#### 情境：PowerShell 原生補全

- **當** 產生 PowerShell 補全腳本時
- **應** 使用 `Register-ArgumentCompleter` 搭配 scriptblock
- **且** 補全應在單次 TAB 並支援循環選項
- **且** 以 PowerShell 原生補全介面呈現
- **且** 支援 Windows PowerShell 5.1 與 PowerShell Core 7+ 版本

#### 情境：無自訂使用者體驗模式

- **當** 實現任何 shell 的補全時
- **不得** 自訂補全觸發行為
- **且不得** 覆寫 shell 特定導覽操作
- **且** 確保補全對該 shell 的資深使用者來說自然原生

### 需求：指令結構

補全指令必須採用子指令模式以產生及管理補全腳本。

#### 情境：可用子指令

- **當** 使用者執行 `openspec completion --help`
- **應** 列出可用子指令：
  - `generate [shell]` - 為指定 shell 產生補全腳本（輸出至標準輸出）
  - `install [shell]` - 安裝 Zsh 補全（自動判斷或需明確指定 shell）
  - `uninstall [shell]` - 移除 Zsh 補全（自動判斷或需明確指定 shell）

### 需求：Shell 偵測

補全系統必須自動偵測使用者當前 shell 環境。

#### 情境：從環境偵測 Zsh

- **當** 未明確指定 shell
- **應** 讀取 `$SHELL` 環境變數
- **並** 從路徑擷取 shell 名稱（例如 `/bin/zsh` → `zsh`）
- **並** 驗證 shell 是否為 `zsh`、`bash`、`fish` 或 `powershell`
- **否則** 拋出錯誤

#### 情境：從環境偵測 Bash

- **當** `$SHELL` 路徑包含 `bash`
- **應** 判定為 `bash` 補全
- **並** 進行 bash 補全相關邏輯

#### 情境：從環境偵測 Fish

- **當** `$SHELL` 路徑包含 `fish`
- **應** 判定為 `fish` 補全
- **並** 進行 fish 補全相關邏輯

#### 情境：從環境偵測 PowerShell

- **當** 存在 `$PSModulePath` 環境變數
- **應** 判定為 `powershell` 補全
- **並** 進行 PowerShell 補全相關邏輯

#### 情境：偵測不支援的 shell

- **當** shell 路徑為不支援的 shell
- **應** 拋出錯誤訊息：`"Shell '<name>' is not supported. Supported shells: zsh, bash, fish, powershell"`

### 需求：補全產生

補全指令必須能隨需為所有支援Shell產生補全腳本。

#### 情境：產生 Zsh 補全

- **當** 使用者執行 `openspec completion generate zsh`
- **應** 輸出完整 Zsh 補全腳本至標準輸出
- **且** 包含所有指令（init、list、show、validate、archive、view、update、change、spec、completion）補全
- **且** 包含所有指令特定旗標與選項
- **且** 使用 Zsh 內建 `_arguments` 與 `_describe`
- **且** 支援變更與規格 ID 的動態補全

#### 情境：產生 Bash 補全

- **當** 使用者執行 `openspec completion generate bash`
- **應** 輸出完整 Bash 補全腳本至標準輸出
- **且** 包含所有指令與子指令補全
- **且** 使用 `complete -F` 搭配自訂補全函數
- **且** 向 `COMPREPLY` 填入適當建議
- **且** 支援以 `openspec __complete` 動態補全變更與規格 ID

#### 情境：產生 Fish 補全

- **當** 使用者執行 `openspec completion generate fish`
- **應** 輸出完整 Fish 補全腳本至標準輸出
- **且** 使用 `complete -c openspec` 搭配條件判斷
- **且** 包含指令特定補全與 `--condition` 判斷式
- **且** 支援以 `openspec __complete` 動態補全變更與規格 ID
- **且** 每個補全選項均含說明文字

#### 情境：產生 PowerShell 補全

- **當** 使用者執行 `openspec completion generate powershell`
- **應** 輸出完整 PowerShell 補全腳本至標準輸出
- **且** 使用 `Register-ArgumentCompleter -CommandName openspec`
- **且** 實作負責處理指令上下文的 scriptblock
- **且** 支援以 `openspec __complete` 動態補全變更與規格 ID
- **且** 回傳 `[System.Management.Automation.CompletionResult]` 物件

### 需求：動態補全

補全系統必須提供上下文關聯的動態補全，補全專案特定值。

#### 情境：變更 ID 補全

- **當** 補全接受變更名稱的指令參數（show、validate、archive）
- **應** 從 `openspec/changes/` 目錄發掘活躍變更
- **並** 排除已存檔變更於 `openspec/changes/archive/`
- **並** 回傳變更 ID 作為建議
- **且** 僅在 OpenSpec 啟用專案目錄中提供建議

#### 情境：規格 ID 補全

- **當** 補全接受規格名稱指令參數（show、validate）
- **應** 從 `openspec/specs/` 目錄發掘規格
- **並** 回傳規格 ID 作為建議
- **且** 僅在 OpenSpec 啟用專案目錄中提供建議

#### 情境：補全快取

- **當** 請求動態補全時
- **應** 快取已發掘之變更與規格 ID 2 秒
- **且** 在快取期限內重複利用快取值
- **且** 快取逾期後自動重新整理

#### 情境：專案偵測

- **當** 使用者於非 OpenSpec 專案目錄請求補全
- **應** 跳過動態補全變更與規格 ID
- **且** 僅建議靜態指令與旗標

### 需求：安裝自動化

補全指令必須能自動在所有支援 shell 的設定檔中安裝補全腳本。

#### 情境：安裝於 Oh My Zsh

- **當** 使用者執行 `openspec completion install zsh`
- **應** 偵測是否安裝 Oh My Zsh（檢查 `$ZSH` 或 `~/.oh-my-zsh/`）
- **並** 建立 `~/.oh-my-zsh/custom/completions/` 目錄（如不存在）
- **且** 寫入補全腳本至 `~/.oh-my-zsh/custom/completions/_openspec`
- **且** 確認 `~/.oh-my-zsh/custom/completions` 已列入 `$fpath`，必要時修改 `~/.zshrc`
- **且** 顯示成功訊息及提示執行 `exec zsh` 或重啟終端

#### 情境：安裝於標準 Zsh

- **當** 使用者執行 `openspec completion install zsh` 且未偵測 Oh My Zsh
- **應** 建立 `~/.zsh/completions/` 目錄（如不存在）
- **且** 寫入補全腳本至 `~/.zsh/completions/_openspec`
- **且** 在 `~/.zshrc` 中加入 `fpath=(~/.zsh/completions $fpath)`（若尚未）
- **且** 在 `~/.zshrc` 加入 `autoload -Uz compinit && compinit`（若尚未）
- **且** 顯示成功訊息及提示執行 `exec zsh` 或重啟終端

#### 情境：安裝於 Bash 搭配 bash-completion

- **當** 使用者執行 `openspec completion install bash`
- **應** 偵測 bash-completion 是否安裝（檢查 `/usr/share/bash-completion` 或 `/etc/bash_completion.d`）
- **且** 若存在，寫入補全檔至 `/etc/bash_completion.d/openspec`（需 sudo）或 `~/.local/share/bash-completion/completions/openspec`
- **且** 若不存在，寫入 `~/.bash_completion.d/openspec` 並加入來源 `.bashrc`
- **且** 於 `.bashrc` 使用標記化方式加入來源行（必要時）
- **且** 顯示成功訊息及提示執行 `exec bash` 或重啟終端

#### 情境：安裝於 Fish

- **當** 使用者執行 `openspec completion install fish`
- **應** 建立 `~/.config/fish/completions/` 目錄（如不存在）
- **且** 寫入補全腳本至 `~/.config/fish/completions/openspec.fish`
- **且** Fish 會自動讀取該目錄補全（無須修改設定檔）
- **且** 顯示成功訊息並提示補全可立即使用

#### 情境：安裝於 PowerShell

- **當** 使用者執行 `openspec completion install powershell`
- **應** 透過 `$PROFILE` 或預設路徑偵測 PowerShell 配置檔位置
- **並** 建立配置檔目錄（如不存在）
- **且** 使用標記化機制新增補全腳本載入至 profile
- **且** 寫入補全腳本至 PowerShell 模組目錄或同目錄
- **且** 顯示成功訊息及提示重啟 PowerShell 或執行 `. $PROFILE`

#### 情境：安裝時自動偵測 shell

- **當** 使用者執行 `openspec completion install` 未指定 shell
- **應** 自動偵測當前 shell（zsh、bash、fish、powershell）
- **且** 安裝該 shell 補全
- **且** 顯示偵測到的 shell 名稱

#### 情境：已安裝情況

- **當** 目標 shell 補全已存在
- **應** 顯示已安裝訊息
- **且** 提供重新安裝（覆寫）選項
- **且** 以狀態碼 0 結束

### 需求：解除安裝

補全指令必須能移除所有支援 shell 的補全腳本及設定。

#### 情境：解除安裝 Zsh 補全

- **當** 使用者執行 `openspec completion uninstall zsh`
- **應** 執行前詢問確認（除非有 `--yes` 旗標）
- **且** 使用者拒絕時取消解除安裝並顯示「Uninstall cancelled.」
- **且** 若確認，刪除 `~/.oh-my-zsh/custom/completions/_openspec`（若偵測到 Oh My Zsh）
- **且** 刪除 `~/.zsh/completions/_openspec`（若為標準 Zsh 設置）
- **且** 使用標記機制移除 `~/.zshrc` 中 fpath 相關修改
- **且** 顯示成功訊息

#### 情境：解除安裝 Bash 補全

- **當** 使用者執行 `openspec completion uninstall bash`
- **應** 詢問確認（除非有 `--yes`）
- **且** 確認後，刪除安裝於 bash-completion 目錄或 `~/.bash_completion.d/` 的補全檔
- **且** 移除 `.bashrc` 內標記化的來源行
- **且** 顯示成功訊息

#### 情境：解除安裝 Fish 補全

- **當** 使用者執行 `openspec completion uninstall fish`
- **應** 詢問確認（除非有 `--yes`）
- **且** 確認後，刪除 `~/.config/fish/completions/openspec.fish`
- **且** 顯示成功訊息（無需修改其它設定）

#### 情境：解除安裝 PowerShell 補全

- **當** 使用者執行 `openspec completion uninstall powershell`
- **應** 詢問確認（除非有 `--yes`）
- **且** 確認後，從 PowerShell 配置檔移除補全載入標記
- **且** 刪除補全腳本
- **且** 顯示成功訊息

#### 情境：解除安裝時自動偵測 shell

- **當** 使用者執行 `openspec completion uninstall` 未指定 shell
- **應** 自動偵測當前 shell 並執行解除安裝

#### 情境：未安裝時解除安裝

- **當** 嘗試解除安裝未安裝的補全
- **應** 顯示錯誤訊息指出補全未安裝
- **且** 以狀態碼 1 結束

### 需求：架構模式

補全實作必須遵循乾淨架構原則，以 TypeScript 最佳實踐設計，並透過外掛式架構支援多 shell。

#### 情境：專屬 shell 的產生器

- **當** 實作補全產生器
- **應** 為每一 shell 建立產生器類別：`ZshGenerator`、`BashGenerator`、`FishGenerator`、`PowerShellGenerator`
- **且** 實作共通介面 `CompletionGenerator`，包含方法：  
  - `generate(commands: CommandDefinition[]): string` - 回傳完整 shell 補全腳本
- **且** 每個產生器負責 shell 特定語法、轉義與模式
- **且** 所有產生器皆使用相同的 `CommandDefinition[]` 指令註冊表

#### 情境：專屬 shell 的安裝器

- **當** 實作補全安裝器
- **應** 為每一 shell 建立安裝器類別：`ZshInstaller`、`BashInstaller`、`FishInstaller`、`PowerShellInstaller`
- **且** 實作共通介面 `CompletionInstaller`，方法包含：  
  - `install(script: string): Promise<InstallationResult>` - 安裝補全腳本  
  - `uninstall(): Promise<{ success: boolean; message: string }>` - 移除補全
- **且** 每個安裝器處理 shell 專屬路徑、設定檔與安裝流程

#### 情境：使用工廠模式選擇 shell

- **當** 選擇 shell 專屬實作時
- **應** 使用 `CompletionFactory` 類別，提供靜態方法：  
  - `createGenerator(shell: SupportedShell): CompletionGenerator`  
  - `createInstaller(shell: SupportedShell): CompletionInstaller`
- **且** 工廠內使用 switch 語句，並由 TypeScript 完整性檢查
- **且** 新增 shell 須更新 `SupportedShell` 類型與工廠對應分支

#### 情境：動態補全提供者

- **當** 實作動態補全
- **應** 建立 `CompletionProvider` 類別，封裝專案根目錄偵測邏輯
- **且** 提供方法：  
  - `getChangeIds(): Promise<string[]>` - 發掘活躍變更 ID  
  - `getSpecIds(): Promise<string[]>` - 發掘規格 ID  
  - `isOpenSpecProject(): boolean` - 判斷當前目錄是否 OpenSpec 專案
- **且** 於類別屬性實作 2 秒 TTL 快取機制

#### 情境：指令註冊表

- **當** 定義可補全指令
- **應** 建立統一 `CommandDefinition` 型態，其中包含欄位：  
  - `name: string` - 指令名稱  
  - `description: string` - 說明文字  
  - `flags: FlagDefinition[]` - 可用旗標  
  - `acceptsPositional: boolean` - 是否接受位置參數  
  - `positionalType: string` - 位置參數類型（change-id、spec-id、path、shell）  
  - `subcommands?: CommandDefinition[]` - 子指令陣列（可選）
- **且** 以 `COMMAND_REGISTRY` 常數輸出所有指令定義
- **且** 所有產生器皆使用此註冊表以保障跨 shell 一致性

#### 情境：類型安全的 shell 偵測

- **當** 實作 shell 偵測
- **應** 定義 `SupportedShell` 作為字面量型別：`'zsh' | 'bash' | 'fish' | 'powershell'`
- **且** 實作 `detectShell()` 函式於 `src/utils/shell-detection.ts`
- **且** 回傳偵測到的 shell 或於不支援時拋錯，附支援 shell 列表

### 需求：錯誤處理

補全指令必須對常見錯誤提供明確錯誤訊息。

#### 情境：不支援的 shell

- **當** 用戶請求支援外 shell（如 ksh、csh、tcsh）
- **應** 顯示錯誤訊息：  
  `"Shell '<name>' is not supported yet. Currently supported: zsh, bash, fish, powershell"`
- **且** 以狀態碼 1 結束

#### 情境：安裝權限錯誤

- **當** 安裝因文件權限問題失敗
- **應** 顯示權限錯誤的明確訊息
- **且** 建議用戶使用適當權限或替代安裝方式
- **且** 以狀態碼 1 結束

#### 情境：缺少 shell 設定目錄

- **當** 預期的 shell 設定目錄不存在
- **應** 自動建立目錄（並通知用戶）
- **且** 繼續安裝流程

#### 情境：無法偵測 shell

- **當** `openspec completion install` 無法偵測當前 shell
- **應** 顯示錯誤訊息：  
  `"Could not auto-detect shell. Please specify shell explicitly."`
- **且** 顯示使用提示：  
  `"Usage: openspec completion <operation> [shell]"`
- **且** 以狀態碼 1 結束

### 需求：輸出格式

補全指令必須提供機器可解析與使用者可讀的輸出。

#### 情境：腳本產生輸出

- **當** 產生補全腳本輸出至標準輸出
- **應** 僅輸出補全腳本內容，無多餘訊息
- **且** 允許重定向為檔案，例如：  
  `openspec completion generate zsh > /path/to/_openspec`

#### 情境：安裝成功輸出

- **當** 安裝成功完成
- **應** 以格式化的成功訊息顯示：
  - 打勾符號指示
  - 安裝路徑位置
  - 後續步驟（重載 shell 指令）
- **且** 若終端支援顏色，則使用色彩（除非有 `--no-color`）

#### 情境：詳細安裝輸出

- **當** 使用者於安裝時給予 `--verbose` 參數
- **應** 顯示詳細步驟資訊：
  - 偵測到的 shell
  - 目標檔案路徑
  - 設定修改內容
  - 檔案建立狀態

### 需求：測試支援

補全實作必須可進行單元與整合測試，涵蓋所有支援 shell。

#### 情境：模擬 shell 環境

- **當** 編寫 shell 偵測測試
- **應** 可覆蓋環境變數 `$SHELL` 與 `$PSModulePath`
- **且** 使用依賴注入以模擬檔案系統操作
- **且** 驗證四個 shell 独立偵測行為

#### 情境：產生器輸出驗證

- **當** 測試補全產生器
- **應** 為每個 shell 產生器建立測試套件（zsh、bash、fish、powershell）
- **且** 驗證產出的腳本含有該 shell 預期語法與模式
- **且** 驗證指令註冊表被正確使用
- **且** 確認含有動態補全占位符
- **且** 驗證 shell 專屬語法與轉義

#### 情境：安裝器模擬測試

- **當** 測試安裝邏輯
- **應** 為每個 shell 安裝器建立測試套件
- **且** 使用臨時目錄模擬家目錄，避免修改真實設定
- **且** 驗證檔案建立
- **且** 分別驗證路徑解決邏輯
- **且** 使用檔案系統模擬避免副作用

#### 情境：跨 shell 一致性

- **當** 測試補全行為
- **應** 確保所有 shell 支援相同指令及旗標
- **且** 驗證動態補全在各 shell 行為一致
- **且** 確保錯誤訊息跨 shell 一致

