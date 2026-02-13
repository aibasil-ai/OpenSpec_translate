## 新增需求

### 需求：變更指令

系統應提供一個 `change` 指令，其子指令用於顯示、列出及驗證變更建議。

#### 場景：以 JSON 顯示變更

- **當** 執行 `openspec change show update-error --json`
- **則** 解析 markdown 變更檔案
- **且** 提取變更結構與差異內容
- **並** 輸出有效的 JSON 至標準輸出

#### 場景：列出所有變更

- **當** 執行 `openspec change list`
- **則** 掃描 openspec/changes 目錄
- **且** 回傳所有待處理變更清單
- **並** 支援使用 `--json` 標誌以 JSON 格式輸出

#### 場景：只顯示需求變更

- **當** 執行 `openspec change show update-error --requirements-only`
- **則** 只顯示需求變更（新增/修改/移除/重新命名）
- **且** 不包含變更原因與細節說明部分

#### 場景：驗證變更結構

- **當** 執行 `openspec change validate update-error`
- **則** 解析變更檔案
- **且** 以 Zod schema 進行驗證
- **並** 確保差異格式正確無誤

### 需求：舊版相容性

系統應保持對現有 `list` 指令的向下相容，並顯示除錯提示。

#### 場景：舊版 list 指令

- **當** 執行 `openspec list`
- **則** 顯示目前的變更清單（現有行為）
- **且** 顯示除錯提示：「注意：`openspec list` 已棄用。請改用 `openspec change list`。」

#### 場景：舊版 list 指令加 --all 旗標

- **當** 執行 `openspec list --all`
- **則** 顯示所有變更（現有行為）
- **且** 顯示同樣的除錯提示