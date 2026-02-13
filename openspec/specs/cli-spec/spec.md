# cli-spec 規範

## 目的
待定 - 由封存變更 add-interactive-show-command 建立。封存後更新目的說明。

## 要求
### 要求：互動式顯示規範

當未提供 spec-id 時，spec show 指令**必須**支援互動式選擇。

#### 情境：互動式選擇顯示規範

- **當** 執行 `openspec spec show` 且未帶參數
- **則** 顯示可用規範的互動列表
- **且** 允許使用者選擇欲顯示的規範
- **且** 顯示該選擇的規範內容
- **且** 保留所有現有的 show 選項（--json、--requirements、--no-scenarios、-r）

#### 情境：非互動模式回退保持目前行為

- **假設** stdin 非終端機（TTY），或提供 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec spec show` 而未帶 spec-id
- **則** 不執行互動提示
- **且** 輸出現有缺少 spec-id 的錯誤訊息
- **且** 設定非零退出代碼

### 要求：Spec 指令

系統**必須**提供 `spec` 指令，含子命令用於顯示、列出及驗證規範。

#### 情境：以 JSON 格式顯示規範

- **當** 執行 `openspec spec show init --json`
- **則** 解析 markdown 規範文件
- **且** 層次化提取標題與內容
- **且** 輸出有效 JSON 到標準輸出

#### 情境：列出所有規範

- **當** 執行 `openspec spec list`
- **則** 掃描 openspec/specs 目錄
- **且** 回傳所有可用功能列表
- **且** 支援使用 `--json` 參數輸出 JSON 格式

#### 情境：過濾顯示規範內容

- **當** 執行 `openspec spec show init --requirements`
- **則** 僅顯示需求名稱與 SHALL 陳述
- **且** 排除情境內容

#### 情境：驗證規範結構

- **當** 執行 `openspec spec validate init`
- **則** 解析規範檔案
- **且** 根據 Zod schema 驗證結構
- **且** 報告任何結構性問題

### 要求：JSON 結構定義

系統**必須**定義 Zod schema，精確表示規範結構並用於執行時驗證。

#### 情境：結構驗證

- **當** 將規範解析為 JSON
- **則** 使用 Zod schema 驗證結構正確性
- **且** 確保所有必填欄位存在
- **且** 提供清晰的驗證失敗錯誤訊息

### 要求：互動式規範驗證

當未提供 spec-id 時，spec validate 指令**必須**支援互動式選擇。

#### 情境：互動式選擇驗證規範

- **當** 執行 `openspec spec validate` 且未帶參數
- **則** 顯示可用規範的互動列表
- **且** 允許使用者選擇欲驗證的規範
- **且** 驗證該選擇的規範
- **且** 保留所有現有驗證選項（--strict、--json）

#### 情境：非互動模式回退保持目前行為

- **假設** stdin 非終端機（TTY），或提供 `--no-interactive`，或環境變數 `OPEN_SPEC_INTERACTIVE=0`
- **當** 執行 `openspec spec validate` 而未帶 spec-id
- **則** 不執行互動提示
- **且** 輸出現有缺少 spec-id 的錯誤訊息
- **且** 設定非零退出代碼