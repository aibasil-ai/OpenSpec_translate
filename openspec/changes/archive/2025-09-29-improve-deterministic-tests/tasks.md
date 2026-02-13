# 實作工作項目

## 1. 測試隔離
- [x] 1.1 為每個測試套件建立臨時 fixture 根目錄 (openspec/changes, openspec/specs)
- [x] 1.2 在測試中使用 process.chdir 切換至臨時根目錄
- [x] 1.3 每次測試後還原原始工作目錄並清除臨時目錄

## 2. 確定性發現
- [x] 2.1 實作 getActiveChangeIds(root?)，只包含有 proposal.md 的資料夾
- [x] 2.2 實作 getSpecIds(root?)，只包含有 spec.md 的資料夾
- [x] 2.3 回傳排序結果，以避免 fs.readdir 順序變異

## 3. 指令整合
- [x] 3.1 確保 change/show/validate 指令依賴當前工作目錄及發現輔助函式
- [x] 3.2 保持執行時行為不變，對終端使用者透明

## 4. 驗證
- [x] 4.1 將相關指令測試 (show, spec, validate, change) 改為使用隔離式 fixture
- [x] 4.2 驗證測試在不同環境下穩定通過
- [x] 4.3 確認測試期間不讀取真實倉庫狀態

## 5. 選項（目前不需要）
- [x] 5.1 在發現輔助函式增加可選 root 參數（預設為 process.cwd()）