# 變更提案：擴充 Shell 補全功能

## 原因

Zsh 補全提供了優秀的開發者體驗，但許多開發者使用 bash、fish 或 PowerShell。擴展補全支援到這些 Shell，能消除大多數不使用 Zsh 開發者的阻礙。

## 變更內容

此變更新增對 bash、fish 和 PowerShell 補全支援，並遵循與 Zsh 補全相同的架構模式、文件說明方法與測試嚴謹度。

## 變更細節

- **規範：** `cli-completion`
  - **操作：** 修改
  - **說明：** 擴充補全產生、安裝與測試需求，以支援 bash、fish 與 PowerShell，同時保持現有 Zsh 實作與架構模式不變