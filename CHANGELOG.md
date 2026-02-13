# @fission-ai/openspec

## 1.1.1

### 修補變更

- [#627](https://github.com/Fission-AI/OpenSpec/pull/627) [`afb73cf`](https://github.com/Fission-AI/OpenSpec/commit/afb73cf9ec59c6f8b26d0c538c0218c203ba3c56) 感謝 [@TabishB](https://github.com/TabishB)! - ### 錯誤修正

  - **OpenCode 指令引用** — 生成的檔案中的指令引用現在使用正確的 `/opsx-` 連字號格式，而非 `/opsx:` 冒號格式，確保 OpenCode 中指令能正常運作

## 1.1.0

### 次要變更

- [#625](https://github.com/Fission-AI/OpenSpec/pull/625) [`53081fb`](https://github.com/Fission-AI/OpenSpec/commit/53081fb2a26ec66d2950ae0474b9a56cbc5b5a76) 感謝 [@TabishB](https://github.com/TabishB)! - ### 錯誤修正

  - **Codex 全域路徑支援** — Codex 適配器現在能正確解析全域路徑，修正當在專案目錄外執行時工作流程檔案產生問題 (#622)
  - **跨設備或受限路徑上的封存操作** — 當 rename 遭遇 EPERM 或 EXDEV 錯誤時，封存會退回使用複製+移除方式，修正網路或外接磁碟操作失敗問題 (#605)
  - **工作流程訊息中的斜線指令提示** — 工作完成訊息現在會顯示有用的斜線指令提示，方便後續步驟 (#603)
  - **Windsurf 工作流程檔案路徑** — 更新 Windsurf 適配器使用正確的 `workflows` 目錄，取代舊的 `commands` 路徑 (#610)

### 修補變更

- [#550](https://github.com/Fission-AI/OpenSpec/pull/550) [`86d2e04`](https://github.com/Fission-AI/OpenSpec/commit/86d2e04cae76a999dbd1b4571f52fa720036be0c) 感謝 [@jerome-benoit](https://github.com/jerome-benoit)! - ### 改善

  - **Nix flake 維護** — 版本號現在從 package.json 動態讀取，減少手動同步問題
  - **Nix 建構優化** — 原始碼過濾排除 node_modules 與產物，提升建構速度
  - **update-flake.sh 腳本** — 偵測雜湊值已正確時跳過不必要的重建

  ### 其他

  - 更新 Nix CI 動作到最新版本（nix-installer v21、magic-nix-cache v13）

## 1.0.2

### 修補變更

- [#596](https://github.com/Fission-AI/OpenSpec/pull/596) [`e91568d`](https://github.com/Fission-AI/OpenSpec/commit/e91568deb948073f3e9d9bb2d2ab5bf8080d6cf4) 感謝 [@TabishB](https://github.com/TabishB)! - ### 錯誤修正

  - 釐清規範命名慣例 — 規範應以能⼒命名（`specs/<capability>/spec.md`）而非變更
  - 修正任務核取方塊格式指引 — 任務必須使用 `- [ ]` 核取方塊格式，以便追蹤套用階段

## 1.0.1

### 修補變更

- [#587](https://github.com/Fission-AI/OpenSpec/pull/587) [`943e0d4`](https://github.com/Fission-AI/OpenSpec/commit/943e0d41026d034de66b9442d1276c01b293eb2b) 感謝 [@TabishB](https://github.com/TabishB)! - ### 錯誤修正

  - 修正入門文件中錯誤的封存路徑 — 範本現在顯示正確的路徑 `openspec/changes/archive/YYYY-MM-DD-<name>/`，而非錯誤的 `openspec/archive/YYYY-MM-DD--<name>/`

## 1.0.0

### 重大變更

- [#578](https://github.com/Fission-AI/OpenSpec/pull/578) [`0cc9d90`](https://github.com/Fission-AI/OpenSpec/commit/0cc9d9025af367faa1688a7b2606a2549053cd3f) 感謝 [@TabishB](https://github.com/TabishB)! - ## OpenSpec 1.0 — OPSX 版本釋出

  工作流程已從頭重建。OPSX 取代舊的階段鎖定 `/openspec:*` 指令，採用基於行動的系統，讓 AI 理解哪些工件存在、準備創建何物，以及每個行動解鎖的功能。

  ### 破壞性變更

  - **移除舊指令** — `/openspec:proposal`、`/openspec:apply` 和 `/openspec:archive` 不再存在
  - **移除設定檔** — 不再產生工具專用的說明檔（`CLAUDE.md`、`.cursorrules`、`AGENTS.md`、`project.md`）
  - **遷移** — 執行 `openspec init` 以升級。會偵測並清理傳統工件（需確認）。

  ### 從靜態提示轉向動態指令

  **過去：** AI 每次都接收相同的靜態指令，不論專案狀態。

  **現在：** 指令動態組合由三層：

  1. **背景** — 來自 `config.yaml` 的專案背景（技術棧、規範等）
  2. **規則** — 特定工件限制（例如「為未知項提出研究任務」）
  3. **範本** — 輸出檔案的實際結構

  AI 向 CLI 查詢即時狀態：哪些工件存在，什麼準備創建、哪些依賴已滿足，以及每個行動解鎖什麼。

  ### 從階段鎖定轉為行動基礎

  **過去：** 線性工作流程 — 提案 → 套用 → 封存。無法輕易回退或反覆操作。

  **現在：** 允許任意編輯任何工件。工件關聯圖自動追蹤狀態。

  | 指令                  | 功能說明                                              |
  | --------------------- | ----------------------------------------------------- |
  | `/opsx:explore`       | 在承諾變更前思考想法                                  |
  | `/opsx:new`           | 開始新的變更                                          |
  | `/opsx:continue`      | 一次建立一個工件（逐步引導）                          |
  | `/opsx:ff`            | 一次建立所有規劃工件（快進）                          |
  | `/opsx:apply`         | 執行任務                                              |
  | `/opsx:verify`        | 驗證實作符合工件                                      |
  | `/opsx:sync`          | 同步差異規範至主規範                                  |
  | `/opsx:archive`       | 封存已完成的變更                                      |
  | `/opsx:bulk-archive`  | 批次封存多個變更並偵測衝突                            |
  | `/opsx:onboard`       | 引導完成完整工作流程的 15 分鐘導覽                    |

  ### 從文字合併轉向語意規範同步

  **過去：** 更新規範需要手動合併或整篇取代。

  **現在：** 差異規範使用 AI 可理解的語意標記：

  - `## ADDED Requirements` — 新增需求
  - `## MODIFIED Requirements` — 部分更新（新增情境而不覆蓋現有）
  - `## REMOVED Requirements` — 刪除並附帶原因與遷移說明
  - `## RENAMED Requirements` — 改名並保留內容

  封存以需求層級解析，不依賴脆弱的標題比對。

  ### 從分散檔案到代理技能

  **過去：** 專案根目錄有 8+ 配置檔，21 個工具分別位置散布不同格式的斜線指令。

  **現在：** 單一 `.claude/skills/` 目錄，使用 YAML 前言的 Markdown 檔案，由 Claude Code、Cursor、Windsurf 自動偵測。跨編輯器相容。

  ### 新功能

  - **入門技能** — `/opsx:onboard` 引導新手完成首個完整變更，包含基於程式碼庫的任務建議與逐步講解（11 階段，約 15 分鐘）

  - **支援 21 種 AI 工具** — 包含 Claude Code、Cursor、Windsurf、Continue、Gemini CLI、GitHub Copilot、Amazon Q、Cline、RooCode、Kilo Code、Auggie、CodeBuddy、Qoder、Qwen、CoStrict、Crush、Factory、OpenCode、Antigravity、iFlow、Codex

  - **互動式設定** — `openspec init` 提供動畫歡迎畫面與搜尋多選功能，方便選擇工具。預先選中已設定工具以便快速刷新。

  - **可自訂架構** — 在 `openspec/schemas/` 自定義工件工作流程，整合版本控制供團隊共享。

  ### 錯誤修正

  - 修正 Claude Code YAML 解析失敗，因指令名稱含冒號
  - 修正任務檔案解析，能處理核取方塊行尾多餘空白
  - 修正 JSON 指令輸出，區分背景/規則與範本，避免 AI 複製約束區塊到工件檔案

  ### 文件

  - 新增入門指南、CLI 參考、概念文件
  - 移除誤導「中途編輯並繼續」說法（實際未實作）
  - 新增遷移指南，協助由舊版本升級

## 0.23.0

### 次要變更

- [#540](https://github.com/Fission-AI/OpenSpec/pull/540) [`c4cfdc7`](https://github.com/Fission-AI/OpenSpec/commit/c4cfdc7c499daef30d8a218f5f59b8d9e5adb754) 感謝 [@TabishB](https://github.com/TabishB)! - ### 新功能

  - **批次封存技能** — 可使用 `/opsx:bulk-archive` 一次封存多個完成的變更。包含批次驗證、規範衝突偵測與整合確認

  ### 其他

  - **簡化設定流程** — 建立設定時改用合理預設與說明，取代互動式提示

## 0.22.0

### 次要變更

- [#530](https://github.com/Fission-AI/OpenSpec/pull/530) [`33466b1`](https://github.com/Fission-AI/OpenSpec/commit/33466b1e2a6798bdd6d0e19149173585b0612e6f) 感謝 [@TabishB](https://github.com/TabishB)! - 新增專案層級配置、專案本地架構及架構管理指令

  **新功能**

  - **專案層級配置** — 透過 `openspec/config.yaml` 依專案調整 OpenSpec 行為，包括自訂規則注入、上下文檔案及架構解析設定
  - **專案本地架構** — 可在專案的 `openspec/schemas/` 目錄定義自訂工件架構，以實現專案專屬工作流程
  - **架構管理指令** — 新增 `openspec schema` 指令（`list`、`show`、`export`、`validate`），用於檢視與管理工件架構（實驗性）

  **錯誤修正**

  - 修正配置載入，能處理專案設定中的 null `rules` 欄位

## 0.21.0

### 次要變更

- [#516](https://github.com/Fission-AI/OpenSpec/pull/516) [`b5a8847`](https://github.com/Fission-AI/OpenSpec/commit/b5a884748be6156a7bb140b4941cfec4f20a9fc8) 感謝 [@TabishB](https://github.com/TabishB)! - 新增回饋指令與 Nix flake 支援

  **新功能**

  - **回饋指令** — 透過 CLI 的 `openspec feedback` 直接提交回饋，會建立 GitHub Issue，包含自動元資料以及手動提交的備援方法
  - **Nix flake 支援** — 利用新版 `flake.nix` 安裝與開發 openspec，包含自動維護及 CI 驗證

  **錯誤修正**

  - **探索模式護欄** — 探索模式明確禁止執行實作，維持專注於思考與調查，但允許建立工件

  **其他**

  - 改進 `opsx apply` 的變更推斷 — 自動從對話上下文偵測目標變更，模糊時提示
  - 精簡封存同步評估，明確指示差異規範位置

## 0.20.0

### 次要變更

- [#502](https://github.com/Fission-AI/OpenSpec/pull/502) [`9db74aa`](https://github.com/Fission-AI/OpenSpec/commit/9db74aa5ac6547efadaed795217cfa17444f2004) 感謝 [@TabishB](https://github.com/TabishB)! - 新增 `/opsx:verify` 指令並修復 vitest 處理程序暴衝問題

  **新功能**

  - **`/opsx:verify` 指令** — 驗證變更實作是否符合規範

  **錯誤修正**

  - 透過限制 worker 平行數量修正 vitest 處理程序暴衝
  - 修正代理工作流程使用非互動模式執行驗證指令
  - 修正 PowerShell 補全產生器移除尾端逗號

## 0.19.0

### 次要變更

- eb152eb: 新增 Continue IDE 支援、Shell 補全與 `/opsx:explore` 指令

  **新功能**

  - **Continue IDE 支援** – OpenSpec 現在產生 [Continue](https://continue.dev/) 的斜線指令，擴充編輯器整合選項，並與 Cursor、Windsurf、Claude Code 等工具並列
  - **Bash、Fish、PowerShell 補全** – 執行 `openspec completion install` 可設定喜好 Shell 的分頁補全
  - **`/opsx:explore` 指令** – 新增思考夥伴模式，用於探索想法和調查問題，讓使用者承諾任何變更前能先探索
  - **Codebuddy 斜線指令優化** – 更新前言格式，以提升相容性

  **錯誤修正**

  - 補全現在正確提供上層標誌（例如 `--help`）當前指令擁有子指令
  - 修正 Windows 測試中的相容性問題

  **其他**

  - 新增匿名使用統計（預設啟用，可透過 `OPENSPEC_TELEMETRY=0` 或 `DO_NOT_TRACK=1` 停用）。僅收集指令名稱和版本號；不含參數、檔案路徑或內容。CI 環境中自動停用。

## 0.18.0

### 次要變更

- 8dfd824: 新增 OPSX 實驗性工作流程指令與強化工件系統

  **新指令：**

  - `/opsx:ff` - 快速建立所有所需工件
  - `/opsx:sync` - 將差異規範同步至主規範
  - `/opsx:archive` - 帶有智能同步檢查的完成變更封存

  **工件工作流程增強：**

  - 支援架構感知的套用指令，附帶即時指導與 XML 輸出
  - 代理可選擇架構以支援實驗性工件工作流程
  - 每個變更的架構元資料由 `.openspec.yaml` 檔案指定
  - 實驗性工件工作流程的代理技能
  - 指令載入器負責範本讀取與變更上下文
  - 架構以目錄形式重構，包含範本

  **改進：**

  - 進階列表指令，顯示最後修改時間並排序
  - 變更建立公用工具以提升工作流程支援

  **修正：**

  - 標準化路徑以兼容跨平台 glob 形式
  - 允許在建立新規範檔時移除需求

## 0.17.2

### 修補變更

- 455c65f: 修正 `--no-interactive` 旗標於驗證指令，正確停用轉圈效果，避免 pre-commit hooks 與 CI 環境中卡住

## 0.17.1

### 修補變更

- a2757e7: 修正配置指令導致 pre-commit hook 卡死問題，改用動態導入 @inquirer/prompts

  配置指令因模組載入時即註冊 stdin 事件監聽器，導致 pre-commit hooks 無限卡住。該修正將靜態導入改為僅在互動使用 `config reset` 時動態導入 inquirer。

  亦新增 ESLint 規則防止未來靜態導入 @inquirer 的錯誤。

## 0.17.0

### 次要變更

- 2e71835: 新增 `openspec config` 指令與 Oh-my-zsh 補全

  **新功能**

  - 新增 `openspec config` 指令，用於管理全域配置設定
  - 實作 XDG 規範的全域配置目錄支援
  - 新增 Oh-my-zsh Shell 補全以增強 CLI 體驗

  **錯誤修正**

  - 透過動態導入解決 pre-commit hooks 卡死
  - 所有平台尊重 XDG_CONFIG_HOME 環境變數
  - 修正 Windows 下 zsh-installer 測試相容性
  - 對齊 cli-completion 規範與實作
  - 移除斜線指令中硬編碼的 agent 欄位

  **文件**

  - README 中的 AI 工具清單改為字母序並可摺疊

## 0.16.0

### 次要變更

- c08fbc1: 新增多項 AI 工具整合與改進：

  - **新增 (iflow-cli)**: 支援 iFlow-cli 整合，含斜線指令與文件
  - **新增 (init)**: 在初始化後加入 IDE 重啟指示，提醒使用者斜線指令可用
  - **新增 (antigravity)**: 支援 Antigravity 斜線指令
  - **修正**: 為 Qwen Code 產生 TOML 指令 (解決 #293)
  - 清晰化腳手架提案文件與加強提案指南
  - 更新指南強調以設計優先於實作

## 未發佈

### 次要變更

- 新增 Continue 斜線指令支援，使 `openspec init` 能產生 `.continue/prompts/openspec-*.prompt` 檔案，含 MARKDOWN 前言和 `$ARGUMENTS` 佔位符，並可在 `openspec update` 重新整理。

- 新增 Antigravity 斜線指令支援，使 `openspec init` 能產生 `.agent/workflows/openspec-*.md` 檔案，僅含說明前言，`openspec update` 同時更新 Windsurf 工作流程。

## 0.15.0

### 次要變更

- 4758c5c: 支援新的 AI 工具，並具原生斜線指令整合

  - **Gemini CLI**: 新增 Gemini CLI 原生 TOML 斜線指令支援，路徑為 `.gemini/commands/openspec/`
  - **RooCode**: RooCode 整合，含設定器、斜線指令與範本
  - **Cline**: 修正 Cline 使用工作流程取代規則來定義斜線指令（路徑為 `.clinerules/workflows/`）
  - **文件**: 更新文件反映新整合與工作流程變更

## 0.14.0

### 次要變更

- 8386b91: 新增多款 AI 助理與配置改進

  - 新增 Qwen Code 斜線指令支援
  - 斜線指令新增 $ARGUMENTS 支援，方便套用時傳遞動態變數
  - 新增 Qoder CLI 支援及相關文件
  - 新增 CoStrict AI 助理支援
  - 修復 Extend 模式下重建遺失的 openspec 範本檔
  - 修正誤判工具已配置消息
  - 改以變更 ID 作為標題備用，非 "Untitled Change"
  - 文件新增填寫專案層級上下文指引
  - 在 README 中新增 Crush 至支援 AI 工具列表

## 0.13.0

### 次要變更

- 668a125: 新增多款 AI 助理支援及增強驗證功能

  此版本新增多款 AI 編碼助理：

  - CodeBuddy Code — AI 編碼助手
  - CodeRabbit — AI 程式碼審查助手
  - Cline — 基於 Claude 的 CLI 助手
  - Crush AI — AI 助理平台
  - Auggie（Augment CLI） — 程式碼增強工具

  新功能：

  - 封存斜線指令支援參數以提供更靈活流程

  修正：

  - 差異規範驗證改為不區分大小寫標題、正確偵測空區段
  - 封存驗證正確尊重 --no-validate 旗標並忽略元資料

  文件改進：

  - 新增 VS Code 開發容器配置以簡化開發環境建置
  - 更新 AGENTS.md，明確標註變更 ID
  - 強化斜線指令文件，增加重新啟動說明

## 0.12.0

### 次要變更

- 082abb4: 新增斜線指令的工廠函式支援及非互動式初始化選項

  此版本新增兩項功能：

  - **斜線指令工廠函式**：斜線指令可定義為回傳指令物件的函式，實現動態指令配置
  - **非互動式初始化選項**：於 `openspec init` 新增 `--tools`、`--all-tools`、`--skip-tools` 旗標，方便 CI/CD 自動化初始化，同時兼容互動模式

## 0.11.0

### 次要變更

- 312e1d6: 新增 Amazon Q Developer CLI 整合。OpenSpec 現支援 Amazon Q Developer，能自動產生 `.amazonq/prompts/` 目錄下的提示檔，並允許用 Amazon Q 的 @ 語法呼叫 OpenSpec 斜線指令。

## 0.10.0

### 次要變更

- d7e0ce8: 改善初始化導引中 Enter 鍵的行為，使使用者能更自然地依序通過提示

## 0.9.2

### 修補變更

- 2ae0484: 修正跨平台路徑處理問題。此版本修正 joinPath 行為與斜線指令路徑解析，確保 OpenSpec 在所有平台正常運作。

## 0.9.1

### 修補變更

- 8210970: 修正 Windows 下選擇 Codex 整合時 OpenSpec 無法運作的問題。本次修正跨平台路徑處理與正規化，確保在 Windows 系統上正常執行。

## 0.9.0

### 次要變更

- efbbf3b: 新增 Codex 與 GitHub Copilot 斜線指令支援，含 YAML 前言及 $ARGUMENTS 佔位符

## 未發佈

### 次要變更

- 新增 GitHub Copilot 斜線指令支援。OpenSpec 現可將提示寫入 `.github/prompts/openspec-{proposal,apply,archive}.prompt.md` 檔案，包含 YAML 前言與 `$ARGUMENTS` 佔位符，且會於 `openspec update` 時重新整理。

## 0.8.1

### 修補變更

- d070d08: 修正 CLI 版本不一致問題，新增發行守門機制，檢查打包 tarball 的 `openspec --version` 輸出須與 package.json 一致。

## 0.8.0

### 次要變更

- c29b06d: 新增 Windsurf 支援。
- 新增 Codex 斜線指令支援。OpenSpec 現可將提示直接寫入 Codex 全域目錄（`~/.codex/prompts` 或 `$CODEX_HOME/prompts`），並於 `openspec update` 時刷新。

## 0.7.0

### 次要變更

- 新增 Kilo Code 原生工作流程整合，`openspec init` 與 `openspec update` 可管理 `.kilocode/workflows/openspec-*.md` 檔案。
- 始終產生管理型根目錄 `AGENTS.md` 交接範本，並在初始化與更新流程中重組 AI 工具提示，使指令文件保持一致。

## 0.6.0

### 次要變更

- 精簡產生的根代理說明為管理交接範本，並更新初始化與更新流程，使其安全刷新。

## 0.5.0

### 次要變更

- 實作第一階段端對端測試與跨平台 CI 品矩陣

  - 在 test/helpers/run-cli.ts 中新增共用 runCLI 輔助函式以便 spawn 測試
  - 建立 test/cli-e2e/basic.test.ts 涵蓋 help、version、validate 流程
  - 現有 CLI 執行測試改用 runCLI 輔助函式
  - 將 CI 品矩陣延展到 bash（Linux/macOS）與 pwsh（Windows）
  - 分離 PR 與 main 工作流程以優化反饋

### 修補變更

- 使套用指令更具體

  改善代理範本與斜線指令範本，使套用指令更具體且可操作。

- 文件：改善說明與清理

  - 文件新增 --yes 旗標於 archive 指令範本中
  - README 換用 Discord 徽章
  - 封存已完成變更以利組織管理

## 0.4.0

### 次要變更

- 新增 OpenSpec 變更提案，改進 CLI 並增強使用體驗
- 新增 Opencode 斜線指令支援，支援以 AI 駆動的開發工作流程

### 修補變更

- 新增文件改進，包括 archive 指令範本的 --yes 旗標與 Discord 徽章
- 修正 markdown 解析器中的換行符號正規化，支援 CRLF 格式

## 0.3.0

### 次要變更

- 強化 `openspec init`，支援 extend 模式、多工具選擇與互動式 `AGENTS.md` 設定器。

## 0.2.0

### 次要變更

- ce5cead: 
  - 新增 `openspec view` 儀表板，方便一覽規範數量與變更進度
  - 同步建立及更新 AI 斜線指令與重新命名為 `openspec/AGENTS.md` 的說明檔案
  - 移除已棄用的 `openspec diff` 指令，指引用戶改用 `openspec show`

## 0.1.0

### 次要變更

- 24b4866: 首次發行
