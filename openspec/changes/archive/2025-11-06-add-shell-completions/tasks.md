# 實作任務

## 第一階段：基礎與架構

- [x] 建立 `src/utils/shell-detection.ts`，包含 `SupportedShell` 型別及 `detectShell()` 函式
- [x] 建立 `src/core/completions/types.ts`，定義介面：`CompletionGenerator`、`CommandDefinition`、`FlagDefinition`
- [x] 建立 `src/core/completions/command-registry.ts`，定義 `COMMAND_REGISTRY` 常數，涵蓋所有 OpenSpec 指令、旗標與元資料
- [x] 建立 `src/core/completions/completion-provider.ts`，包含用於動態變更/規格 ID 發現並具備 2 秒快取的 `CompletionProvider` 類別
- [x] 撰寫 shell 偵測測試（`test/utils/shell-detection.test.ts`）
- [x] 撰寫 completion provider 測試（`test/core/completions/completion-provider.test.ts`）

## 第二階段：Zsh 自動補全（以 Oh My Zsh 為優先）

- [x] 建立 `src/core/completions/generators/zsh-generator.ts`，實作 `CompletionGenerator` 介面
- [x] 使用 `_arguments` 與 `_describe` 模式實作 Zsh 腳本生成
- [x] 利用 completion provider 新增變更/規格 ID 的動態補全邏輯
- [x] 測試 Zsh 生成器輸出（`test/core/completions/generators/zsh-generator.test.ts`）
- [x] 建立 `src/core/completions/installers/zsh-installer.ts`，支援 Oh My Zsh 及標準 Zsh
- [x] 實作 Oh My Zsh 偵測（透過 `$ZSH` 環境變數或 `~/.oh-my-zsh/` 目錄）
- [x] 實作安裝至 Oh My Zsh 路徑 `~/.oh-my-zsh/custom/completions/_openspec`
- [x] 實作備援安裝至 `~/.zsh/completions/_openspec` 並更新 `fpath`
- [x] 使用模擬檔案系統測試 Zsh 安裝器邏輯（`test/core/completions/installers/zsh-installer.test.ts`）

## 第三階段：CLI 指令實作

- [x] 建立 `src/commands/completion.ts`，包含 `CompletionCommand` 類別
- [x] 在 `src/cli/index.ts` 註冊 `completion` 指令，並包含子指令：generate、install、uninstall
- [x] 實作 `generateSubcommand()`，將 Zsh 腳本輸出至標準輸出
- [x] 實作 `installSubcommand(shell?: 'zsh')`，僅支援 Zsh 且自動偵測
- [x] 實作 `uninstallSubcommand(shell?: 'zsh')`，用以移除 Zsh 補全
- [x] 加入 `--verbose` 旗標支援，提供詳細安裝輸出
- [x] 加入錯誤處理與清晰訊息：「Shell '<name>' 尚未支援。目前支援：zsh」
- [x] 測試 completion 指令整合（`test/commands/completion.test.ts`）

## 第四階段：整合與優化

- [x] 在 `src/core/completions/factory.ts` 建立工廠模式，產生 Zsh 生成器與安裝器（方便未來擴充其他 shell）
- [x] 在指令註冊表中新增 `completion` 指令，實現自我參照的補全
- [x] 在 Zsh 生成器中實作動態補全輔助函式（`_openspec_complete_changes`、`_openspec_complete_specs`、`_openspec_complete_items`）
- [x] 新增補全指令參數的 `shell` 位置型別
- [x] 測試含動態輔助函式的補全生成
- [x] 測試安裝與移除補全流程
- [x] 確認全數測試通過（97 個補全測試，總共 340 個測試）
- [x] 實作透過 npm postinstall 腳本的自動安裝
- [x] 添加安全檢查（CI 偵測、選擇退出旗標）
- [x] 處理 Oh My Zsh 與標準 Zsh 的安裝路徑差異
- [x] 新增 postinstall 驗證測試腳本
- [x] 在 README 文件中描述自動安裝行為與退出選項
- [x] 手動測試在 Oh My Zsh 環境中的 Zsh 補全（安裝、測試 Tab 補全、移除）
- [x] 手動測試在標準 Zsh 環境中的 Zsh 補全
- [x] 在真實的 OpenSpec 專案中測試動態變更/規格 ID 補全
- [x] 驗證補全快取行為（2 秒 TTL）
- [x] 測試在非 OpenSpec 專案中的行為（應跳過動態補全）
- [x] 更新 `openspec --help` 輸出，加入 completion 指令（Commander 自動處理）

## 第五階段：邊界情況與錯誤處理

- [ ] 測試並處理安裝過程中的權限錯誤
- [ ] 測試並處理缺少 shell 配置目錄（自動建立並通知）
- [ ] 測試「已安裝」偵測與重新安裝流程
- [ ] 測試卸載時的「未安裝」偵測
- [ ] 確認 `--no-color` 旗標在補全指令輸出時被遵從
- [ ] 測試 shell 偵測失敗情境並提供有幫助的錯誤訊息
- [ ] 確保 `$SHELL` 未設定或無效時的優雅處理
- [ ] 測試非 Zsh shell 取得清楚的「尚未支援」錯誤訊息
- [ ] 測試生成器輸出能安全重定向至檔案而不損毀

## 相依性

- 第二階段需要第一階段（必須先具備基礎）
- 第三階段需要第二階段（CLI 需 Zsh 生成器運作）
- 第四階段需要第三階段（整合需 CLI + Zsh 實作）
- 第五階段需要第四階段（邊界測試在核心功能完成後）

## 未來工作（不包含於本提案）

- **Bash 補全** — 後續提案中建立 `bash-generator.ts` 與 `bash-installer.ts`
- **Fish 補全** — 後續提案中建立 `fish-generator.ts` 與 `fish-installer.ts`
- **PowerShell 補全** — 後續提案中建立 `powershell-generator.ts` 與 `powershell-installer.ts`

此架構設計讓實作 `CompletionGenerator` 介面即可輕鬆新增其他 shell 支援。