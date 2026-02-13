# 實作任務

## 設計階段
- [x] 研究現有的 list 指令實作
- [x] 設計儀表板佈局與資訊架構
- [x] 選擇合適的指令動詞 (`view`)
- [x] 定義視覺元素（進度條、顏色、佈局）

## 核心實作
- [x] 在 `/src/core/view.ts` 建立 ViewCommand 類別
- [x] 實作 getChangesData 方法以取得變更資訊
- [x] 實作 getSpecsData 方法以取得規格資訊
- [x] 實作 displaySummary 方法以顯示摘要指標
- [x] 加入以 Unicode 字符呈現的進度條視覺化
- [x] 使用 chalk 實作顏色編碼

## 整合
- [x] 在 CLI 入口程式中匯入 ViewCommand
- [x] 使用 commander 註冊 `openspec view` 指令
- [x] 加入適當的錯誤處理與 ora 旋轉標示整合
- [x] 確保指令出現在說明文件中

## 資料處理
- [x] 重用 TaskProgress 工具以顯示變更進度
- [x] 整合 MarkdownParser 以計算規格需求數量
- [x] 處理檔案系統非同步操作
- [x] 依需求數量排序規格

## 測試與驗證
- [x] 成功編譯專案並加入新指令
- [x] 使用範例資料測試指令
- [x] 驗證需求數量與 list --specs 指令相符
- [x] 測試各種完成狀態下的進度條顯示
- [x] 執行現有測試套件確保無回歸
- [x] 確認 TypeScript 編譯無錯誤

## 文件
- [x] 在 CLI 說明中加入指令描述
- [x] 撰寫變更提案文件
- [x] 更新 README，新增 view 指令範例（如有需要）
- [x] 將 view 指令加入使用者文件（如有）

## 修飾
- [x] 確保格式與對齊一致
- [x] 增加有用的頁尾文字，參考 list 指令
- [x] 針對終端寬度進行優化
- [x] 檢視並優化顏色選擇以提升可讀性與無障礙