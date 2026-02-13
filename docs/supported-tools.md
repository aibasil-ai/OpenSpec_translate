# 支援的工具

OpenSpec 支援 20 種以上的 AI 程式碼助理。當你執行 `openspec init` 時，系統會提示你選擇使用的工具，OpenSpec 將會配置相應的整合項目。

## 運作方式

針對你選擇的每個工具，OpenSpec 會安裝：

1. **技能（Skills）** — 可重用的指令檔案，驅動 `/opsx:*` 工作流程命令  
2. **命令（Commands）** — 工具專屬的斜線命令綁定

## 工具目錄參考

| 工具 | 技能位置 | 命令位置 |
|------|----------|----------|
| Amazon Q Developer | `.amazonq/skills/` | `.amazonq/prompts/` |
| Antigravity | `.agent/skills/` | `.agent/workflows/` |
| Auggie (Augment CLI) | `.augment/skills/` | `.augment/commands/` |
| Claude Code | `.claude/skills/` | `.claude/commands/opsx/` |
| Cline | `.cline/skills/` | `.clinerules/workflows/` |
| CodeBuddy | `.codebuddy/skills/` | `.codebuddy/commands/opsx/` |
| Codex | `.codex/skills/` | `~/.codex/prompts/`\* |
| Continue | `.continue/skills/` | `.continue/prompts/` |
| CoStrict | `.cospec/skills/` | `.cospec/openspec/commands/` |
| Crush | `.crush/skills/` | `.crush/commands/opsx/` |
| Cursor | `.cursor/skills/` | `.cursor/commands/` |
| Factory Droid | `.factory/skills/` | `.factory/commands/` |
| Gemini CLI | `.gemini/skills/` | `.gemini/commands/opsx/` |
| GitHub Copilot | `.github/skills/` | `.github/prompts/`\*\* |
| iFlow | `.iflow/skills/` | `.iflow/commands/` |
| Kilo Code | `.kilocode/skills/` | `.kilocode/workflows/` |
| OpenCode | `.opencode/skills/` | `.opencode/command/` |
| Qoder | `.qoder/skills/` | `.qoder/commands/opsx/` |
| Qwen Code | `.qwen/skills/` | `.qwen/commands/` |
| RooCode | `.roo/skills/` | `.roo/commands/` |
| Trae | `.trae/skills/` | `.trae/skills/`（透過 `/openspec-*`） |
| Windsurf | `.windsurf/skills/` | `.windsurf/workflows/` |

\* Codex 的命令安裝於全域使用者目錄 (`~/.codex/prompts/` 或 `$CODEX_HOME/prompts/`)，而非專案目錄。

\*\* GitHub Copilot 的 `.github/prompts/*.prompt.md` 檔案僅在 **IDE 擴充套件中**（VS Code、JetBrains、Visual Studio）被識別為自訂斜線命令。GitHub Copilot CLI 目前不支援從此目錄載入自訂提示 — 詳見 [github/copilot-cli#618](https://github.com/github/copilot-cli/issues/618)。若你使用 Copilot CLI，可能需要手動在 `.github/agents/` 中設定 [自訂代理](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents) 作為替代方案。

## 非互動式設定

用於 CI/CD 或腳本設定，請使用 `--tools` 參數：

```bash
# 配置指定工具
openspec init --tools claude,cursor

# 配置所有支援工具
openspec init --tools all

# 跳過工具配置
openspec init --tools none
```

**可用工具 ID：** `amazon-q`, `antigravity`, `auggie`, `claude`, `cline`, `codebuddy`, `codex`, `continue`, `costrict`, `crush`, `cursor`, `factory`, `gemini`, `github-copilot`, `iflow`, `kilocode`, `opencode`, `qoder`, `qwen`, `roocode`, `trae`, `windsurf`

## 安裝內容

針對每個工具，OpenSpec 會產生 10 個技能檔，驅動 OPSX 工作流程：

| 技能 | 用途 |
|-------|---------|
| `openspec-explore` | 作為思考夥伴探索想法 |
| `openspec-new-change` | 開始新的變更 |
| `openspec-continue-change` | 建立下一個產物 |
| `openspec-ff-change` | 快速前進完成所有規劃產物 |
| `openspec-apply-change` | 實作任務 |
| `openspec-verify-change` | 驗證實作是否完整 |
| `openspec-sync-specs` | 將差異規格同步回主要分支（可選—若需要則封存提示） |
| `openspec-archive-change` | 封存已完成變更 |
| `openspec-bulk-archive-change` | 一次封存多個變更 |
| `openspec-onboard` | 引導式上手，完整流程循環 |

這些技能可透過斜線命令呼叫，如 `/opsx:new`、`/opsx:apply` 等。完整列表請參閱 [命令](commands.md)。

## 新增工具支援

想要新增其他 AI 程式碼助理支援？請參考 [命令適配器模式](../CONTRIBUTING.md) 或於 GitHub 開啟議題。

---

## 相關連結

- [CLI 參考](cli.md) — 終端機命令  
- [命令](commands.md) — 斜線命令與技能  
- [快速開始](getting-started.md) — 初次設定指南