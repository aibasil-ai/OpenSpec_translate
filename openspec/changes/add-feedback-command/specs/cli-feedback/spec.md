## 新增需求

### 需求：回饋指令

系統應提供 `openspec feedback` 指令，使用 `gh` CLI 在 openspec 倉庫建立 GitHub Issue。系統應使用帶參數陣列的 `execFileSync`，以防止 Shell 注入漏洞。

#### 情境：簡單回饋送出

- **當** 使用者執行 `openspec feedback "Great tool!"`
- **則** 系統執行 `gh issue create`，標題為 "Feedback: Great tool!"
- **且** Issue 建立於 openspec 倉庫
- **且** Issue 標籤包含 `feedback`
- **且** 系統顯示建立的 Issue URL

#### 情境：安全指令執行

- **當** 透過 `gh` CLI 提交回饋
- **則** 系統以帶獨立參數陣列的 `execFileSync` 執行
- **且** 使用者輸入未透過 shell 參數傳遞
- **且** shell 特殊字元（引號、反引號、$() 等）皆視為文字字串

#### 情境：含內容的回饋

- **當** 使用者執行 `openspec feedback "Title here" --body "Detailed description..."`
- **則** 系統建立帶指定標題的 GitHub Issue
- **且** Issue 內容包含詳細說明
- **且** Issue 內容附加元資訊（OpenSpec 版本、平台、時間戳）

### 需求：GitHub CLI 相依性

系統應優先使用 `gh` CLI 自動提交回饋，當 `gh` 未安裝或未登入時，提供手動提交備援。系統應依作業系統使用對應指令檢查 `gh` 是否可用。

#### 情境：缺少 gh CLI 且啟用備援

- **當** 使用者執行 `openspec feedback "message"`
- **且** `gh` CLI 未安裝（PATH 中找不到）
- **則** 系統顯示警告：「找不到 GitHub CLI，需手動提交。」
- **且** 輸出結構化回饋內容，包含分隔標記：
  - "--- FORMATTED FEEDBACK ---"
  - 標題行
  - 標籤行
  - 帶元資訊的內容
  - "--- END FEEDBACK ---"
- **且** 顯示預填的 GitHub Issue URL 供手動提交使用
- **且** 以成功（0）代碼結束程序

#### 情境：跨平台檢測 gh CLI（Unix）

- **當** 平台為 macOS 或 Linux (`darwin` 或 `linux`)
- **且** 檢查 `gh` CLI 是否已安裝
- **則** 系統執行 `which gh` 命令

#### 情境：跨平台檢測 gh CLI（Windows）

- **當** 平台為 Windows (`win32`)
- **且** 檢查 `gh` CLI 是否已安裝
- **則** 系統執行 `where gh` 命令

#### 情境：gh CLI 未登入且啟用備援

- **當** 使用者執行 `openspec feedback "message"`
- **且** `gh` CLI 已安裝但未登入
- **則** 系統顯示警告：「需 GitHub 登入，請手動提交。」
- **且** 輸出結構化回饋內容（同缺少 gh CLI 情境）
- **且** 顯示預填 GitHub Issue URL
- **且** 顯示「未來可自動提交：gh auth login」指令提示
- **且** 以成功（0）代碼結束程序

#### 情境：gh CLI 已登入

- **當** 使用者執行 `openspec feedback "message"`
- **且** `gh auth status` 回傳成功（已登入）
- **則** 系統繼續提交回饋作業

### 需求：Issue 元資訊

系統應於 GitHub Issue 內文附加相關元資訊。

#### 情境：標準元資訊

- **當** 建立回饋 GitHub Issue
- **則** Issue 內容包含：
  - OpenSpec CLI 版本
  - 平台（darwin、linux、win32）
  - 提交時間戳
  - 分隔線： "---\nSubmitted via OpenSpec CLI"

#### 情境：Windows 平台元資訊

- **當** Windows 平台建立回饋 Issue
- **則** 內容包含「Platform: win32」
- **且** 平台偵測均使用 Node.js `os.platform()` API

#### 情境：不包含敏感元資訊

- **當** 建立回饋 Issue
- **則** 內容不得包含：
  - 使用者系統的檔案路徑
  - 專案或目錄名稱
  - 環境變數
  - IP 位址

### 需求：回饋功能始終可用

無論遙測設定為何，系統皆應允許回饋提交。

#### 情境：禁用遙測時回饋

- **當** 使用者透過 `OPENSPEC_TELEMETRY=0` 禁用遙測
- **且** 執行 `openspec feedback "message"`
- **則** 仍由 `gh` CLI 提交回饋
- **且** 不傳送遙測事件

#### 情境：CI 環境中回饋

- **當** 設置環境變數 `CI=true`
- **且** 執行 `openspec feedback "message"`
- **則** 回饋正常提交（如果 `gh` 可用且已登入）

### 需求：錯誤處理

系統應妥善處理回饋提交錯誤。

#### 情境：gh CLI 執行失敗

- **當** `gh issue create` 指令失敗
- **則** 系統顯示 `gh` CLI 所輸出的錯誤訊息
- **且** 以相同退出代碼結束

#### 情境：網路故障

- **當** `gh` CLI 回報網路連線問題
- **則** 系統顯示錯誤訊息
- **且** 提示使用者檢查網路連線
- **且** 以非零代碼結束

### 需求：代理人回饋技能

系統應提供 `/feedback` 技能，協助代理人蒐集與提交使用者回饋。

#### 情境：代理人發起回饋

- **當** 使用者在代理人對話中呼叫 `/feedback`
- **則** 代理人蒐集上下文
- **且** 草擬具豐富內容的回饋 Issue
- **且** 匿名化敏感資訊
- **且** 向使用者呈現草稿請求確認
- **且** 確認後透過 `openspec feedback` 指令提交

#### 情境：上下文豐富

- **當** 代理人草擬回饋
- **則** 包含下列相關上下文：
  - 正在執行的任務
  - 運作良好或不佳部分
  - 具體摩擦點或讚賞

#### 情境：匿名化

- **當** 代理人草擬回饋
- **則** 移除或替換：
  - 檔案路徑為 `<path>` 或一般描述
  - API 金鑰、令牌、秘密為 `<redacted>`
  - 公司或組織名稱為 `<company>`
  - 個人姓名為 `<user>`
  - 特定 URL 為 `<url>`（非公開或無關例外）

#### 情境：須用戶確認

- **當** 代理人草擬回饋完成
- **則** 必須向使用者展示完整草稿
- **且** 詢問使用者明確同意才提交
- **且** 允許使用者要求修改
- **且** 僅於使用者確認後提交

### 需求：Shell 補全

系統應為 feedback 指令提供 shell 補全功能。

#### 情境：指令補全

- **當** 使用者輸入 `openspec fee<TAB>`
- **則** shell 補全為 `openspec feedback`

#### 情境：旗標補全

- **當** 使用者輸入 `openspec feedback "msg" --<TAB>`
- **則** shell 建議可用旗標（`--body`）