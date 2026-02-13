# 實作任務

## 第一階段：基礎與 Bash 支援

- [x] 更新 `src/utils/shell-detection.ts` 中的 `SupportedShell` 類型，加入 `'bash' | 'fish' | 'powershell'`
- [x] 擴充 shell 偵測邏輯，藉由環境變數辨識 bash、fish 和 PowerShell
- [x] 新增 `src/core/completions/generators/bash-generator.ts`，實作 `CompletionGenerator` 介面
- [x] 新增 `src/core/completions/installers/bash-installer.ts`，實作 `CompletionInstaller` 介面
- [x] 更新 `CompletionFactory.createGenerator()` 支援 bash
- [x] 更新 `CompletionFactory.createInstaller()` 支援 bash
- [x] 新增測試檔案 `test/core/completions/generators/bash-generator.test.ts`，結構模仿 zsh 測試
- [x] 新增測試檔案 `test/core/completions/installers/bash-installer.test.ts`，結構模仿 zsh 測試
- [x] 手動驗證 bash 補全功能：`openspec completion install bash && exec bash`

## 第二階段：Fish 支援

- [x] 新增 `src/core/completions/generators/fish-generator.ts`，實作 `CompletionGenerator` 介面
- [x] 新增 `src/core/completions/installers/fish-installer.ts`，實作 `CompletionInstaller` 介面
- [x] 更新 `CompletionFactory.createGenerator()` 支援 fish
- [x] 更新 `CompletionFactory.createInstaller()` 支援 fish
- [x] 新增測試檔案 `test/core/completions/generators/fish-generator.test.ts`
- [x] 新增測試檔案 `test/core/completions/installers/fish-installer.test.ts`
- [x] 手動驗證 fish 補全功能：`openspec completion install fish`

## 第三階段：PowerShell 支援

- [x] 新增 `src/core/completions/generators/powershell-generator.ts`，實作 `CompletionGenerator` 介面
- [x] 新增 `src/core/completions/installers/powershell-installer.ts`，實作 `CompletionInstaller` 介面
- [x] 更新 `CompletionFactory.createGenerator()` 支援 powershell
- [x] 更新 `CompletionFactory.createInstaller()` 支援 powershell
- [x] 新增測試檔案 `test/core/completions/generators/powershell-generator.test.ts`
- [x] 新增測試檔案 `test/core/completions/installers/powershell-installer.test.ts`
- [x] 手動於 Windows 或 macOS PowerShell 驗證 PowerShell 補全功能

## 第四階段：文件與測試

- [x] 更新 `CLAUDE.md` 或相關文件，說明四種支援的 shell
- [x] 新增跨 shell 一致性測試，驗證所有 shell 支援相同指令
- [x] 執行 `pnpm test` 確認所有測試通過
- [x] 執行 `pnpm run build` 驗證 TypeScript 編譯
- [x] 在不同平台測試所有 shell （Linux 下 bash/fish/zsh，Windows/macOS 下 PowerShell）

## 第五階段：驗證與清理

- [x] 執行 `openspec validate extend-shell-completions --strict` 並解決所有問題
- [x] 更新錯誤訊息，列出四種支援的 shell
- [x] 確認 `openspec completion --help` 文件為最新
- [x] 測試所有 shell 自動偵測功能正常
- [x] 確認所有 shell 的卸載功能乾淨無誤