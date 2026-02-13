# 實作任務

## 1. CLI 行為與說明
- [x] 1.1 取消頂層 `openspec list` 的廢止標記；將 `change list` 標記為廢止，並顯示指向 `openspec list` 的警告
- [x] 1.2 新增透過 `openspec list --specs` 列出規範的支持，並保留 `--changes` 為預設
- [x] 1.3 更新指令描述與 `--help` 輸出，強調動詞-名詞模式
- [x] 1.4 保持 `openspec spec ...` 和 `openspec change ...` 指令可用，但印出廢止通知

## 2. 核心列表邏輯
- [x] 2.1 擴充 `src/core/list.ts`，接受模式參數：`changes`（預設）或 `specs`
- [x] 2.2 實作 `specs` 列出：掃描 `openspec/specs/*/spec.md`，透過解析器計算需求數量，並格式化輸出一致
- [x] 2.3 兩種模式共用輸出結構；保留現有文字表格；確保未來 JSON 格式符合

## 3. 規範與慣例
- [x] 3.1 更新 `openspec/specs/cli-list/spec.md`，紀錄 `--specs`（與預設為 changes）
- [x] 3.2 更新 `openspec/specs/openspec-conventions/spec.md`，新增動詞-名詞 CLI 設計要求與廢止指引

## 4. 測試與文件
- [x] 4.1 更新測試：確保 `openspec list` 支援 changes 與 specs；保留 `change list` 測試並檢查警告
- [ ] 4.2 更新 README 與使用文件，展示新的主要指令
- [ ] 4.3 在 repo CHANGELOG 或 README 添加遷移說明

## 5. 後續事項（選擇性，不包含於此次變更）
- [ ] 5.1 考慮 `openspec show --specs/--changes`，以便無需 id 即可發現
- [ ] 5.2 考慮為 `openspec list` 新增 `--json` 參數輸出 JSON 格式，支援兩種模式