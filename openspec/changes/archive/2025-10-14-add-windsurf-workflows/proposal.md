## 為什麼
- Windsurf 將「工作流程（Workflows）」作為類似斜線指令（slash commands）的自動化載具：保存於 `.windsurf/workflows/` 下的 Markdown 檔案，Cascade 會於整個工作區（包含子目錄及 Git 根目錄往上）中發現並在使用者輸入 `/workflow-name` 時執行。這些檔案可以由團隊共同撰寫，必須控制在 12,000 字元以內，且可相互呼叫工作流程，使其成為 Windsurf 使用者發布 OpenSpec 指南的自然載體。\
  （[Windsurf Workflows 文件](https://docs.windsurf.com/windsurf/cascade/workflows)）
- Wave 12 更新日誌重申工作流程是透過斜線指令呼叫，且 Windsurf 將其存放於 `.windsurf/workflows`，因此 OpenSpec CLI 只需在該處產生 Markdown 就能參與 Windsurf 的指令選單。\
  （「Custom Workflows」段落，[Windsurf 更新日誌](https://windsurf.com/changelog)）
- OpenSpec 已經提供 proposal/apply/archive 共享的指令主體，並使用標記來保持命令更新。將相同範本擴展至 Windsurf，可保持與 Claude、Cursor 和 OpenCode 一致的行為，無須衍生新的內容流程。

## 變更內容
- 將 Windsurf 新增至 CLI 工具選擇器（`openspec init`）及斜線指令登錄，選擇後會生成 `.windsurf/workflows/openspec-proposal.md`、`openspec-apply.md` 及 `openspec-archive.md`，且內容由標記管理。
- 將每個 Windsurf 工作流程設計為包含簡短標題與描述，加上包裹在標記中的現有 OpenSpec 防護措施／步驟，確保整體字數明顯低於 12,000 字元限制。
- 確保 `openspec update` 可就地刷新已存在的 Windsurf 工作流程（僅限已存在），並與其他編輯器的現行行為保持一致。
- 擴充 init/update 單元測試，涵蓋 Windsurf 工作流程的生成與更新，並更新 README／工具文件以宣傳 Windsurf 支援。

## 影響範圍
- 規範：`cli-init`、`cli-update`
- 程式碼：`src/core/configurators/slash/*`、`src/core/templates/slash-command-templates.ts`、CLI 提示、README
- 測試：init/update 針對 Windsurf 工作流程的整合覆蓋