## 背景

OpenSpec 需要一個跨平台且符合既定慣例的使用者層級設定標準位置。此位置將作為設定、功能旗標及未來工作流程或範本等構件的基礎。

## 目標 / 非目標

**目標：**
- 提供一個單一明確的全球設定位置
- 遵循 XDG Base Directory Specification（CLI 工具廣泛採用）
- 支援跨平台使用（Unix、macOS、Windows）
- 保持實作簡潔 —— 僅為基礎設置
- 能因應未來擴展（快取、狀態、工作流程）

**非目標：**
- 專案本地設定覆寫（非範疇）
- 設定檔遷移工具
- 設定驗證 CLI 指令
- 多重設定檔配置

## 決策

### 路徑解析策略

**決策：** 使用 XDG Base Directory Specification，搭配平台特定備援路徑。

```
Unix/macOS: $XDG_CONFIG_HOME/openspec/ 或 ~/.config/openspec/
Windows:    %APPDATA%/openspec/
```

**理由：**
- XDG 為 CLI 工具事實上的標準（如 gh、bat、ripgrep 等）
- 環境變數覆寫允許使用者自訂
- Windows 使用本地慣例 (%APPDATA%) 以實現更好整合

**考慮的替代方案：**
- `~/.openspec/` — 簡單，但會造成家目錄混亂
- macOS 的 `~/Library/Application Support/` — 對 CLI 工具來說過於繁複

### 設定檔格式

**決策：** JSON (`config.json`)

**理由：**
- Node.js 原生支援（無需額外依賴）
- 易讀且可手動編輯
- 與 TypeScript 型別安全相容
- 符合 project.md 強調的「最低依賴性」原則

**考慮的替代方案：**
- YAML — 需依賴，且較易出錯
- TOML — 在 Node.js 生態較少見
- 僅用環境變數 — 結構化設定過於有限

### 設定檔結構

**決策：** 平面結構，型別明確，採用最小起步設計。

```typescript
interface GlobalConfig {
  featureFlags?: Record<string, boolean>;
}
```

**理由：**
- `featureFlags` 可控制新功能逐步釋出
- 選用欄位搭配預設值避免破壞性變更
- 平面結構易理解且方便後續擴展

### 載入策略

**決策：** 每次呼叫皆從磁碟讀取，不做快取。

```typescript
export function getGlobalConfig(): GlobalConfig {
  return loadConfigFromDisk();
}
```

**理由：**
- CLI 指令存活期短，快取反而增加複雜度
- 讀取小型 JSON 檔約 1 毫秒，幾乎無感
- 確保資料即時，不須負擔快取失效機制
- 實作簡單精煉

### 目錄建立

**決策：** 僅在儲存時建立目錄，讀取時不建立。

**理由：**
- 讀取操作無需產生空目錄
- 永不儲存設定的使用者不會遭遇無謂目錄產生
- 符合最低驚訝原則

## 風險 / 權衡

| 風險             | 緩解方式                        |
|------------------|-------------------------------|
| 設定檔損毀       | 解析錯誤時回傳預設值並記錄警告 |
| 權限問題         | 儲存前檢查寫入權限、清楚錯誤訊息 |
| 未來結構變更     | 使用選用欄位，必要時加版本欄位   |

## 開放問題

無 —— 本提案刻意保持簡潔。