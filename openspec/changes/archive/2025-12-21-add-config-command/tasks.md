## 1. 核心基礎架構

- [x] 1.1 在 `src/core/config-schema.ts` 中建立全域設定的 zod 架構
- [x] 1.2 新增點符號（dot-notation）鍵值存取工具函式（取得/設定巢狀值）
- [x] 1.3 新增型別強制轉換邏輯（自動偵測布林值/數字/字串）

## 2. 設定指令實作

- [x] 2.1 使用 Commander.js 子指令建立 `src/commands/config.ts`
- [x] 2.2 實作 `config path` 子指令
- [x] 2.3 實作帶有 `--json` 旗標的 `config list` 子指令
- [x] 2.4 實作 `config get <key>` 子指令（原始輸出）
- [x] 2.5 實作帶有 `--string` 旗標的 `config set <key> <value>`
- [x] 2.6 實作 `config unset <key>` 子指令
- [x] 2.7 實作帶有 `-y` 確認旗標的 `config reset --all`
- [x] 2.8 實作 `config edit` 子指令（啟動 $EDITOR 編輯器）

## 3. 整合

- [x] 3.1 在 CLI 入口註冊 config 指令
- [x] 3.2 更新 Shell 自動補全註冊，包含 config 子指令

## 4. 測試

- [x] 4.1 手動測試所有子指令
- [x] 4.2 驗證 zod 驗證能拒絕無效的鍵值
- [x] 4.3 測試使用點符號存取巢狀鍵值
- [x] 4.4 測試型別強制轉換的邊界案例（true/false、數字、字串）