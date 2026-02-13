# 任務: 新增 /opsx:verify 技能

## 1. 技能模板函式
- [x] 1.1 在 skill-templates.ts 裡新增 `getVerifyChangeSkillTemplate()`
- [x] 1.2 在 skill-templates.ts 裡新增 `getOpsxVerifyCommandTemplate()`

## 2. 與 artifact-experimental-setup 整合
- [x] 2.1 在 artifact-workflow.ts 中匯入 verify 模板函式
- [x] 2.2 在 artifactExperimentalSetupCommand 的 skills 陣列中新增 verify
- [x] 2.3 在 artifactExperimentalSetupCommand 的 commands 陣列中新增 verify
- [x] 2.4 在 help 文字輸出中新增 verify

## 3. 驗證（建置與測試）
- [x] 3.1 確認 TypeScript 編譯成功
- [x] 3.2 確認目前共包含 8 個技能（先前為 7 個，現在為 8 個）