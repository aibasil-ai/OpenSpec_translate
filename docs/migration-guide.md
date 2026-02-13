# 遷移到 OPSX

本指南幫助您從舊版 OpenSpec 工作流程過渡到 OPSX。遷移過程設計得很順暢——您的現有工作會被保留，同時新系統提供更多彈性。

## 有哪些變動？

OPSX 取代了舊有的階段鎖定工作流程，改為靈活的基於行動的方法。關鍵改變如下：

| 項目 | 舊版 | OPSX |
|--------|--------|------|
| **指令** | `/openspec:proposal`、`/openspec:apply`、`/openspec:archive` | `/opsx:new`、`/opsx:continue`、`/opsx:apply` 及更多 |
| **工作流程** | 一次建立所有工件 | 可增量建立或一次建立全部，由您決定 |
| **回退流程** | 笨拙的階段閘門 | 自然回退—隨時更新任何工件 |
| **自訂化** | 固定結構 | 以架構定義，完全可自訂駭客 |
| **設定** | 使用帶標記的 `CLAUDE.md` 和 `project.md` | 乾淨的設定檔 `openspec/config.yaml` |

**理念轉變：** 工作不是線性的。OPSX 停止假裝它是。

---

## 開始前準備

### 您現有的工作是安全的

遷移程序設計時以保存現有內容為目標：

- **`openspec/changes/` 中的進行中更改** — 完全保留，您可以透過 OPSX 指令繼續操作。
- **已封存的更改** — 不受影響。歷史記錄保持完整。
- **`openspec/specs/` 中的主要規格** — 不受影響。這些是您的真實來源。
- **您在 CLAUDE.md、AGENTS.md 等檔案中的內容** — 保留。只會移除 OpenSpec 的標記區塊，您撰寫的內容皆保留。

### 會被移除的項目

只移除 OpenSpec 管理且被替換的檔案：

| 項目 | 原因 |
|------|-----|
| 舊版斜線指令目錄/檔案 | 被新技能系統替代 |
| `openspec/AGENTS.md` | 廢棄的工作流程觸發器 |
| `CLAUDE.md`、`AGENTS.md` 等中的 OpenSpec 標記 | 不再需要 |

**以工具區分的舊命令位置**（僅舉例，您的工具可能不同）：

- Claude Code：`.claude/commands/openspec/`
- Cursor：`.cursor/commands/openspec-*.md`
- Windsurf：`.windsurf/workflows/openspec-*.md`
- Cline：`.clinerules/workflows/openspec-*.md`
- Roo：`.roo/commands/openspec-*.md`
- GitHub Copilot：`.github/prompts/openspec-*.prompt.md`（僅限 IDE 擴充；Copilot CLI 不支援）
- 其他如 Augment、Continue、Amazon Q 等等

遷移時會自動檢測您配置的工具並清理其舊版檔案。

移除清單看起來很長，但這些都是 OpenSpec 原本建立的檔案，您的個人內容不會被刪除。

### 您需要注意的事項

有一個檔案需要手動遷移：

**`openspec/project.md`** — 此檔案不會自動刪除，因為它可能包含您寫入的專案上下文。請您：

1. 檢閱內容
2. 將有用的上下文移至 `openspec/config.yaml`（下方有指南）
3. 確認完成後刪除此檔

**為什麼會有這個改變：**

舊有的 `project.md` 是被動的——代理程式可能會讀，但也可能不讀或遺忘讀過的內容，導致可靠性不佳。

新的 `config.yaml` 內的上下文會**主動注入每一個 OpenSpec 計劃要求中**，這代表 AI 在建立工件時始終擁有完整且可靠的專案遵循規則與技術堆疊。

**權衡如下：**

由於上下文會注入每次請求，您會希望保持簡潔，專注於真正重要的資訊：
- 技術堆疊與重要慣例
- AI 需要知道的非顯而易見限制
- 以往經常被忽略的規則

不必追求完美。此處依然是學習階段，且我們會持續優化上下文注入的效果。

---

## 執行遷移

`openspec init` 與 `openspec update` 兩者都會偵測舊版檔案並引導您完成相同的清理過程。依情況使用其中一個即可：

### 使用 `openspec init`

如果您想新增工具或重新配置現有工具，請執行：

```bash
openspec init
```

init 指令會偵測舊版檔案並引導您完成清理：

```
升級到新 OpenSpec

OpenSpec 現在使用代理技能，這是跨編碼代理程式的新興標準。
這簡化了設定，同時保持原功能。

待移除檔案
無需保留用戶內容：
  • .claude/commands/openspec/
  • openspec/AGENTS.md

需更新檔案
會移除 OpenSpec 標記，保留您的內容：
  • CLAUDE.md
  • AGENTS.md

需您注意
  • openspec/project.md
    我們不會刪除此檔。它可能包含有用的專案上下文。

    新的 openspec/config.yaml 有一個 "context:" 區塊用於計劃上下文。
    它在每個 OpenSpec 請求中注入，比舊的 project.md 更可靠。

    請檢閱 project.md，將有用內容移至 config.yaml 的 context 區塊，
    並於準備好後刪除該檔。

? 是否升級並清理舊檔？ (Y/n)
```

**選擇是後會發生：**

1. 移除舊有斜線指令目錄
2. 移除 `CLAUDE.md`、`AGENTS.md` 等的 OpenSpec 標記（保留您的內容）
3. 刪除 `openspec/AGENTS.md`
4. 在 `.claude/skills/` 安裝新技能
5. 建立預設架構的 `openspec/config.yaml`

### 使用 `openspec update`

如果您只想遷移並升級現有工具到最新版，請執行：

```bash
openspec update
```

update 指令同樣偵測並清理舊檔，然後將技能刷新到最新版。

### 非互動式 / 持續整合環境

在自動化腳本中使用：

```bash
openspec init --force --tools claude
```

`--force` 標記將跳過提示並自動接受清理。

---

## 將 project.md 遷移到 config.yaml

舊版的 `openspec/project.md` 是自由格式的 Markdown 用來記錄專案上下文。新版的 `openspec/config.yaml` 結構化且—最重要的是—**會注入到每次計劃請求中**，以確保 AI 在操作時總是帶有專案慣例。

### 舊版範例（project.md）

```markdown
# 專案上下文

這是一個使用 React 和 Node.js 的 TypeScript 單體倉庫。
我們使用 Jest 做測試並嚴格遵守 ESLint 規則。
API 採用 RESTful，並記錄在 docs/api.md。

## 規範

- 所有公開 API 必須維持向後相容
- 新功能必須包含測試
- 規格採用 Given/When/Then 格式
```

### 新版範例（config.yaml）

```yaml
schema: spec-driven

context: |
  技術堆疊：TypeScript、React、Node.js
  測試：Jest 搭配 React Testing Library
  API：RESTful，文件在 docs/api.md
  我們維持所有公開 API 的向後相容性

rules:
  proposal:
    - 包含風險變更的回滾計劃
  specs:
    - 情境採用 Given/When/Then 格式
    - 參考既有模式，避免隨意發明
  design:
    - 複雜流程需包含序列圖
```

### 主要差異比較

| project.md | config.yaml |
|------------|-------------|
| 自由格式 Markdown | 結構化的 YAML |
| 一大段純文字 | 區分上下文與每類工件規則 |
| 不明確何時使用 | 上下文注入所有工件，規則只在相關工件注入 |
| 沒有架構選擇 | 明確的 `schema:` 預設工作流程 |

### 何時保留、何時捨棄

遷移時務必選擇性保留。問問自己：「AI 真的需要這份資訊在*每個*計劃請求嗎？」

**適合放入 `context:` 的資訊**
- 技術堆疊（語言、框架、資料庫）
- 重要架構模式（單體倉庫、微服務等）
- 不明顯的限制（「我們不能用 X 函式庫，因為……」）
- 常被忽略的關鍵慣例

**應放入 `rules:` 的資訊**
- 特定工件格式規定（「規格中使用 Given/When/Then」）
- 評審準則（「提案必須含回滾方案」）
- 這些只會注入對應工件，保持其他請求精簡

**整體可不放的**
- AI 已經知道的一般最佳實務
- 可簡化的冗長說明
- 與當前工作無關的歷史背景

### 遷移步驟

1. **建立 config.yaml**（如果尚未由 init 建立）：
   ```yaml
   schema: spec-driven
   ```
2. **加入您的上下文**（保持簡潔，因為每次請求都會注入）：
   ```yaml
   context: |
     這裡放您的專案背景。
     請專注於 AI 真正需要知道的事項。
   ```
3. **加入各工件規則**（選用）：
   ```yaml
   rules:
     proposal:
       - 您的提案專用指導
     specs:
       - 您的規格撰寫規則
   ```
4. **完成移轉後刪除 project.md**

**不必過度思考。** 先從必要資訊開始，逐步調整。如果發現 AI 遺漏了重要資訊就加上去；若上下文顯得冗長就精簡。這是一份活文件。

### 需要協助？使用以下提示詞

若不確定如何精煉 project.md，請向 AI 助理詢問：

```
我正在將 OpenSpec 舊版的 project.md 遷移到新格式的 config.yaml。

這是我目前的 project.md：
[貼上您的 project.md 內容]

請幫我建立一份 config.yaml，包含：
1. 精簡的 `context:` 區塊（此區塊會注入每次規劃請求，要簡潔明確，焦點放在技術堆疊、重要限制，以及過去常被忽略的慣例）
2. `rules:` （如有需要，可針對特定工件給出規則，如「規格中用 Given/When/Then」只放在 specs 規則裡，而非全局上下文）

請刪除所有一般 AI 已知的內容。務求簡短有力。
```

AI 將協助您區分必須與可捨棄的項目。

---

## 新指令總覽

遷移後，您將有 9 個 OPSX 指令，取代舊有 3 個：

| 指令 | 功能說明 |
|---------|---------|
| `/opsx:explore` | 以無結構方式思考點子 |
| `/opsx:new` | 開始新更改 |
| `/opsx:continue` | 按階段依序建立下一個工件（一個一個） |
| `/opsx:ff` | 快速前進，一次建立所有規劃工件 |
| `/opsx:apply` | 從 tasks.md 實作任務 |
| `/opsx:verify` | 驗證實作符合規格 |
| `/opsx:sync` | 預覽規格合併（可選，存檔提示用） |
| `/opsx:archive` | 完成並封存更改 |
| `/opsx:bulk-archive` | 一次封存多個更改 |

### 舊版指令對應表

| 舊版 | OPSX 對應 |
|--------|-----------------|
| `/openspec:proposal` | `/opsx:new` → `/opsx:ff` |
| `/openspec:apply` | `/opsx:apply` |
| `/openspec:archive` | `/opsx:archive` |

### 新功能重點

**細粒度工件建立：**
```
/opsx:continue
```
會依賴關係一次建立一個工件，方便您逐步審查。

**探索模式：**
```
/opsx:explore
```
在正式開始更改前，用來與夥伴思考點子。

---

## 理解新架構

### 從階段鎖定轉換為靈活行動

舊工作流程強制線性推進：

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   規劃階段   │ ───► │ 實作階段     │ ───► │ 封存階段     │
└──────────────┘      └──────────────┘      └──────────────┘

如果你在實作階段發現設計錯誤？
不好意思，階段閘門不容許回頭。
```

OPSX 改用行動，而非階段：

```
         ┌───────────────────────────────────────────────┐
         │               行動（非階段）                   │
         │                                               │
         │     new ◄──► continue ◄──► apply ◄──► archive │
         │      │          │           │             │   │
         │      └──────────┴───────────┴─────────────┘   │
         │                    任意順序                    │
         └───────────────────────────────────────────────┘
```

### 依賴圖

工件形成有向圖，依賴是觸發條件，不是封鎖閘門：

```
                        proposal
                       （根節點）
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
           specs                       design
        （需求：                     （需求：
         proposal）                   proposal）
              │                           │
              └─────────────┬─────────────┘
                            │
                            ▼
                         tasks
                     （需求：
                     specs、design）
```

當您執行 `/opsx:continue`，系統會檢查哪些工件已準備好，並提示下一個要建立的工件。您也可以按任意順序建立多個已準備工件。

### 技能（Skills） vs 指令（Commands）

舊系統採用特定工具的指令檔案：

```
.claude/commands/openspec/
├── proposal.md
├── apply.md
└── archive.md
```

OPSX 採用新興的**技能標準**：

```
.claude/skills/
├── openspec-explore/SKILL.md
├── openspec-new-change/SKILL.md
├── openspec-continue-change/SKILL.md
├── openspec-apply-change/SKILL.md
└── ...
```

技能在多種 AI 編碼工具間都被識別，且提供更豐富的元資料。

---

## 繼續進行中的更改

您目前進行中的更改能無縫配合 OPSX 指令。

**有舊工作流程的進行中更改？**

```
/opsx:apply add-my-feature
```

OPSX 會讀取現有工件，接續未完成部分。

**想新增更多工件？**

```
/opsx:continue add-my-feature
```

會根據現有狀態顯示可建立的下一個工件。

**想查詢狀態？**

```bash
openspec status --change add-my-feature
```

---

## 新設定系統

### config.yaml 結構

```yaml
# 必填：新更改的預設架構
schema: spec-driven

# 選填：專案上下文（最大 50KB）
# 注入所有工件的指令中
context: |
  您的專案背景、技術堆疊、
  慣例與限制。

# 選填：各工件個別規則
# 僅注入匹配工件
rules:
  proposal:
    - 包含回滾計劃
  specs:
    - 使用 Given/When/Then 格式
  design:
    - 記錄備援策略
  tasks:
    - 將任務拆解成不超過 2 小時的區塊
```

### 架構解析順序

判斷要用哪個架構時，OPSX 會依序檢查：

1. CLI 旗標：`--schema <名稱>`（優先最高）
2. 變更目錄中的 `.openspec.yaml` 描述
3. 專案設定：`openspec/config.yaml`
4. 預設架構：`spec-driven`

### 可用架構

| 架構 | 工件 | 適用場景 |
|--------|-----------|----------|
| `spec-driven` | proposal → specs → design → tasks | 大多數專案 |

列出所有可用架構：

```bash
openspec schemas
```

### 自訂架構

建立您自己的工作流程：

```bash
openspec schema init my-workflow
```

或複製現有架構後修改：

```bash
openspec schema fork spec-driven my-workflow
```

詳情請參考 [自訂化](customization.md)。

---

## 疑難排解

### 「非互動模式偵測到舊檔」

您在 CI 或非互動環境執行。請使用：

```bash
openspec init --force
```

### 遷移後指令未出現

重啟您的 IDE。技能會於啟動時被偵測。

### 「規則內未知的工件 ID」

請確認您的 `rules:` 鍵值與架構中定義的工件 ID 匹配：

- **spec-driven**：`proposal`, `specs`, `design`, `tasks`

執行此指令查看有效工件 ID：

```bash
openspec schemas --json
```

### 設定未作用

1. 確認檔案位置為 `openspec/config.yaml`（非 `.yml`）
2. 檢查 YAML 語法正確
3. 設定修改馬上生效，無需重啟

### project.md 未遷移

系統會保留 `project.md` 檔，以免不慎刪除您自訂的內容。請手動檢查，將有用部分移至 `config.yaml`，再刪除。

### 想先看會被清理哪些檔案？

執行 init 並拒絕清理提示，即可看到完整偵測概要，且不會產生任何變更。

---

## 快速參考

### 遷移後檔案結構

```
project/
├── openspec/
│   ├── specs/                    # 未變更
│   ├── changes/                  # 未變更
│   │   └── archive/              # 未變更
│   └── config.yaml               # 新增：專案設定檔
├── .claude/
│   └── skills/                   # 新增：OPSX 技能
│       ├── openspec-explore/
│       ├── openspec-new-change/
│       └── ...
├── CLAUDE.md                     # 移除 OpenSpec 標記，保留內容
└── AGENTS.md                     # 移除 OpenSpec 標記，保留內容
```

### 哪些東西消失了

- `.claude/commands/openspec/` — 改由 `.claude/skills/` 取代
- `openspec/AGENTS.md` — 廢棄
- `openspec/project.md` — 請遷移到 `config.yaml`，完成後刪除
- `CLAUDE.md`、`AGENTS.md` 等中 OpenSpec 標記區塊

### 指令速查表

```
/opsx:new          啟動更改
/opsx:continue     建立下一工件
/opsx:ff           一次建立所有規劃工件
/opsx:apply        執行任務
/opsx:archive      完成並封存
```

---

## 尋求協助

- **Discord**: [discord.gg/YctCnvvshC](https://discord.gg/YctCnvvshC)
- **GitHub Issues**: [github.com/Fission-AI/OpenSpec/issues](https://github.com/Fission-AI/OpenSpec/issues)
- **文件**: [docs/opsx.md](opsx.md) 獲取完整 OPSX 參考說明