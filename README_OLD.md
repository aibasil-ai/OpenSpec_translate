<p align="center">
  <a href="https://github.com/Fission-AI/OpenSpec">
    <picture>
      <source srcset="assets/openspec_pixel_dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset="assets/openspec_pixel_light.svg" media="(prefers-color-scheme: light)">
      <img src="assets/openspec_pixel_light.svg" alt="OpenSpec logo" height="64">
    </picture>
  </a>
  
</p>
<p align="center">專為 AI 程式輔助打造的規格驅動開發。</p>
<p align="center">
  <a href="https://github.com/Fission-AI/OpenSpec/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Fission-AI/OpenSpec/actions/workflows/ci.yml/badge.svg" /></a>
  <a href="https://www.npmjs.com/package/@fission-ai/openspec"><img alt="npm version" src="https://img.shields.io/npm/v/@fission-ai/openspec?style=flat-square" /></a>
  <a href="https://nodejs.org/"><img alt="node version" src="https://img.shields.io/node/v/@fission-ai/openspec?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" /></a>
  <a href="https://conventionalcommits.org"><img alt="Conventional Commits" src="https://img.shields.io/badge/Conventional%20Commits-1.0.0-yellow.svg?style=flat-square" /></a>
  <a href="https://discord.gg/YctCnvvshC"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white&style=flat-square" /></a>
</p>

<p align="center">
  <img src="assets/openspec_dashboard.png" alt="OpenSpec dashboard preview" width="90%">
</p>

<p align="center">
  追蹤 <a href="https://x.com/0xTab">@0xTab on X</a> 以獲取最新訊息 · 加入 <a href="https://discord.gg/YctCnvvshC">OpenSpec Discord</a> 尋求幫助及提問。
</p>

<p align="center">
  <sub>🧪 <strong>新功能：</strong> <a href="docs/opsx.md">OPSX 工作流程</a> — 架構驅動、可自訂、靈活流暢。無需修改程式碼即可迭代工作流程。</sub>
</p>

# OpenSpec

OpenSpec 以規格驅動開發促使人類與 AI 程式編輯助手達成共識，先同意要建置的內容，再開始編寫代碼。**無需 API 金鑰。**

## 為什麼選擇 OpenSpec？

AI 編程助手功能強大，但當需求散落在聊天記錄中往往難以預測。OpenSpec 加入輕量的規格工作流程，在實作前鎖定意圖，確保輸出可預期且可審核。

主要成果：
- 人類與 AI 利害關係者在工作開始前先對規格達成共識。
- 結構化的變更資料夾（提案、任務、規格更新）使範圍明確且可稽核。
- 共享可見性，了解待審議、進行中及已封存的內容。
- 支援你現有的 AI 工具：就近使用本地斜線指令，其他場合使用上下文規則。

## OpenSpec 一覽比較

- **輕量簡潔**：簡單工作流程、無需 API 金鑰、最小設定。
- **優先支援棕地專案**：適用於 0→1 之外的專案。OpenSpec 將真實狀態與提案分開，`openspec/specs/`（現有真實規格）與 `openspec/changes/`（提案更新），讓跨多功能差異清晰可控。
- **變更追蹤**：提案、任務與規格差異共存，封存則合併核准的更新回規格。
- **與 spec-kit 及 Kiro 比較**：這兩者適合全新功能（0→1），OpenSpec 更擅長修改既有行為（1→n），尤其跨多規格更新。

詳細比較請參考[OpenSpec 比較](#how-openspec-compares)。

## 運作方式

```
┌────────────────────┐
│ 草擬變更           │
│ 提案               │
└────────┬───────────┘
         │ 與 AI 分享意圖
         ▼
┌────────────────────┐
│ 審查與對齊         │
│（編輯規格／任務）  │◀──── 回饋迴圈 ──────┐
└────────┬───────────┘                       │
         │ 核准計畫                         │
         ▼                                  │
┌────────────────────┐                      │
│ 實作任務           │──────────────────────┘
│（AI 編寫程式碼）   │
└────────┬───────────┘
         │ 交付變更
         ▼
┌────────────────────┐
│ 封存並更新         │
│ 規格（真實資料）   │
└────────────────────┘

1. 草擬捕捉你想要的規格更新提案。
2. 與 AI 輔助共同審查提案直到一致。
3. 實作依照核准規格的任務。
4. 封存變更，將核准更新合併回真實規格。
```

## 開始使用

### 支援的 AI 工具

<details>
<summary><strong>原生斜線指令</strong>（點擊展開）</summary>

這些工具內建 OpenSpec 指令，使用時會提示選擇 OpenSpec 整合。

| 工具               | 指令                                                                                      |
|--------------------|-----------------------------------------------------------------------------------------|
| **Amazon Q Developer** | `@openspec-proposal`、`@openspec-apply`、`@openspec-archive`（`.amazonq/prompts/`）          |
| **Antigravity**     | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.agent/workflows/`）            |
| **Auggie (Augment CLI)** | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.augment/commands/`）         |
| **Claude Code**     | `/openspec:proposal`、`/openspec:apply`、`/openspec:archive`                                 |
| **Cline**           | 工作流程路徑 `.clinerules/workflows/` 目錄（`.clinerules/workflows/openspec-*.md`）          |
| **CodeBuddy Code (CLI)** | `/openspec:proposal`、`/openspec:apply`、`/openspec:archive`（`.codebuddy/commands/`） — 參考 [docs](https://www.codebuddy.ai/cli) |
| **Codex**           | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（全域：`~/.codex/prompts`，自動安裝） |
| **Continue**        | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.continue/prompts/`）             |
| **CoStrict**        | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.cospec/openspec/commands/`） — 參考 [docs](https://costrict.ai)     |
| **Crush**           | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.crush/commands/openspec/`）        |
| **Cursor**          | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`                                   |
| **Factory Droid**   | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.factory/commands/`）              |
| **Gemini CLI**      | `/openspec:proposal`、`/openspec:apply`、`/openspec:archive`（`.gemini/commands/openspec/`）        |
| **GitHub Copilot**  | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.github/prompts/`）                |
| **iFlow (iflow-cli)** | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.iflow/commands/`）               |
| **Kilo Code**       | `/openspec-proposal.md`、`/openspec-apply.md`、`/openspec-archive.md`（`.kilocode/workflows/`）   |
| **OpenCode**        | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`                                   |
| **Qoder**           | `/openspec:proposal`、`/openspec:apply`、`/openspec:archive`（`.qoder/commands/openspec/`） — 參考 [docs](https://qoder.com)       |
| **Qwen Code**       | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.qwen/commands/`）                 |
| **RooCode**         | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.roo/commands/`）                  |
| **Windsurf**        | `/openspec-proposal`、`/openspec-apply`、`/openspec-archive`（`.windsurf/workflows/`）             |

Kilo Code 會自動偵測團隊工作流程。將產生的檔案置於 `.kilocode/workflows/`，並可於命令面板使用 `/openspec-proposal.md`、`/openspec-apply.md` 或 `/openspec-archive.md` 觸發。

</details>

<details>
<summary><strong>AGENTS.md 相容</strong>（點擊展開）</summary>

這些工具會自動讀取 `openspec/AGENTS.md` 中的工作流程指令。如需要提醒，請告知使用 OpenSpec 流程。了解更多 [AGENTS.md 規範](https://agents.md/)。

| 工具             |
|------------------|
| Amp • Jules • 其他 |

</details>

### 安裝與初始化

#### 先決條件
- **Node.js >= 20.19.0** — 確認版本：`node --version`

#### 步驟 1: 全域安裝 CLI

**方案 A：使用 npm**

```bash
npm install -g @fission-ai/openspec@latest
```

確認安裝版本：
```bash
openspec --version
```

**方案 B：使用 Nix（NixOS 和 Nix 套件管理器）**

直接執行 OpenSpec 無需安裝：
```bash
nix run github:Fission-AI/OpenSpec -- init
```

或者安裝至個人環境：
```bash
nix profile install github:Fission-AI/OpenSpec
```

或在 `flake.nix` 裡新增開發環境：
```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    openspec.url = "github:Fission-AI/OpenSpec";
  };

  outputs = { nixpkgs, openspec, ... }: {
    devShells.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.mkShell {
      buildInputs = [ openspec.packages.x86_64-linux.default ];
    };
  };
}
```

確認安裝版本：
```bash
openspec --version
```

#### 步驟 2: 在專案中初始化 OpenSpec

切換至專案目錄：
```bash
cd my-project
```

執行初始化：
```bash
openspec init
```

**初始化時會發生的事：**
- 你會選擇任何原生支援的 AI 工具（Claude Code、CodeBuddy、Cursor、OpenCode、Qoder 等）；其他輔助工具則共用 `AGENTS.md` 樣板
- OpenSpec 會自動為所選工具配置斜線指令，且在專案根目錄寫入可管理的 `AGENTS.md`
- `openspec/` 資料夾結構會新增至你的專案

**設定完成後：**
- 主要 AI 工具可直接觸發 `/openspec` 相關工作流程，無須額外設定
- 執行 `openspec list` 查看設定狀態及目前活動變更
- 若輔助工具未立即顯示斜線指令，請重啟。斜線指令於啟動時載入，重啟確保可見

### 選擇性：填充專案上下文

完成 `openspec init` 後，你會收到建議用語幫助填寫專案上下文：

```text
填充你的專案上下文：
「請閱讀 openspec/project.md，幫我補充關於我的專案、技術棧和約定的細節」
```

你可利用 `openspec/project.md` 定義專案層級的約定、標準、架構模式，以及所有變更需遵守的指引。

### 建立你的第一個變更

以下是一個真實範例，展示完整的 OpenSpec 工作流程。適用所有 AI 工具，原生斜線指令的工具可自動使用快速指令。

#### 1. 草擬提案
先請 AI 創建一份變更提案：

```text
你：建立 OpenSpec 變更提案，新增按角色與團隊篩選的個人資料搜尋功能
     （含斜線指令工具快捷鍵：/openspec:proposal Add profile search filters）

AI：我將建立新增個人資料篩選的 OpenSpec 變更提案。
    *建立 openspec/changes/add-profile-filters/，內含 proposal.md、tasks.md、規格差異。*
```

#### 2. 驗證與審查
確認變更資料夾已建立，並審查提案內容：

```bash
$ openspec list                             # 確認變更資料夾存在
$ openspec validate add-profile-filters     # 驗證規格格式
$ openspec show add-profile-filters         # 查看提案、任務與規格差異
```

#### 3. 精煉規格
反覆調整規格使其符合需求：

```text
你：你可以幫我加上角色和團隊篩選的接受標準嗎？

AI：我將更新規格差異，加入角色和團隊篩選的相關情境。
    *編輯 openspec/changes/add-profile-filters/specs/profile/spec.md 和 tasks.md。*
```

#### 4. 實作變更
規格確認無誤，開始實作：

```text
你：規格看起來沒問題了，開始實作這個變更吧。
     （斜線指令快捷鍵：/openspec:apply add-profile-filters）

AI：我會依序完成 add-profile-filters 中的任務。
    *根據 openspec/changes/add-profile-filters/tasks.md 執行實作*
    *標示任務完成：任務 1.1 ✓，任務 1.2 ✓，任務 2.1 ✓...*
```

#### 5. 封存已完成的變更
實作完畢後，封存變更：

```text
AI：所有任務完成，實作已就緒。

你：請封存這個變更。
     （斜線指令快捷鍵：/openspec:archive add-profile-filters）

AI：我將封存 add-profile-filters 變更。
    *執行：openspec archive add-profile-filters --yes*
     ✓ 變更封存成功。規格已更新，準備開展下一個功能！
```

或者自行在終端執行：
```bash
$ openspec archive add-profile-filters --yes  # 直接封存完成變更，無需互動
```

**備註：** 支援原生斜線指令的工具（Claude Code、CodeBuddy、Cursor、Codex、Qoder、RooCode）皆可使用上述快捷指令。其他工具則用自然語言要求「建立 OpenSpec 提案」、「套用 OpenSpec 變更」或「封存變更」即可。

## 指令參考

```bash
openspec list               # 查看目前啟用中的變更資料夾
openspec view               # 互動式規格及變更總覽面板
openspec show <change>      # 顯示變更細節（提案、任務、規格更新）
openspec validate <change>  # 驗證規格格式與結構
openspec archive <change> [--yes|-y]   # 封存完成變更至 archive/（加 --yes 可跳過互動）
```

## 範例：AI 如何建立 OpenSpec 檔案

當你請 AI 助手「新增雙因素認證」功能時，它會建立：

```
openspec/
├── specs/
│   └── auth/
│       └── spec.md           # 目前的認證規格（若已有）
└── changes/
    └── add-2fa/              # AI 建立整個變更結構
        ├── proposal.md       # 變更原因與內容說明
        ├── tasks.md          # 實作待辦事項清單
        ├── design.md         # 技術決策（選填）
        └── specs/
            └── auth/
                └── spec.md   # 顯示新增內容的差異檔
```

### AI 生成的規格（產生於 `openspec/specs/auth/spec.md`）：

```markdown
# 認證規格

## 目的
身份驗證與會話管理。

## 需求
### 需求：使用者身份驗證
系統必須在成功登入後發出 JWT。

#### 情境：有效的憑證
- 當使用者提交有效憑證時
- 系統應返回 JWT
```

### AI 生成的變更差異（產生於 `openspec/changes/add-2fa/specs/auth/spec.md`）：

```markdown
# 認證變更差異

## 新增需求
### 需求：雙因素認證
系統登入時必須啟用第二因素驗證。

#### 情境：需 OTP 驗證
- 當使用者提交有效憑證時
- 系統應要求 OTP 挑戰
```

### AI 生成的任務清單（產生於 `openspec/changes/add-2fa/tasks.md`）：

```markdown
## 1. 資料庫設置
- [ ] 1.1 新增 OTP 金鑰欄位至 users 表
- [ ] 1.2 建立 OTP 驗證日誌資料表

## 2. 後端實作
- [ ] 2.1 新增 OTP 產生端點
- [ ] 2.2 修改登入流程以要求 OTP
- [ ] 2.3 新增 OTP 驗證端點

## 3. 前端更新
- [ ] 3.1 建立 OTP 輸入元件
- [ ] 3.2 更新登入流程 UI
```

**重要說明：** 這些檔案不用你手動撰寫，AI 會依據需求與現有程式碼庫自動產生。

## 了解 OpenSpec 檔案

### 差異格式 (Delta Format)

差異為展示規格如何變更的「補丁」：

- **`## ADDED Requirements`** - 新增功能
- **`## MODIFIED Requirements`** - 變更功能（需包含完整更新文字）
- **`## REMOVED Requirements`** - 棄用功能

**格式要求：**
- 使用 `### Requirement: <名稱>` 作為標題
- 每個需求至少需包含一個 `#### Scenario:` 區塊
- 需求文字需包含 SHALL/MUST 之類的要求詞

## OpenSpec 比較

### 與 spec-kit 比較
OpenSpec 採用雙資料夾架構（`openspec/specs/` 為現有真實資料，`openspec/changes/` 供提案更新），將狀態與差異分離。適合修改既有功能或跨多規格更新；spec-kit 適合新建功能（0→1），但對跨規格調整和持續演進提供的結構較少。

### 與 Kiro.dev 比較
OpenSpec 將一項功能的所有變更集中於一個資料夾 (`openspec/changes/feature-name/`)，便於追蹤相關規格、任務與設計；Kiro 則將更新分散在多個規格資料夾，使功能追蹤較為困難。

### 與無規格比較
無規格時，AI 程式輔助依模糊指令產出程式碼，常常遺漏需求或加入不必要功能。OpenSpec 透過先達成行為共識，帶來更高可預測性。

## 團隊採用流程

1. **初始化 OpenSpec** — 在你的存放庫執行 `openspec init`。
2. **從新功能開始** — 請 AI 將即將進行的工作以變更提案形式記錄。
3. **逐步成長** — 每一次變更封存後建立活躍的規格，為系統撰寫紀錄。
4. **保持彈性** — 團隊成員可以使用 Claude Code、CodeBuddy、Cursor 或任何支援 AGENTS.md 的工具，共用相同規格。

當團隊有人切換工具時，執行 `openspec update` 以更新 AI 指示及斜線指令綁定。

## 更新 OpenSpec

1. **升級套件**
   ```bash
   npm install -g @fission-ai/openspec@latest
   ```
2. **刷新助理指令**
   - 在每個專案中執行 `openspec update`，重新產生 AI 指引並確保最新斜線指令生效。

## 實驗性功能

<details>
<summary><strong>🧪 OPSX：靈活、迭代工作流程</strong>（僅限 Claude Code）</summary>

**產生原因：**
- 標準工作流程設定死板 — 無法自行微調指令或自訂
- 當 AI 輸出不佳時，無法自行優化提示詞
- 同一流程適用所有人，無法配合團隊工作習慣

**差異點：**
- **可自訂** — 直接編輯範本與架構，立即測試且無須重建
- **細緻控制** — 每個產物都有獨立指令，可單獨調整測試
- **高度客製化** — 定義自訂工作流程、產物與依賴關係
- **流暢無阻** — 無階段分隔，可隨時更新任一產物

```
流程可自由循環：

  proposal ──→ specs ──→ design ──→ tasks ──→ implement
     ▲           ▲          ▲                    │
     └───────────┴──────────┴────────────────────┘
```

| 指令          | 功能                 |
|---------------|----------------------|
| `/opsx:new`   | 開啟新變更            |
| `/opsx:continue` | 根據已完成狀態創建下一產物 |
| `/opsx:ff`    | 快速前進，同步所有規劃產物   |
| `/opsx:apply` | 實作任務，同時更新產物       |
| `/opsx:archive` | 變更完成後封存            |

**設定方式：** `openspec experimental`

[完整文件 →](docs/opsx.md)

</details>

<details>
<summary><strong>遙測資料</strong> – OpenSpec 收集匿名使用統計（可選擇關閉：<code>OPENSPEC_TELEMETRY=0</code>）</summary>

我們僅收集指令名稱與版本，用以了解使用情況。無參數、路徑、內容或個資，CI 環境中自動停用。

**關閉收集：** `export OPENSPEC_TELEMETRY=0` 或 `export DO_NOT_TRACK=1`

</details>

## 貢獻方式

- 安裝依賴：`pnpm install`
- 編譯：`pnpm run build`
- 測試：`pnpm test`
- 本地開發 CLI：`pnpm run dev` 或 `pnpm run dev:cli`
- 遵從慣例提交（單行式）：`type(scope): subject`

<details>
<summary><strong>維護者與顧問</strong></summary>

請參閱 [MAINTAINERS.md](MAINTAINERS.md) 獲得核心維護者及顧問名單。

</details>

## 授權

MIT