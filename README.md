<p align="center">
  <a href="https://github.com/Fission-AI/OpenSpec">
    <picture>
      <source srcset="assets/openspec_bg.png">
      <img src="assets/openspec_bg.png" alt="OpenSpec logo">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/Fission-AI/OpenSpec/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Fission-AI/OpenSpec/actions/workflows/ci.yml/badge.svg" /></a>
  <a href="https://www.npmjs.com/package/@fission-ai/openspec"><img alt="npm version" src="https://img.shields.io/npm/v/@fission-ai/openspec?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" /></a>
  <a href="https://discord.gg/YctCnvvshC"><img alt="Discord" src="https://img.shields.io/discord/1411657095639601154?style=flat-square&logo=discord&logoColor=white&label=Discord&suffix=%20online" /></a>
</p>

<details>
<summary><strong>最受歡迎的規格框架。</strong></summary>

[![Stars](https://img.shields.io/github/stars/Fission-AI/OpenSpec?style=flat-square&label=Stars)](https://github.com/Fission-AI/OpenSpec/stargazers)
[![Downloads](https://img.shields.io/npm/dm/@fission-ai/openspec?style=flat-square&label=Downloads/mo)](https://www.npmjs.com/package/@fission-ai/openspec)
[![Contributors](https://img.shields.io/github/contributors/Fission-AI/OpenSpec?style=flat-square&label=Contributors)](https://github.com/Fission-AI/OpenSpec/graphs/contributors)

</details>
<p></p>
我們的理念：

```text
→ 流動不死板
→ 迭代不瀑布
→ 簡單不複雜
→ 為棕地專案而非僅僅新案打造
→ 可從個人專案擴展到企業級
```

> [!TIP]
> **全新工作流程現已推出！** 我們重新打造了 OpenSpec，採用以工件為導引的新工作流程。
>
> 執行 `/opsx:onboard` 開始使用。→ [在此了解更多](docs/opsx.md)

<p align="center">
  追蹤 <a href="https://x.com/0xTab">@0xTab 在 X</a> 獲取最新消息 · 加入 <a href="https://discord.gg/YctCnvvshC">OpenSpec Discord</a> 獲得幫助與提問。
</p>

### 團隊

團隊使用 OpenSpec？[點此寄信](mailto:teams@openspec.dev) 申請加入我們的 Slack 頻道。

<!-- TODO: Add GIF demo of /opsx:new → /opsx:archive workflow -->

## 操作示範

```text
你: /opsx:new add-dark-mode
AI:  已建立 openspec/changes/add-dark-mode/
     準備建立：proposal

你: /opsx:ff   # 「快轉」- 產生所有規劃文件
AI:  ✓ proposal.md — 為何要做，改變是什麼
     ✓ specs/       — 需求與場景
     ✓ design.md    — 技術方案
     ✓ tasks.md     — 實作清單
     準備實作！

你: /opsx:apply
AI:  正在執行任務...
     ✓ 1.1 新增主題上下文提供者
     ✓ 1.2 創建切換元件
     ✓ 2.1 新增 CSS 變數
     ✓ 2.2 連結到 localStorage
     所有任務完成！

你: /opsx:archive
AI:  已存檔至 openspec/changes/archive/2025-01-23-add-dark-mode/
     規格已更新。準備下一個功能。
```

<details>
<summary><strong>OpenSpec 儀表板</strong></summary>

<p align="center">
  <img src="assets/openspec_dashboard.png" alt="OpenSpec dashboard preview" width="90%">
</p>

</details>

## 快速開始

**需要 Node.js 20.19.0 或更高版本。**

全域安裝 OpenSpec：

```bash
npm install -g @fission-ai/openspec@latest
```

接著切換到專案目錄並初始化：

```bash
cd your-project
openspec init
```

現在告訴你的 AI：`/opsx:new <你想建立的功能>`

> [!NOTE]
> 不確定你的工具是否支援？[查看完整清單](docs/supported-tools.md) — 我們支援超過 20 種工具，且持續擴充中。
>
> 同時支援 pnpm、yarn、bun 與 nix。 [查看安裝選項](docs/installation.md)。

## 文件

→ **[快速上手](docs/getting-started.md)**：初學入門<br>
→ **[工作流程](docs/workflows.md)**：組合與模式<br>
→ **[指令集](docs/commands.md)**：斜線指令與技能<br>
→ **[CLI](docs/cli.md)**：終端機參考<br>
→ **[支援工具](docs/supported-tools.md)**：工具整合與安裝路徑<br>
→ **[架構概念](docs/concepts.md)**：整體運作介紹<br>
→ **[多語言](docs/multi-language.md)**：多語言支援<br>
→ **[自訂化](docs/customization.md)**：打造專屬風格


## 為什麼選擇 OpenSpec？

AI 程式助理功能強大，但當需求僅存在聊天歷史時，結果往往難以預測。OpenSpec 加入輕量級規格層，讓你在撰寫任何程式碼之前，就能就該建置內容達成共識。

- **先達成共識再建構** — 人類與 AI 對規格對齊，確保程式碼符合需求
- **保持組織清晰** — 每次變更有獨立資料夾，包含提案、規格、設計與任務
- **流程流暢無阻** — 任何時候都能更新工件，無需死板階段門
- **使用你熟悉的工具** — 透過斜線指令支援 20+ 程式助理

### 與現有方案比較

**對比 [Spec Kit](https://github.com/github/spec-kit)**（GitHub）— 仔細但過於繁重。有嚴格階段限制，需使用大量 Markdown 和 Python 設定。OpenSpec 較輕量，讓你自由迭代。

**對比 [Kiro](https://kiro.dev)**（AWS）— 功能強大但需鎖死於其 IDE，且限用 Claude 模型。OpenSpec 支援你已習慣使用的工具。

**對比無方案** — 沒有規格的 AI 編碼意味著模糊提示與難以預測的結果。OpenSpec 帶來可預期且無繁文縟節的流程。

## 更新 OpenSpec

**升級套件**

```bash
npm install -g @fission-ai/openspec@latest
```

**刷新代理指示**

在每個專案中執行，重新產生 AI 指導並確保最新斜線指令啟用：

```bash
openspec update
```

## 使用注意事項

**模型選擇**：OpenSpec 在高推理能力模型上表現最佳。我們推薦 Opus 4.5 和 GPT 5.2 用於規劃與實作。

**上下文衛生**：OpenSpec 益於乾淨的上下文視窗。開始實作前請清除上下文，並在整個會話中保持良好的上下文衛生。

## 貢獻指南

**小修正** — 錯誤修正、拼字錯誤、輕微改進皆可直接以 PR 形式提交。

**大幅度改動** — 新功能、重大重構或架構變更前，請先提交 OpenSpec 變更提案，以便在實作前對意圖與目標達成一致。

在撰寫提案時，請謹記 OpenSpec 理念：服務多種使用者，涵蓋不同的程式助理、模型與使用場合。變動應適用於所有人。

**歡迎 AI 生成程式碼** — 只要經過測試與驗證。含 AI 生成程式碼的 PR 請注明使用的程式助理與模型（例如「使用 claude-opus-4-5-20251101 的 Claude Code 生成」）。

### 開發流程

- 安裝依賴：`pnpm install`
- 建置：`pnpm run build`
- 測試：`pnpm test`
- 本地開發 CLI：`pnpm run dev` 或 `pnpm run dev:cli`
- 傳統提交訊息格式（一行）：`type(scope): subject`

## 其他

<details>
<summary><strong>遙測資料</strong></summary>

OpenSpec 收集匿名使用統計。

僅收集指令名稱與版本資訊，用來瞭解使用模式。不收集參數、路徑、內容或個資。在 CI 環境中自動停用。

**退出方式：** `export OPENSPEC_TELEMETRY=0` 或 `export DO_NOT_TRACK=1`

</details>

<details>
<summary><strong>維護者與顧問</strong></summary>

請參閱 [MAINTAINERS.md](MAINTAINERS.md) 了解核心維護者與指導顧問名單。

</details>



## 授權條款

MIT
