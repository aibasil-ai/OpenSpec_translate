# 技術設計

## 技術選擇

### TypeScript 設定
- **嚴格模式**：啟用所有嚴格型別檢查以提升 AI 理解能力
- **目標版本**：ES2022，支援現代 JavaScript 特性
- **模組系統**：ES2022，支援現代 ESM
- **模組解析**：Node，確保套件正確解析
- **輸出目錄**：dist/，放置編譯後的 JavaScript
- **原始碼地圖**：啟用，方便直接除錯 TypeScript
- **型別定義檔**：生成 .d.ts 檔案以提供型別定義
- **ES 模組互通性**：true，提升 CommonJS 相容性
- **跳過庫型別檢查**：false，保證所有型別皆被驗證

### 封裝結構
```
openspec
├── bin/            # CLI 進入點
├── dist/           # 編譯後的 JavaScript
├── src/            # TypeScript 原始碼
│   ├── cli/        # 命令實作
│   ├── core/       # 核心 OpenSpec 邏輯
│   └── utils/      # 共用工具函式
├── package.json
├── tsconfig.json
└── build.js        # 打包腳本
```

### 依賴策略
- **依賴最小化**：僅安裝必要套件
- **commander**：業界標準 CLI 框架
- **@inquirer/prompts**：現代化提示函式庫
- **無重量級框架**：採用直接且易讀實作

### 建置方式
- 原生 TypeScript 編譯 (tsc)
- 簡易 build.js 腳本打包
- 無需複雜建置工具鏈
- ESM 輸出，且 import 使用正確的 .js 副檔名

### 開發流程
1. `pnpm install` - 安裝依賴
2. `pnpm run build` - 編譯 TypeScript
3. `pnpm run dev` - 開發模式
4. `pnpm link` - 本地測試 CLI

### Node.js 要求
- **最低版本**：Node.js 20.19.0
- **推薦版本**：Node.js 22 LTS
- **原因**：無需旗標即可支援完整 ESM，具備現代 JS 功能

### ESM 配置
- **package.json** 設置 `"type": "module"`
- **檔案副檔名**：TypeScript import 使用 .js 副檔名（可正常編譯）
- **頂層 await**：可用於更乾淨的非同步初始化
- **未來便利**：符合 JavaScript 標準趨勢

### TypeScript 最佳實踐
- **全部使用 TypeScript**：src/ 內無 .js 檔，僅 .ts
- **明確型別**：在增加可讀性時優先明確指定型別
- **介面優先於 type**：物件形狀用 interface，聯合/別名用 type
- **禁止 any**：嚴格模式避免隱式 any，必要時使用 unknown
- **全面採用 async/await**：使用現代非同步語法模式