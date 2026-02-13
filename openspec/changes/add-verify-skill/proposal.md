# 變更：新增 /opsx:verify Skill

## 原因

使用者需要一種方式來驗證其實作確實符合需求，才能在封存變更前進行確認。目前尚無系統性方法檢查：
- 所有任務是否真正完成
- 實作是否涵蓋所有規格需求與場景
- 實作是否遵守設計決策
- 程式碼是否前後一致且合理

一位使用者提出需求：「能否新增 :verify 以確保實作符合要求？」

## 變更內容

- 在 `skill-templates.ts` 中新增 `getVerifyChangeSkillTemplate()` 函式
- 在 `skill-templates.ts` 中新增 `getOpsxVerifyCommandTemplate()` 函式
- 在 `artifact-workflow.ts` 的 `artifactExperimentalSetupCommand` 中整合 verify skill
- 在設定指令中將 verify 加入 skills 與 commands 陣列
- 更新說明文字，將 `/opsx:verify` 加入可用指令清單
- 建立 `opsx-verify-skill` 能力規格

## 驗證維度

該 skill 針對三個面向進行驗證：

1. **完整性** - 是否所有任務皆完成？所有規格皆涵蓋？
2. **正確性** - 實作是否符合規格？是否涵蓋所有場景？
3. **一致性** - 實作是否合理？是否遵循 design.md？

## 輸出格式

產出優先排序的報告：
- 摘要評分表（任務完成度、規格覆蓋、設計遵循度）
- 重大問題優先（封存前必須修正）
- 警告提示次之（建議修正）
- 建議事項最後（可增加價值）
- 每項問題皆附可行的修正建議

## 影響範圍

- 影響的規格：新增 `opsx-verify-skill` 規格
- 影響的程式碼：
  - `src/core/templates/skill-templates.ts` - 新增兩個模板函式
  - `src/commands/artifact-workflow.ts` - 在實驗性設定中整合 verify
- 產生的產物：使用者執行 `openspec artifact-experimental-setup` 時
  - 會建立 `.claude/skills/openspec-verify-change/SKILL.md`
  - 會建立 `.claude/commands/opsx/verify.md`
- 相關技能：與 `/opsx:apply` 配合使用，並於 `/opsx:archive` 前使用