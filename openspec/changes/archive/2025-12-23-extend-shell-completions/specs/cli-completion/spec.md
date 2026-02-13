# cli-completion 規範增量

## 已修改的需求

### 需求：原生 Shell 行為整合

補全系統必須尊重並整合每個支援的 Shell 原生補全模式與使用者互動模型。

#### 情境：Zsh 原生補全

- **當** 生成 Zsh 補全腳本時
- **則** 使用 Zsh 補全系統的 `_arguments`、`_describe` 和 `compadd`
- **且** 補全必須在按下單一 TAB 時觸發（標準 Zsh 行為）
- **且** 顯示互動式選單，使用者可用 TAB/方向鍵瀏覽
- **且** 自動支援 Oh My Zsh 的增強選單樣式

#### 情境：Bash 原生補全

- **當** 生成 Bash 補全腳本時
- **則** 使用 Bash 內建 `complete` 指令與 `COMPREPLY` 陣列
- **且** 補全必須在按下雙 TAB 時觸發（標準 Bash 行為）
- **且** 以空白分隔列表或欄位格式顯示
- **且** 支援 bash-completion v1 與 v2 模式

#### 情境：Fish 原生補全

- **當** 生成 Fish 補全腳本時
- **則** 使用 Fish 的 `complete` 命令搭配條件判斷
- **且** 補全必須在按下單一 TAB 時觸發且有自動預測顯示
- **且** 以 Fish 原生著色及說明對齊方式顯示
- **且** 自動利用 Fish 內建快取功能

#### 情境：PowerShell 原生補全

- **當** 生成 PowerShell 補全腳本時
- **則** 使用 `Register-ArgumentCompleter` 搭配 scriptblock
- **且** 補全必須在按 TAB 時觸發且具循環行為
- **且** 以 PowerShell 原生補全介面顯示
- **且** 支援 Windows PowerShell 5.1 與 PowerShell Core 7+ 版本

#### 情境：無自訂 UX 模式

- **當** 為任一 Shell 實作補全時
- **則** 不可嘗試自訂補全觸發行為
- **且** 不可覆寫 Shell 特定導航模式
- **且** 確保補全對該 Shell 經驗用戶而言自然原生

### 需求：Shell 偵測

補全系統必須自動偵測使用者目前的 Shell 環境。

#### 情境：從環境偵測 Zsh

- **當** 未明確指定 Shell 時
- **則** 讀取 `$SHELL` 環境變數
- **且** 從路徑中擷取 Shell 名稱（例如 `/bin/zsh` → `zsh`）
- **且** 驗證 Shell 是否為 `zsh`, `bash`, `fish`, `powershell` 其中之一
- **且** 若不支援該 Shell，則拋出錯誤

#### 情境：從環境偵測 Bash

- **當** `$SHELL` 路徑包含 `bash`
- **則** 偵測 Shell 為 `bash`
- **且** 繼續執行 Bash 專用補全邏輯

#### 情境：從環境偵測 Fish

- **當** `$SHELL` 路徑包含 `fish`
- **則** 偵測 Shell 為 `fish`
- **且** 繼續執行 Fish 專用補全邏輯

#### 情境：從環境偵測 PowerShell

- **當** 環境變數 `$PSModulePath` 存在
- **則** 偵測 Shell 為 `powershell`
- **且** 繼續執行 PowerShell 專用補全邏輯

#### 情境：偵測到不支援的 Shell

- **當** Shell 路徑顯示為不支援的 Shell
- **則** 拋出錯誤訊息：「Shell '<name>' 不被支援。支援的 Shell：zsh、bash、fish、powershell」

### 需求：補全腳本生成

補全命令必須能依需求生成所有支援 Shell 的補全腳本。

#### 情境：生成 Zsh 補全

- **當** 使用者執行 `openspec completion generate zsh`
- **則** 將完整的 Zsh 補全腳本輸出至標準輸出
- **且** 包含所有指令的補全：init、list、show、validate、archive、view、update、change、spec、completion
- **且** 包含所有指令專屬的旗標與選項
- **且** 使用 Zsh 內建的 `_arguments` 與 `_describe` 函式
- **且** 支援 change 和 spec ID 的動態補全

#### 情境：生成 Bash 補全

- **當** 使用者執行 `openspec completion generate bash`
- **則** 將完整的 Bash 補全腳本輸出至標準輸出
- **且** 包含所有指令與子指令的補全
- **且** 使用 `complete -F` 搭配自訂補全函數
- **且** 使用 `COMPREPLY` 填入適當建議
- **且** 支援利用 `openspec __complete` 進行 change 和 spec ID 的動態補全

#### 情境：生成 Fish 補全

- **當** 使用者執行 `openspec completion generate fish`
- **則** 將完整的 Fish 補全腳本輸出至標準輸出
- **且** 使用 `complete -c openspec` 搭配條件判斷
- **且** 針對指令特定補全使用 `--condition` 條件子句
- **且** 支援利用 `openspec __complete` 進行 change 和 spec ID 的動態補全
- **且** 為每項補全選項加入說明文字

#### 情境：生成 PowerShell 補全

- **當** 使用者執行 `openspec completion generate powershell`
- **則** 將完整的 PowerShell 補全腳本輸出至標準輸出
- **且** 使用 `Register-ArgumentCompleter -CommandName openspec`
- **且** 實作處理指令上下文的 scriptblock
- **且** 支援利用 `openspec __complete` 進行 change 和 spec ID 的動態補全
- **且** 回傳 `[System.Management.Automation.CompletionResult]` 物件

### 需求：安裝自動化

補全命令必須能自動安裝補全腳本至所有支援 Shell 的配置檔中。

#### 情境：為 Oh My Zsh 安裝

- **當** 使用者執行 `openspec completion install zsh`
- **則** 透過檢查 `$ZSH` 環境變數或 `~/.oh-my-zsh/` 目錄偵測是否已安裝 Oh My Zsh
- **且** 若自訂 completions 目錄（`~/.oh-my-zsh/custom/completions/`）不存在，則建立之
- **且** 將補全腳本寫入 `~/.oh-my-zsh/custom/completions/_openspec`
- **且** 確保 `~/.oh-my-zsh/custom/completions` 已加入 `$fpath`，必要時更新 `~/.zshrc`
- **且** 顯示安裝成功訊息並提醒執行 `exec zsh` 或重新啟動終端機

#### 情境：為標準 Zsh 安裝

- **當** 使用者執行 `openspec completion install zsh` 且未偵測到 Oh My Zsh
- **則** 建立補全目錄 `~/.zsh/completions/`（若不存在）
- **且** 將補全腳本寫入 `~/.zsh/completions/_openspec`
- **且** 確認並且未設定時，將 `fpath=(~/.zsh/completions $fpath)` 新增至 `~/.zshrc`
- **且** 確認並且未設定時，將 `autoload -Uz compinit && compinit` 新增至 `~/.zshrc`
- **且** 顯示安裝成功訊息並提醒執行 `exec zsh` 或重新啟動終端機

#### 情境：為 Bash 與 bash-completion 安裝

- **當** 使用者執行 `openspec completion install bash`
- **則** 偵測系統是否安裝 bash-completion（尋找 `/usr/share/bash-completion` 或 `/etc/bash_completion.d`）
- **且** 若 bash-completion 存在，則寫入 `/etc/bash_completion.d/openspec` （使用 sudo）或 `~/.local/share/bash-completion/completions/openspec`
- **且** 若 bash-completion 不存在，則寫入 `~/.bash_completion.d/openspec`，並從 `~/.bashrc` 設定載入
- **且** 使用標記式更新新增載入語句至 `~/.bashrc`（如需要）
- **且** 顯示安裝成功訊息並提醒執行 `exec bash` 或重新啟動終端機

#### 情境：為 Fish 安裝

- **當** 使用者執行 `openspec completion install fish`
- **則** 建立補全目錄 `~/.config/fish/completions/`（若不存在）
- **且** 將補全腳本寫入 `~/.config/fish/completions/openspec.fish`
- **且** Fish 會自動從該目錄載入補全（無需修改配置檔）
- **且** 顯示安裝成功訊息並告知補全立即可用

#### 情境：為 PowerShell 安裝

- **當** 使用者執行 `openspec completion install powershell`
- **則** 偵測 PowerShell 配置檔位置（透過 `$PROFILE` 或預設路徑）
- **且** 建立配置檔所在目錄（若不存在）
- **且** 以標記式更新於配置檔中新增補全腳本匯入
- **且** 將補全腳本寫入 PowerShell 模組目錄或與配置檔同目錄
- **且** 顯示安裝成功訊息並提醒重新啟動 PowerShell 或執行 `. $PROFILE`

#### 情境：安裝時自動偵測 Shell

- **當** 使用者執行 `openspec completion install` 且未指定 Shell
- **則** 使用 Shell 偵測邏輯判斷當前 Shell
- **且** 於該 Shell (zsh、bash、fish 或 powershell) 進行安裝
- **且** 顯示偵測到的 Shell 名稱

#### 情境：已安裝情況

- **當** 目標 Shell 已經安裝補全
- **則** 顯示已安裝提示
- **且** 提供重新安裝/更新選項（覆寫現存檔案）
- **且** 以退出碼 0 結束

### 需求：移除功能

補全命令必須能移除所有支援 Shell 補全腳本及配置。

#### 情境：移除 Zsh 補全

- **當** 使用者執行 `openspec completion uninstall zsh`
- **則** 操作前須詢問確認（除非有 `--yes` 標誌）
- **且** 若使用者拒絕，取消卸載並顯示「已取消卸載。」
- **且** 若確認，則移除 `~/.oh-my-zsh/custom/completions/_openspec`（若偵測到 Oh My Zsh）
- **且** 移除 `~/.zsh/completions/_openspec`（若為標準 Zsh 設定）
- **且** 使用標記式移除 `.zshrc` 中的 fpath 修改
- **且** 顯示成功訊息

#### 情境：移除 Bash 補全

- **當** 使用者執行 `openspec completion uninstall bash`
- **則** 操作前須詢問確認（除非有 `--yes` 標誌）
- **且** 確認後移除 bash-completion 目錄或 `~/.bash_completion.d/` 中的補全檔
- **且** 使用標記式移除 `.bashrc` 中的載入語句
- **且** 顯示成功訊息

#### 情境：移除 Fish 補全

- **當** 使用者執行 `openspec completion uninstall fish`
- **則** 操作前須詢問確認（除非有 `--yes` 標誌）
- **且** 確認後移除 `~/.config/fish/completions/openspec.fish`
- **且** 顯示成功訊息（無需配置檔修改）

#### 情境：移除 PowerShell 補全

- **當** 使用者執行 `openspec completion uninstall powershell`
- **則** 操作前須詢問確認（除非有 `--yes` 標誌）
- **且** 確認後移除 PowerShell 配置檔中補全匯入語句（使用標記式）
- **且** 刪除補全腳本檔案
- **且** 顯示成功訊息

#### 情境：卸載時自動偵測 Shell

- **當** 使用者執行 `openspec completion uninstall` 且未指定 Shell
- **則** 偵測當前 Shell 並卸載對應補全

#### 情境：尚未安裝補全

- **當** 嘗試卸載尚未安裝的補全
- **則** 顯示錯誤訊息指明補全未安裝
- **且** 以退出碼 1 結束

### 需求：架構模式

補全實作必須遵從乾淨架構原則與 TypeScript 最佳實踐，支援多 Shell 以插件化模式。

#### 情境：Shell 專屬生成器

- **當** 實作補全生成器
- **則** 為每個 Shell 建立生成器類別：`ZshGenerator`、`BashGenerator`、`FishGenerator`、`PowerShellGenerator`
- **且** 實作共有介面 `CompletionGenerator`，含方法：
  - `generate(commands: CommandDefinition[]): string` - 傳回完整的 Shell 腳本
- **且** 每個生成器處理 Shell 專屬的語法、字元轉義與模式
- **且** 所有生成器皆使用相同的 `CommandDefinition[]` 指令註冊表作為輸入

#### 情境：Shell 專屬安裝器

- **當** 實作補全安裝器
- **則** 為每個 Shell 建立安裝器類別：`ZshInstaller`、`BashInstaller`、`FishInstaller`、`PowerShellInstaller`
- **且** 實作共有介面 `CompletionInstaller`，含方法：
  - `install(script: string): Promise<InstallationResult>` - 安裝補全腳本
  - `uninstall(): Promise<{ success: boolean; message: string }>` - 移除補全
- **且** 每個安裝器處理 Shell 特有的路徑、配置檔與安裝模式

#### 情境：Shell 選擇的工廠模式

- **當** 選擇 Shell 專屬實作時
- **則** 使用 `CompletionFactory` 類別 (static 方法)：
  - `createGenerator(shell: SupportedShell): CompletionGenerator`
  - `createInstaller(shell: SupportedShell): CompletionInstaller`
- **且** 工廠內以 switch 句並搭配 TypeScript 完整性檢查來選擇
- **且** 新增 Shell 時需更新 `SupportedShell` 類型與工廠實作

#### 情境：動態補全提供者

- **當** 實作動態補全
- **則** 建立 `CompletionProvider` 類別，封裝專案探索邏輯
- **且** 實作方法：
  - `getChangeIds(): Promise<string[]>` - 探索可用的 change ID
  - `getSpecIds(): Promise<string[]>` - 探索可用的 spec ID
  - `isOpenSpecProject(): boolean` - 判斷目前目錄是否為 OpenSpec 專案
- **且** 實作 2 秒 TTL 快取，利用類別屬性儲存快取資料

#### 情境：指令註冊表

- **當** 定義可補全的指令
- **則** 建立集中型的 `CommandDefinition` 型別，包含屬性：
  - `name: string` - 指令名稱
  - `description: string` - 說明文字
  - `flags: FlagDefinition[]` - 可用旗標群
  - `acceptsPositional: boolean` - 是否接受位置參數
  - `positionalType: string` - 位置參數類型（change-id、spec-id、path、shell）
  - `subcommands?: CommandDefinition[]` - 嵌套子指令
- **且** 匯出 `COMMAND_REGISTRY` 常數，包含所有指令定義
- **且** 各生成器皆以此註冊表為資料來源，確保跨 Shell 一致性

#### 情境：型別安全的 Shell 偵測

- **當** 實作 Shell 偵測
- **則** 定義 `SupportedShell` 命名型別為字面量型別：`'zsh' | 'bash' | 'fish' | 'powershell'`
- **且** 實作由 `src/utils/shell-detection.ts` 的 `detectShell()` 函式
- **且** 回傳偵測到的 Shell，若不支援則丟出包含支援列表的錯誤

### 需求：測試支援

補全實作必須能進行單元測試與整合測試，涵蓋所有支援 Shell。

#### 情境：模擬 Shell 環境

- **當** 撰寫 Shell 偵測測試時
- **則** 允許覆寫 `$SHELL` 與 `$PSModulePath` 環境變數
- **且** 對檔案系統操作使用依賴注入以方便模擬
- **且** 單獨測試四種 Shell 的偵測邏輯

#### 情境：生成器輸出驗證

- **當** 測試補全生成器時
- **則** 為各 Shell 生成器建立測試集（zsh、bash、fish、powershell）
- **且** 驗證生成腳本包含該 Shell 預期的模式
- **且** 測試指令註冊表是否正確被利用
- **且** 確認存在動態補全佔位符
- **且** 驗證 Shell 特定語法與字元轉義正確

#### 情境：安裝器模擬

- **當** 測試補全安裝邏輯時
- **則** 為各 Shell 安裝器建立測試集
- **且** 使用臨時測試目錄避免改動真實家目錄
- **且** 驗證檔案建立作業，但不修改真實 Shell 配置
- **且** 獨立測試路徑解析邏輯
- **且** 模擬檔案系統操作以避開副作用

#### 情境：跨 Shell 一致性

- **當** 測試補全行為時
- **則** 驗證所有 Shell 支援相同的指令與旗標
- **且** 確認動態補全在各 Shell 上表現一致
- **且** 確保錯誤訊息跨 Shell 一致性