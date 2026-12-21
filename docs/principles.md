<!-- 
 設計原則
 -->

# S2J Similarity Service - 設計原則

## 設計意図、設計方針、非対象 `{@principles:s-h001}`

### 設計意図 (ゴール) `{@principles:s-h002}`

本プロジェクトの、全仕様に共通する設計ルールを定義します。

### 原則 `{@principles:s-h003}`

#### 1. Source of Truth `{@principles:s1}`

* API 契約は OpenAPI に集約する
* docs は人間向け説明
* 生成物は派生物

#### 2. 生成物の扱い `{@principles:s2}`

* generated ディレクトリは編集禁止
* 変更は必ず OpenAPI 経由

#### 3. 依存方向 `{@principles:s3}`

```mermaid
flowchart TD
  A["Interfaces"] --> B["Application"]
  B --> C["Core"]
  A --> D["Contracts"]
  E["Infrastructure"] --> D["Contracts"]
```

#### 4. 責務分離 `{@principles:s4}`

| 層 | 責務 |
| --- | --- |
| Core | 純粋ロジック |
| Contracts | 型 |
| Infrastructure | 外部依存 |
| Interfaces | I/O |

#### 5. ランタイム戦略 `{@principles:s5}`

* ランタイム分岐は、ビルドで解決
* 実行時判定は、禁止

#### 6. examples 中心設計 `{@principles:s6}`

* examples が唯一の実行コード
* README / Playground / Test は全てそこから生成
