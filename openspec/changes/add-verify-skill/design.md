# 設計：新增 /opsx:verify 技能

## 架構決策：透過 Setup 指令動態生成

### 背景

現有所有 opsx 實驗性技能（explore、new、continue、apply、ff、sync、archive）均由使用者執行 `openspec artifact-experimental-setup` 時動態產生，並非手動建立的檔案後直接提交至代碼庫。

### 決策

**將 verify 整合至現有的 artifact-experimental-setup 系統，而非建立靜態技能檔案。**

### 理由

1. **一致性**：現有 7 個 opsx 技能均遵循此模式，新增 verify 作為第 8 個技能應維持相同架構。

2. **可維護性**：`skill-templates.ts` 中的模板函式為唯一真實來源 (single source of truth)，更新技能定義後，使用者重跑設定即可自動獲得更新。

3. **發佈方式**：使用者執行 `openspec artifact-experimental-setup` 時會自動獲得 verify 技能，無需額外安裝步驟。

4. **版本控制**：技能由安裝的 npm 套件版本生成，確保 CLI 版本與技能行為一致。

### 實作方式

#### 1. 模板函式

在 `src/core/templates/skill-templates.ts` 新增兩個模板函式：

```typescript
export function getVerifyChangeSkillTemplate(): SkillTemplate
export function getOpsxVerifyCommandTemplate(): CommandTemplate
```

分別回傳技能定義（Agent Skills 用）與斜線命令定義（明確呼叫用）。

#### 2. Setup 整合

更新 `src/commands/artifact-workflow.ts` 中的 `artifactExperimentalSetupCommand()`：

- 匯入上述兩個模板函式
- 在 `skills` 陣列中新增 verify（第 8 個位置）
- 在 `commands` 陣列中新增 verify（第 8 個位置）
- 修改說明文字以列出 `/opsx:verify`

#### 3. 產生的檔案

使用者執行 `openspec artifact-experimental-setup` 時會建立：

- `.claude/skills/openspec-verify-change/SKILL.md` - Agent Skills 格式
- `.claude/commands/opsx/verify.md` - 斜線命令格式

兩者皆從模板函式產生，並自動加上 YAML 前置欄位。

### 考慮過的替代方案

**替代方案 1：在代碼庫中放置靜態技能檔案**

將 `.claude/skills/openspec-verify-change/SKILL.md` 當作靜態檔案納入 OpenSpec 倉庫。

**拒絕原因：**

- 與其他 opsx 技能不一致
- 使用者須手動複製及更新檔案
- 版本管理複雜（倉庫版本 vs 已安裝套件版本）
- 打破既有模式

**替代方案 2：獨立 verify setup 指令**

新增獨立指令 `openspec setup-verify`。

**拒絕原因：**

- 分散設定流程
- 使用者需執行多個指令
- 未來技能增多時難以擴充
- 違反「一次設定，全部取得」的理念

### 權衡取捨

**優點：**

- 與現有架構一致
- 無需額外設定負擔
- 易於更新與維護
- 版本相容性自動保持

**缺點：**

- 初期實作稍微複雜（模板函式與整合）
- 需要理解設定系統（不過已有相應文件）

### 驗證

若符合以下條件，即表示實作符合此設計：

1. 兩個模板函式存在於 `skill-templates.ts`
2. verify 同時出現在 `artifact-workflow.ts` 的 skills 與 commands 陣列中
3. 說明文字中提及 `/opsx:verify`
4. 執行 `openspec artifact-experimental-setup` 能產生技能與命令檔案
5. 編譯成功且無 TypeScript 錯誤