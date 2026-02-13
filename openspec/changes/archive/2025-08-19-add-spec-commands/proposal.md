# 變更：新增帶 JSON 輸出的 Spec 指令

## 為什麼

目前 OpenSpec 的規範只能以 Markdown 檔案方式查看，這使得程式化存取變得困難，也阻礙了與 CI/CD 管線、外部工具及自動化處理的整合。

## 變更內容

- 新增 `openspec spec` 指令，包含三個子指令：`show`、`list` 與 `validate`
- 實作使用標題解析方式的規範 JSON 輸出能力
- 新增 Zod schema 用於規範結構驗證
- 支援內容過濾選項（僅需求、無場景、指定需求）

## 影響範圍

- **受影響的規範**：無（新增功能）
- **受影響的程式碼**： 
  - src/cli/index.ts（註冊新指令）
  - package.json（新增 zod 相依）