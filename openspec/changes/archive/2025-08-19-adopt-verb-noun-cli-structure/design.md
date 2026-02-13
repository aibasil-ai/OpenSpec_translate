# 設計：採用動詞–名詞 CLI 結構

## 概述
我們將以動詞命令（`list`、`show`、`validate`、`diff`、`archive`）作為主要介面，並在一個版本中保留名詞命令（`spec`、`change`）作為已過時的別名。

## 決策

1. 保持路由集中管理於 `src/cli/index.ts`。
2. 在 `openspec list` 中新增 `--specs` / `--changes` 選項，預設為 `--changes`。
3. 對 `openspec change list` 以及更廣義的任何 `openspec change ...` 和 `openspec spec ...` 子命令顯示棄用警告。
4. 除了說明文字之外，不改變 `show` / `validate` 的行為；它們已支援 `--type` 來解決歧義。

## 向後相容性
所有基於名詞的命令仍然可用，並附有明確的棄用警告，指引用戶使用以動詞為先的對應命令。

## 範圍外
`openspec list` 不同模式下的 JSON 輸出一致性及 `show --specs` / `--changes` 的發現機制將於後續進行。