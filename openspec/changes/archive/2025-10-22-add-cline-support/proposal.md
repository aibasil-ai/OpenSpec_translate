## 為何
在 OpenSpec 中新增對 Cline（VS Code 擴充功能）的支援，使開發者能利用 Cline 的 AI 驅動程式碼功能，進行規格驅動的開發工作流程。

## 變更內容
- 新增 Cline 斜線指令配置器，支援提案、應用及封存操作
- 新增 Cline 根目錄的 CLINE.md 配置器，用於專案層級說明
- 新增 Cline 範本匯出
- 更新工具與斜線指令註冊表以包含 Cline
- 新增完整的測試覆蓋
- **重大變更**：無 - 此為附加功能

## 影響
- 受影響規格：cli-init（新增工具選項）
- 受影響程式碼：src/core/configurators/slash/cline.ts、src/core/configurators/cline.ts、註冊檔案
- 新增檔案：.clinerules/openspec-*.md、CLINE.md