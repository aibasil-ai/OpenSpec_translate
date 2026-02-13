# 多語言指南

設定 OpenSpec 以產生非英語的檔案。

## 快速設定

在你的 `openspec/config.yaml` 中加入語言指令：

```yaml
schema: spec-driven

context: |
  Language: Portuguese (pt-BR)
  All artifacts must be written in Brazilian Portuguese.

  # 你的其他專案上下文...
  Tech stack: TypeScript, React, Node.js
```

完成了。所有產生的檔案現在都會使用葡萄牙語。

## 語言範例

### 葡萄牙語（巴西）

```yaml
context: |
  Language: Portuguese (pt-BR)
  All artifacts must be written in Brazilian Portuguese.
```

### 西班牙語

```yaml
context: |
  Idioma: Español
  Todos los artefactos deben escribirse en español.
```

### 中文（簡體）

```yaml
context: |
  语言：中文（简体）
  所有产出物必须用简体中文撰写。
```

### 日語

```yaml
context: |
  言語：日本語
  すべての成果物は日本語で作成してください。
```

### 法語

```yaml
context: |
  Langue : Français
  Tous les artefacts doivent être rédigés en français.
```

### 德語

```yaml
context: |
  Sprache: Deutsch
  Alle Artefakte müssen auf Deutsch verfasst werden.
```

## 小提示

### 處理專業術語

決定如何處理技術專用術語：

```yaml
context: |
  Language: Japanese
  Write in Japanese, but:
  - Keep technical terms like "API", "REST", "GraphQL" in English
  - Code examples and file paths remain in English
```

### 與其他上下文結合使用

語言設定會與其他專案上下文同時生效：

```yaml
schema: spec-driven

context: |
  Language: Portuguese (pt-BR)
  All artifacts must be written in Brazilian Portuguese.

  Tech stack: TypeScript, React 18, Node.js 20
  Database: PostgreSQL with Prisma ORM
```

## 驗證

要確認語言設定正在生效：

```bash
# 查看指令內容 - 會顯示你的語言上下文
openspec instructions proposal --change my-change

# 輸出會包含你的語言上下文
```

## 相關文件

- [自訂指南](./customization.md) - 專案設定選項
- [工作流程指南](./workflows.md) - 完整工作流程說明