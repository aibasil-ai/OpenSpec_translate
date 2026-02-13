## 1. 實作
- [x] 1.1 在 src/core/configurators/slash/cline.ts 建立 ClineSlashCommandConfigurator 類別
- [x] 1.2 在 src/core/configurators/cline.ts 建立 ClineConfigurator 類別
- [x] 1.3 建立 cline-template.ts 作為範本輸出
- [x] 1.4 定義 Cline 規則的檔案路徑 (.clinerules/)
- [x] 1.5 建立 Cline 專屬的 frontmatter（Markdown 標題格式）
- [x] 1.6 在 slash/registry.ts 登錄 Cline
- [x] 1.7 在 configurators/registry.ts 登錄 Cline
- [x] 1.8 在 config.ts 中將 Cline 加入 AI_TOOLS
- [x] 1.9 在 templates/index.ts 新增 getClineTemplate()
- [x] 1.10 更新 README，加入 Cline 文件說明

## 2. 測試
- [x] 2.1 新增 CLINE.md 的建立及更新初始化測試
- [x] 2.2 新增 .clinerules/ 檔案建立的初始化測試
- [x] 2.3 新增 CLINE.md 更新的測試
- [x] 2.4 新增 .clinerules/ 檔案重新整理的測試
- [x] 2.5 測試與 openspec init --tools cline 的整合
- [x] 2.6 確認所有 225 項測試皆通過