# 新增 Shell 補全

## 原因

OpenSpec CLI 命令缺乏 shell 補全功能，使用者必須手動記憶所有命令、子命令、旗標、以及變更／規格 ID。這在日常使用過程中造成阻礙，拖慢開發者的工作流程。Shell 補全是現代 CLI 工具的標準要求，可大幅提升使用體驗，包括：
- 透過 Tab 補全更快速地發現命令
- 降低認知負擔，免去記憶負擔
- 透過驗證建議減少輸入錯字
- 符合專業生產工具的質感

## 變更內容

此次變更新增 OpenSpec CLI 的 shell 補全支援，起始於 **Zsh（包含 Oh My Zsh）**，並建立可擴展的架構以支援未來的 shell（bash、fish、PowerShell）。實作內容包括：

1. **新增 `openspec completion` 指令**，支援 Zsh 的產生與安裝／解除安裝功能
2. **原生 Zsh 整合**，遵守標準 Zsh 的 Tab 補全行為（單次 TAB 導覽選單）
3. **動態補全提供者**，可從當前專案中發現活躍變更與規格
4. **插件化架構**，利用 TypeScript 介面方便將來擴展至其他 shell
5. **安裝自動化**，優先支援 Oh My Zsh 及標準 Zsh 設定檔
6. **情境感知建議**，僅在啟用 OpenSpec 的專案中啟動補全提示

此架構強調乾淨的 TypeScript 實作模式、可組合的產生器設計，並清楚區隔 shell 特定邏輯與共享補全資料提供者，整合原生命令補全系統。其他 shell（bash、fish、PowerShell）僅架構文件說明，未於本提案中實作，將於後續變更中補足。

## 差異點

### 差異點：新增 CLI 補全規格
- **規格名稱：** cli-completion
- **操作類型：** 新增
- **說明：** 定義新指令 `openspec completion` 之需求，包含產生、安裝程式，及針對 Oh My Zsh、bash、fish、PowerShell 的 shell 特定行為。