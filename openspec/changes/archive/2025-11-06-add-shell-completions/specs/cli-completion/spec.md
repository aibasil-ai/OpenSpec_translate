# CLI 自動補全規格

## 目的

`openspec completion` 指令應提供所有 OpenSpec CLI 指令、選項以及動態值（變更 ID、規格 ID）的 Shell 補全功能，支援 Zsh（包含 Oh My Zsh），並具備易於擴充的架構以因應未來支援的 Shell（bash、fish、PowerShell）。補全系統應整合 Zsh 內建的補全行為，而非嘗試自定義使用者體驗。

## 新增需求

### 需求：原生 Shell 行為整合

補全系統應尊重並整合 Zsh 內建的補全模式及使用者互動模型。

#### 場景：Zsh 原生補全

- **當** 產生 Zsh 補全腳本時
- **則** 使用 Zsh 補全系統的 `_arguments`、`_describe` 與 `compadd`
- **且** 補全應透過單次 TAB 觸發（標準 Zsh 行為）
- **且** 顯示為可互動的選單，可用 TAB／方向鍵瀏覽
- **且** 自動支援 Oh My Zsh 的增強選單樣式

#### 場景：不使用自訂 UX 模式

- **當** 實作 Zsh 補全時
- **則** 不可嘗試客製化補全觸發行為
- **且** 不可覆寫 Zsh 特有的導航模式
- **且** 確保補全對有經驗的 Zsh 使用者來說是原生且自然的

### 需求：指令結構

補全指令應遵循子指令模式來產生及管理補全腳本。

#### 場景：可用子指令

- **當** 使用者執行 `openspec completion --help`
- **則** 顯示可用子指令：
  - `zsh` - 產生 Zsh 補全腳本
  - `install [shell]` - 安裝 Zsh 補全（可自動偵測或需明確指定 shell）
  - `uninstall [shell]` - 移除 Zsh 補全（可自動偵測或需明確指定 shell）

### 需求：Shell 偵測

補全系統應自動偵測使用者目前的 Shell 環境。

#### 場景：從環境偵測 Zsh

- **當** 沒有明確指定 shell
- **則** 讀取 `$SHELL` 環境變數
- **且** 從路徑中擷取 Shell 名稱（例如 `/bin/zsh` → `zsh`）
- **且** 驗證 shell 是否為 `zsh`
- **且** 若非 `zsh`，則拋出錯誤訊息，提示目前僅支援 Zsh

#### 場景：偵測非 Zsh shell

- **當** shell 路徑顯示為 bash、fish、powershell 或其他非 Zsh shell
- **則** 拋出錯誤訊息：「Shell '<name>' 尚未支援。目前僅支援：zsh」

### 需求：補全產生

補全指令應依需求產生 Zsh 補全腳本。

#### 場景：產生 Zsh 補全

- **當** 使用者執行 `openspec completion zsh`
- **則** 將完整 Zsh 補全腳本輸出至 stdout
- **且** 補全包含所有指令：init、list、show、validate、archive、view、update、change、spec、completion
- **且** 包含所有指令專屬旗標及選項
- **且** 使用 Zsh 內建函式 `_arguments` 與 `_describe`
- **且** 支援動態補全變更 ID 與規格 ID

### 需求：動態補全

補全系統應提供依專案上下文調整的動態補全。

#### 場景：補全變更 ID

- **當** 補全接受變更名稱的指令參數（show、validate、archive）
- **則** 從 `openspec/changes/` 目錄中取得啟用中的變更
- **且** 排除位於 `openspec/changes/archive/` 的已封存變更
- **且** 返回變更 ID 作為補全建議
- **且** 僅在 OpenSpec 啟用專案內提供建議

#### 場景：補全規格 ID

- **當** 補全接受規格名稱的指令參數（show、validate）
- **則** 從 `openspec/specs/` 目錄中取得規格
- **且** 返回規格 ID 作為補全建議
- **且** 僅在 OpenSpec 啟用專案內提供建議

#### 場景：補全快取

- **當** 動態補全被請求時
- **則** 快取變更及規格 ID 兩秒鐘
- **且** 在快取期限內重複利用快取
- **且** 過期後自動更新快取

#### 場景：專案偵測

- **當** 使用者在非 OpenSpec 專案目錄請求補全
- **則** 跳過動態變更／規格 ID 補全
- **且** 僅建議靜態指令與旗標

### 需求：安裝自動化

補全指令應自動將補全腳本安裝至 Shell 設定檔。

#### 場景：為 Oh My Zsh 安裝

- **當** 使用者執行 `openspec completion install zsh`
- **則** 透過檢查 `$ZSH` 環境變數或 `~/.oh-my-zsh/` 目錄來判斷是否已安裝 Oh My Zsh
- **且** 若 `~/.oh-my-zsh/custom/completions/` 不存在則建立之
- **且** 將補全腳本寫入 `~/.oh-my-zsh/custom/completions/_openspec`
- **且** 若 `$fpath` 未包含該路徑，則於 `~/.zshrc` 更新 `$fpath`
- **且** 顯示成功訊息與建議執行 `exec zsh` 或重開終端機

#### 場景：為標準 Zsh 安裝

- **當** 使用者執行 `openspec completion install zsh` 且未偵測到 Oh My Zsh
- **則** 建立 `~/.zsh/completions/` 目錄（若不存在）
- **且** 將補全腳本寫入 `~/.zsh/completions/_openspec`
- **且** 若 `~/.zshrc` 尚未包含 `fpath=(~/.zsh/completions $fpath)`，則加入之
- **且** 若 `autoload -Uz compinit && compinit` 尚未存在於 `~/.zshrc`，則加入之
- **且** 顯示成功訊息與建議執行 `exec zsh` 或重開終端機

#### 場景：安裝時自動偵測 Zsh

- **當** 使用者執行 `openspec completion install` 未指定 shell
- **則** 採用 shell 偵測邏輯辨識目前 shell
- **且** 若偵測為 Zsh 則執行安裝
- **且** 若非 Zsh，則拋出錯誤
- **且** 顯示偵測到的 shell 名稱

#### 場景：已安裝情形

- **當** 已針對目標 shell 安裝過補全
- **則** 顯示提示訊息告知已安裝
- **且** 提供覆寫既有檔案以重新安裝／更新的選項
- **且** 程式以狀態碼 0 結束

### 需求：解除安裝

補全指令應移除安裝的補全腳本與相關設定。

#### 場景：卸載 Oh My Zsh 補全

- **當** 使用者執行 `openspec completion uninstall zsh`
- **則** 若偵測到 Oh My Zsh，移除 `~/.oh-my-zsh/custom/completions/_openspec`
- **且** 若偵測到標準 Zsh，移除 `~/.zsh/completions/_openspec`
- **且** 可選擇移除 `~/.zshrc` 中的 fpath 相關修改（需確認）
- **且** 顯示成功訊息

#### 場景：自動偵測 Zsh 卸載

- **當** 使用者執行 `openspec completion uninstall` 未指定 shell
- **則** 偵測目前 shell，若為 Zsh 則卸載補全
- **且** 若非 Zsh，拋出錯誤

#### 場景：未安裝情形

- **當** 嘗試卸載未安裝的補全
- **則** 顯示未安裝訊息
- **且** 以狀態碼 0 結束

### 需求：架構模式

補全實作應遵循乾淨架構原則與 TypeScript 最佳實務。

#### 場景：針對 Shell 的產生器

- **當** 實作補全產生器
- **則** 為 Zsh 建立 `ZshCompletionGenerator` 類別
- **且** 實作通用的 `CompletionGenerator` 介面，包括方法：
  - `generate(): string` - 回傳完整 shell 腳本
  - `getInstallPath(): string` - 回傳目標安裝路徑
  - `getConfigFile(): string` - 回傳該 Shell 設定檔位置
- **且** 設計介面以利未來支援其他 Shell（bash、fish、powershell）

#### 場景：動態補全提供者

- **當** 實作動態補全
- **則** 建立 `CompletionProvider` 類別，封裝專案偵測邏輯
- **且** 實作方法：
  - `getChangeIds(): Promise<string[]>` - 探索啟用變更 ID
  - `getSpecIds(): Promise<string[]>` - 探索規格 ID
  - `isOpenSpecProject(): boolean` - 判斷是否為 OpenSpec 啟用專案
- **且** 使用類別屬性實作 2 秒 TTL 快取

#### 場景：指令註冊

- **當** 定義可補全的指令
- **則** 建立集中管理的 `CommandDefinition` 型別，包含：
  - `name: string` - 指令名稱
  - `description: string` - 說明文字
  - `flags: FlagDefinition[]` - 可用旗標
  - `acceptsChangeId: boolean` - 是否接受變更 ID 參數
  - `acceptsSpecId: boolean` - 是否接受規格 ID 參數
  - `subcommands?: CommandDefinition[]` - 子指令陣列（可選）
- **且** 輸出 `COMMAND_REGISTRY` 常數含所有指令定義
- **且** 產生器從此註冊表取得資料，確保一致性

#### 場景：型別安全的 Shell 偵測

- **當** 實作 shell 偵測
- **則** 定義 `SupportedShell` 型別為字面型別：`'zsh'`
- **且** 實作 `detectShell()` 函式，回傳 `'zsh'` 或拋錯
- **且** 型別設計可擴充，例如未來 `'bash' | 'zsh' | 'fish' | 'powershell'`

### 需求：錯誤處理

補全指令應提供明確錯誤訊息，處理常見失敗情境。

#### 場景：不支援的 shell

- **當** 使用者請求不支援的 shell（bash、fish、powershell 等）
- **則** 顯示錯誤訊息：「Shell '<name>' 尚未支援。目前僅支援：zsh」
- **且** 以狀態碼 1 結束

#### 場景：安裝時權限錯誤

- **當** 安裝因檔案權限問題失敗
- **則** 顯示清楚訊息指出權限問題
- **且** 建議使用適當權限或替代安裝方式
- **且** 以狀態碼 1 結束

#### 場景：缺少 shell 設定目錄

- **當** 預期 shell 設定目錄不存在
- **則** 自動建立該目錄（並通知使用者）
- **且** 繼續執行安裝

#### 場景：無法偵測 shell

- **當** `openspec completion install` 無法偵測目前 shell 或偵測到非 Zsh
- **則** 顯示錯誤：「無法偵測 Zsh。請明確指定：openspec completion install zsh」
- **且** 以狀態碼 1 結束

### 需求：輸出格式

補全指令應提供機器可解析及人類可讀的輸出。

#### 場景：腳本產出輸出

- **當** 產生補全腳本輸出至 stdout
- **則** 僅輸出腳本內容（不額外顯示訊息）
- **且** 允許重定向至檔案：`openspec completion zsh > /path/to/_openspec`

#### 場景：安裝成功輸出

- **當** 安裝成功完成
- **則** 顯示格式化的成功訊息，包含：
  - 勾選符號指示
  - 安裝位置說明
  - 下一步（shell 重載指令）
- **且** 當終端支援顏色時採用顏色（除非設定 `--no-color`）

#### 場景：詳細安裝輸出

- **當** 使用者安裝時提供 `--verbose` 旗標
- **則** 顯示詳細步驟：
  - Shell 偵測結果
  - 目標檔案路徑
  - 設定檔修改內容
  - 檔案建立確認

### 需求：測試支援

補全實作應可用單元與整合測試驗證。

#### 場景：模擬 shell 環境

- **當** 編寫 Shell 偵測測試
- **則** 允許覆寫 `$SHELL` 環境變數
- **且** 針對檔案系統操作使用依賴注入

#### 場景：產生器輸出驗證

- **當** 測試補全產生器
- **則** 驗證產生腳本包含預期內容
- **且** 測試指令註冊表被正確使用
- **且** 確保動態補全佔位符存在

#### 場景：安裝模擬

- **當** 測試安裝邏輯
- **則** 使用臨時測試目錄替代真實 home 目錄
- **且** 驗證檔案建立但不修改真實 shell 設定
- **且** 獨立測試路徑解析邏輯

## 非範圍

以下 Shell 雖有架構設計但**不包含於本提案實作**，將於未來提案中新增：

- **Bash 補全** - 將使用 bash-completion 架構，包含 `_init_completion`、`compgen` 與 `COMPREPLY`
- **Fish 補全** - 將使用 Fish 的宣告式語法 `complete -c`
- **PowerShell 補全** - 將使用 `Register-ArgumentCompleter` 搭配補全結果物件

以插件架構（CompletionGenerator 介面、指令註冊表、動態提供者）設計，便於後續擴充。

## 為什麼

Shell 補全是專業 CLI 工具的核心功能，顯著提升開發者體驗，降低日常工作時的摩擦、錯誤與認知負擔。