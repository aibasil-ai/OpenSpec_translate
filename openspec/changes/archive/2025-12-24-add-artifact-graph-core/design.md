## 內容說明

此實作針對 artifact POC 分析中的「Slice 1: 什麼已經準備好了？」。核心概念是將檔案系統當作資料庫來使用 —— 透過檔案是否存在來判斷 artifact 是否完成，讓系統保持無狀態 (stateless)，且方便版本控制。

此模組將與現有的 OpenSpec 系統並存，作為一種平行能力，未來有可能做遷移或整合。

## 目標 / 非目標

**目標：**
- 純粹的依賴圖邏輯，無副作用
- 無狀態的狀態檢測（每次查詢時重新掃描檔案系統）
- 支援多檔案 artifact 的 glob 模式（例如 `specs/*.md`）
- 從 YAML 架構載入 artifact 定義
- 計算拓撲排序的構建順序
- 判斷基於相依完成狀態的「ready」artifacts

**非目標：**
- CLI 指令（Slice 4）
- 多重變更管理（Slice 2）
- 模板解析及增強（Slice 3）
- agent 整合或 Claude 指令
- 取代現有 OpenSpec 功能

## 決策

### 決策：將檔案系統當作資料庫

使用檔案存在性來檢測狀態，而非使用獨立狀態檔案。

**理由：**
- 無狀態 — 不會有狀態損壞問題
- Git 友善 — 狀態是由已提交的檔案產生
- 簡單 — 不會有狀態檔與檔案本體不同步問題

**考量過的替代方案：**
- JSON/SQLite 狀態檔：較複雜、同步問題多、非 Git 友善
- Git metadata：過度綁定 git，實作複雜

### 決策：使用 Kahn 演算法做拓撲排序

使用 Kahn 演算法計算建置順序。

**理由：**
- 廣為人知，複雜度 O(V+E)
- 內建循環偵測
- 產生穩定可預測的排序

### 決策：支援 Glob Pattern

Artifact 的 `generates` 欄位支援 glob 模式，如 `specs/*.md`。

**理由：**
- 允許多個檔案符合單一 artifact 定義
- 常用於多檔規格目錄
- 使用標準 glob 語法

### 決策：完成集合為不可變 Set

以不可變的 Set 儲存完成狀態 artifact ID。

**理由：**
- 函式式風格，易推理
- 每次查詢重新產生狀態，不需變異
- 明確區隔圖形結構與執行時狀態
- 檔案系統只能判斷完成與未完成二元狀態

**備註：** `inProgress` 及 `failed` 狀態留給未來的 slice，因需外部狀態追蹤（例如狀態檔），而僅靠檔案存在性無法判斷。

### 決策：使用 Zod 做結構定義驗證

使用 Zod 驗證 YAML 架構結構並推導 TypeScript 型別。

**理由：**
- 已是專案依賴 (v4.0.17)，用於 `src/core/schemas/`
- 可透過 `z.infer<>` 推導型別，維持型別單一真實來源
- 執行時驗證並提供詳細錯誤訊息
- 配合既有專案模式(`base.schema.ts`、`config-schema.ts`)

**考量過的替代方案：**
- 手動驗證：需要較多程式碼、易出錯、無型別推導
- JSON Schema：需額外依賴，TypeScript 整合度較差
- io-ts：非既有依賴，學習曲線較陡峭

### 決策：雙層架構解析

Schema 從全域使用者資料目錄載入，找不到則回退內建。

**解析順序：**
1. `${XDG_DATA_HOME:-~/.local/share}/openspec/schemas/<name>.yaml` — 全域使用者覆蓋
2. `<package>/schemas/<name>.yaml` — 內建預設

**理由：**
- 遵守 XDG Base Directory 規範（schema 屬資料非設定）
- 呼應既有 `getGlobalConfigDir()` 模式 (`src/core/global-paths.ts`)
- 內建檔案隨套件打包，不自動複製
- 使用者透過全域資料目錄自訂
- 簡化設計，無專案層覆寫（未來可擴充）

**XDG 相容性：**
- 使用環境變數 `XDG_DATA_HOME`（跨平台）
- Unix/macOS 預設 `~/.local/share/openspec/`
- Windows 預設 `%LOCALAPPDATA%/openspec/`

**考量過的替代方案：**
- 專案層覆寫：較複雜，初期不需要
- 自動複製到使用者空間：易造成版本差異、更新困難
- `XDG_CONFIG_HOME` 設定目錄：Schema 是流程定義（data），非設定（config）

### 決策：`template` 欄位需解析但不需在本 slice 解譯

Schema YAML 裡的 `template` 欄位為必填，以保持完整，但模板解譯留待 Slice 3。

**理由：**
- Slice 1 專注於「什麼準備好了？」—— 僅處理依賴與完成狀態查詢
- 模板路徑語法檢查（非空字串）但未解析
- 保持 Slice 1 模組單純、易測試

### 決策：循環依賴錯誤格式

循環錯誤會列出所有循環內的 artifact ID，方便除錯。

**格式：** `"Cyclic dependency detected: A → B → C → A"`

**理由：**
- 顯示完整循環路徑，而非僅提醒存在循環
- 可行動提示，開發者明確知道須修正哪些 artifact
- 與 Kahn 演算法循環偵測訊息吻合

## 資料結構

**Zod 架構（唯一資料來源）：**

```typescript
import { z } from 'zod';

// Artifact 定義結構
export const ArtifactSchema = z.object({
  id: z.string().min(1, 'Artifact ID is required'),
  generates: z.string().min(1),      // 例如 "proposal.md" 或 "specs/*.md"
  description: z.string(),
  template: z.string(),              // 模板檔案路徑
  requires: z.array(z.string()).default([]),
});

// 完整 schema YAML 結構
export const SchemaYamlSchema = z.object({
  name: z.string().min(1, 'Schema name is required'),
  version: z.number().int().positive(),
  description: z.string().optional(),
  artifacts: z.array(ArtifactSchema).min(1, 'At least one artifact required'),
});

// TypeScript 型別推導
export type Artifact = z.infer<typeof ArtifactSchema>;
export type SchemaYaml = z.infer<typeof SchemaYamlSchema>;
```

**執行時狀態（非 Zod，內部使用）：**

```typescript
// Slice 1：簡單以檔案系統追蹤完成狀態
type CompletedSet = Set<string>;

// 回傳阻塞查詢結果型別
interface BlockedArtifacts {
  [artifactId: string]: string[];  // artifact -> 未解決的依賴清單
}

interface ArtifactGraphResult {
  completed: string[];
  ready: string[];
  blocked: BlockedArtifacts;
  buildOrder: string[];
}
```

## 檔案結構

```
src/core/artifact-graph/
├── index.ts           # 對外匯出
├── types.ts           # Zod 架構及型別定義
├── graph.ts           # ArtifactGraph 類別
├── state.ts           # 狀態偵測邏輯
├── resolver.ts        # Schema 解析 (全域 → 內建)
└── schemas/           # 內建 schema 定義（套件級別）
    ├── spec-driven.yaml   # 預設：proposal → specs → design → tasks
    └── tdd.yaml           # 替代方案：tests → implementation → docs
```

**Schema 解析路徑：**
- 全域使用者覆寫：`${XDG_DATA_HOME:-~/.local/share}/openspec/schemas/<name>.yaml`
- 套件內建：`src/core/artifact-graph/schemas/<name>.yaml`（隨套件包）

## 風險 / 折衷

| 風險               | 緩解措施                         |
|--------------------|----------------------------------|
| Glob pattern 邊界狀況 | 使用成熟且經測試 glob 函式庫（如 fast-glob） |
| 循環依賴偵測       | Kahn 演算法內建，自動失敗並提供明確錯誤   |
| Schema 版本演進     | 在 schema 中設版本欄位，讀入時驗證          |

## 未解決問題

無 — 所有問題已於決策區解決。