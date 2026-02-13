# CLI Diff 指令規範

## 目的

`openspec diff` 指令提供開發人員一個視覺化的比較方式，讓他們能夠檢視建議的規範變更與目前部署的規範之間的差異。

## 指令語法

```bash
openspec diff [change-name]
```

## 行為

### 無參數時

當執行 `openspec diff` 無參數時  
則列出 `changes/` 目錄下所有可用的變更（不包含已封存的）  
並提示用戶選擇一個變更。

### 指定變更名稱時

當執行 `openspec diff <change-name>` 時  
則比較 `changes/<change-name>/specs/` 中所有規範檔與 `specs/` 中對應檔案的內容。

### 差異輸出

對每個變更中的規範檔案：  
- 若檔案兩處皆存在，則顯示統一 diff  
- 若僅於變更目錄中存在，則顯示為新增檔案（所有行前加 `+`）  
- 若僅於目前規範目錄中存在，則顯示為刪除檔案（所有行前加 `-`）

### 顯示格式

diff 採用標準統一 diff 格式：  
- 移除的內容行首加 `-`  
- 新增的內容行首加 `+`  
- 無變動的上下文行無任何前綴  
- 檔案標頭顯示比較的路徑資訊

### 顏色支援

當終端機支援顏色時：  
- 被移除的行以紅色顯示  
- 新增的行以綠色顯示  
- 檔案標頭以粗體顯示  
- 上下文行以預設顏色顯示

### 錯誤處理

- 若指定的變更不存在，則顯示錯誤訊息 `"Change '<name>' not found"`  
- 若指定變更目錄中無 `specs` 子目錄，則顯示 `"No spec changes found for '<name>'"`  
- 若找不到 `changes` 目錄，則顯示 `"No OpenSpec changes directory found"`

## 範例

```bash
# 查看特定變更的差異
$ openspec diff add-auth-feature

--- specs/user-auth/spec.md
+++ changes/add-auth-feature/specs/user-auth/spec.md
@@ -10,6 +10,8 @@
 Users SHALL authenticate with email and password.
 
+Users MAY authenticate with OAuth providers.
+
 WHEN credentials are valid THEN issue JWT token.

# 列出所有變更並選擇
$ openspec diff
Available changes:
  1. add-auth-feature
  2. update-payment-flow
  3. add-status-command
Select a change (1-3): 
```