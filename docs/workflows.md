# 工作流程

本指南涵蓋 OpenSpec 常見的工作流程模式以及何時使用各種模式。欲了解基本設定，請參見 [入門指南](getting-started.md)。欲查閱指令說明，請參見 [指令](commands.md)。

## 哲學：動作，而非階段

傳統工作流程強制你依序經過階段：規劃、實作、完成。但真實工作不會那麼井然有序。

OPSX 採用不同方式：

```text
傳統（階段鎖定）：

  規劃 ────────► 實作 ────────► 完成
      │                    │
      │   「無法回頭」      │
      └────────────────────┘

OPSX（流動動作）：

  提案 ──► 規格 ──► 設計 ──► 任務 ──► 實作
```

**核心原則：**

- **以動作取代階段** — 指令是你可以執行的動作，而非困住你的階段
- **相依關係是使能者** — 它們顯示可能性，而非下一步必要條件

> **客製化：** OPSX 工作流程由定義產物序列的 schema 驅動。詳見 [客製化](customization.md) 了解如何創建自訂 schema。

## 工作流程模式

### 快速功能（Quick Feature）

當你已知道要做什麼並且只想快速執行：

```text
/opsx:new ──► /opsx:ff ──► /opsx:apply ──► /opsx:verify ──► /opsx:archive
```

**範例對話：**

```text
你：/opsx:new add-logout-button

AI：  已建立 openspec/changes/add-logout-button/
      準備建立：proposal

你：/opsx:ff

AI：  建立所有規劃產物中…
      ✓ proposal.md
      ✓ specs/
      ✓ design.md
      ✓ tasks.md
      準備實作！

你：/opsx:apply

AI：  執行任務中…
      ✓ 在標頭新增登出按鈕
      ✓ 實作清除會話
      ✓ 新增確認對話框
      任務全部完成！

你：/opsx:archive

AI：  ✓ 合併規格
      ✓ 封存變更
```

**適合：** 小型至中型功能、錯誤修正、直接修改。

### 探索式（Exploratory）

當需求不明確或需要先調查：

```text
/opsx:explore ──► /opsx:new ──► /opsx:continue ──► ... ──► /opsx:apply
```

**範例對話：**

```text
你：/opsx:explore

AI：  想探索什麼主題？

你：我想改善頁面載入效能，但不確定瓶頸在哪。

AI：  讓我幫你調查…
      [分析打包大小、確認緩慢查詢、檢視組件渲染模式]

      找到三大瓶頸：
      1. 大型未優化圖片
      2. ProductList 中同步資料擷取
      3. 來自上下文變更的重渲染

      想先處理哪個？

你：我們先解決資料擷取問題。

你：/opsx:new optimize-product-list-fetching

AI：  已建立變更。準備建立：proposal

你：/opsx:continue

AI：  根據探索結果建立提案…
      [撰寫包含調查見解的提案]

      準備建立：specs、design
      想先建立哪個？

你：/opsx:continue

AI：  正在建立 specs…
```

**適合：** 效能優化、除錯、架構決策、不明需求。

### 平行變更（Parallel Changes）

同時處理多個變更：

```text
變更 A：/opsx:new ──► /opsx:ff ──► /opsx:apply （進行中）
                                             │
                                        切換上下文
                                             │
變更 B：/opsx:new ──► /opsx:ff ──────► /opsx:apply
```

**範例對話：**

```text
你：我正在做 add-dark-mode，結果被迫切去修錯一個問題。

你：/opsx:new fix-login-redirect

AI：  已建立 openspec/changes/fix-login-redirect/

你：/opsx:ff

AI：  ✓ 已建立規劃產物

你：/opsx:apply

AI：  正在處理 fix-login-redirect…
      [實作修正]
      任務全部完成！

你：/opsx:archive

AI：  ✓ 已封存 fix-login-redirect

你：回到 dark mode 繼續

你：/opsx:apply add-dark-mode

AI：  繼續執行 add-dark-mode…
      接續任務 2.3：更新 Header…
```

**適合：** 多重工作線程、緊急中斷、團隊協作。

當你有多個完成的變更時，可用 `/opsx:bulk-archive` 批次封存：

```text
你：/opsx:bulk-archive

AI：  找到 3 個已完成的變更：
      - add-dark-mode（任務全部完成）
      - fix-login-redirect（任務全部完成）
      - update-footer（任務全部完成）

      正在檢查規格衝突…
      ⚠ add-dark-mode 與 update-footer 都修改 specs/ui/

      正在檢查程式碼庫以釐清…
      兩個變更均已實作。將依時間順序套用。

      是否封存這 3 個變更？

你：是

AI：  ✓ 封存 add-dark-mode
      ✓ 封存 fix-login-redirect
      ✓ 封存 update-footer
      規格依序合併：add-dark-mode → update-footer
```

批次封存會偵測多個變更修改相同規格並透過檢查實作狀況解決衝突。

### 完成變更

建議的完成流程：

```text
/opsx:apply ──► /opsx:verify ──► /opsx:archive
                    │                 │
              驗證實作           提示同步（必要時）
```

#### 驗證：檢查你的工作

`/opsx:verify` 針對產物驗證實作，涵蓋三大面向：

```text
你：/opsx:verify

AI：  驗證 add-auth…

     完整性
     ✓ tasks.md 中 12 項任務皆已完成
     ✓ specs 中所有需求皆有對應程式碼
     ⚠ 未測試情境「非活動後會話逾時」

     正確性
     ✓ 實作符合規格意圖
     ✓ 處理場景中的邊緣案例
     ✓ 錯誤狀態與規格定義相符

     一致性
     ✓ 設計決策反映於程式結構
     ✓ 命名規則符合 design.md
     ⚠ 設計提到「事件驅動」，但實作採用輪詢

     摘要
     ─────────────────────────────
     重大問題：0
     警告：2
     可封存：是（有警告）

     建議：
     1. 新增 session timeout 測試
     2. 考慮按照設計改為事件驅動，或更新 design.md
```

**驗證範圍：**

| 面向 | 檢查內容 |
|-----------|------------------|
| 完整性 | 所有任務完成，所有需求已實作，涵蓋場景 |
| 正確性 | 實作符合規格意向，處理邊緣情況 |
| 一致性 | 設計決策反映於程式，模式一致 |

驗證不會阻止封存，但會提醒你可能想先處理的問題。

#### 封存：變更收尾

`/opsx:archive` 完成變更並移至封存：

```text
你：/opsx:archive

AI：  封存 add-auth…

     產物狀態：
     ✓ proposal.md 存在
     ✓ specs/ 存在
     ✓ design.md 存在
     ✓ tasks.md 存在（12/12 任務完成）

     差異規格：尚未同步至 main
     → 是否現在同步？

你：是

AI：  ✓ 已同步規格到 openspec/specs/auth/spec.md
      ✓ 移至 openspec/changes/archive/2025-01-24-add-auth/

      變更封存成功。
```

封存會在規格未同步時提示，不會阻止尚未完成所有任務，但會發出警告。

## 何時使用何種指令

### `/opsx:ff` 與 `/opsx:continue` 差異

| 情境 | 使用指令 |
|-----------|-----|
| 需求明確，準備開發 | `/opsx:ff` |
| 探索中，想逐步檢視 | `/opsx:continue` |
| 想先反覆修改提案再做規格 | `/opsx:continue` |
| 時間緊迫，要快速進行 | `/opsx:ff` |
| 需求複雜，想要掌控細節 | `/opsx:continue` |

**經驗法則：** 如果你能一開始就描述完整範圍，使用 `/opsx:ff`；如果還在摸索過程，使用 `/opsx:continue`。

### 何時更新變更，何時新開

常見問題：何時更新既有變更，何時應另起新變更？

**更新既有變更當：**

- 相同目的，執行更細緻
- 範圍縮小（先 MVP，後續再加）
- 基於學習的修正（程式碼庫與預期不同）
- 根據實作調整設計

**另起新變更當：**

- 目標根本改變
- 範圍變成不同工作
- 原本變更可獨立標記「完成」
- 補丁會造成混淆超乎幫助

```text
                     ┌─────────────────────────────────────┐
                     │           這是相同工作嗎？          │
                     └──────────────┬──────────────────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
          是否相同目的？     >50% 重疊？       原變更是否能獨立完成？
          問題是否一致？   範圍相同？           不含這些改動？
                 │                  │                  │
       ┌────────┴────────┐  ┌──────┴──────┐   ┌───────┴───────┐
       │                 │  │             │   │               │
      是                否 是           否   否              是
       │                 │  │             │   │               │
       ▼                 ▼  ▼             ▼   ▼               ▼
    更新               新增  更新        新增  更新            新增
```

**範例：「新增暗色模式」**

- 「還要支援自訂主題」→ 新增變更（範圍爆炸）
- 「系統偏好偵測比預期困難」→ 更新（相同目的）
- 「先推出切換功能，喜好設定後續再加」→ 先更新封存，再新增

## 最佳實踐

### 保持變更聚焦

每個變更做一個邏輯單元工作。若你同時「新增功能 X 並重構 Y」，考慮拆成兩個變更。

**重要原因：**

- 容易審查與理解
- 封存歷史更乾淨
- 可獨立部署
- 需要時簡單回滾

### 針對不明需求使用 `/opsx:explore`

在建立變更前，先探索問題領域：

```text
你：/opsx:explore

AI：  想探索什麼？

你：我們的 API 要怎麼做速率限制？

AI：  讓我調查目前架構與方案…
      [研究程式碼庫，考慮模式]

      我看到三種可行方案：
      1. 中介軟體型（簡單，每端點）
      2. Redis 支援（可擴展，共享狀態）
      3. 每使用者令牌桶（公平但較複雜）

      目前架構偏向方案1或2。您的用量規模如何？
```

探索有助於理清思路，才建立產物。

### 封存前先驗證

使用 `/opsx:verify` 確認實作符合產物：

```text
你：/opsx:verify

AI：  驗證 add-dark-mode…

     ✓ tasks.md 任務全數完成
     ✓ specs 中需求皆有對應實作
     ✓ 設計決策已反映於程式碼

     準備封存！
```

預防閉包前的錯誤與不一致。

### 變更命名清楚

好名稱讓 `openspec list` 更有用：

```text
良好範例：                     避免：
add-dark-mode                  feature-1
fix-login-redirect             update
optimize-product-query         changes
implement-2fa                 wip
```

## 指令快速參考

完整指令細節與選項，請見 [指令](commands.md)。

| 指令 | 目的 | 使用時機 |
|---------|---------|-------------|
| `/opsx:explore` | 思考構想 | 需求不明、調查階段 |
| `/opsx:new` | 開始變更 | 啟動新工作 |
| `/opsx:continue` | 建立下一個產物 | 步驟式建立產物 |
| `/opsx:ff` | 一次建立所有規劃產物 | 範圍明確，準備開發 |
| `/opsx:apply` | 實作任務 | 準備撰寫程式碼 |
| `/opsx:verify` | 驗證實作 | 封存前檢查不符 |
| `/opsx:sync` | 合併差異規格 | 選擇性 - 封存時提示 |
| `/opsx:archive` | 完成變更 | 工作全部完成 |
| `/opsx:bulk-archive` | 批次封存多變更 | 平行工作，批次完成 |

## 後續步驟

- [指令](commands.md) - 完整指令說明與選項
- [概念](concepts.md) - 深入探討規格、產物與 schema
- [客製化](customization.md) - 建立自訂工作流程