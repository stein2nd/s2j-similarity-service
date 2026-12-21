<!--
目的：「OpenAPI 契約統合仕様」の明文化
-->

# S2J Similarity Service - OpenAPI 契約の統合仕様

本ドキュメントは、Contracts 層における API 契約を、OpenAPI 形式で統合するための方針を定義します。

## 設計意図 (ゴール) `{@openapi_spec:s-h001}`

* API 契約を、単一の Source of Truth とします。
* 型定義、バリデーション、クライアント生成を自動化します。
* PHP、TypeScript、REST の整合性を保証します。

## 設計方針 (規約) `{@openapi_spec:s-h002}`

* OpenAPI を、契約の最上位定義とします。
* JSON Schema は、OpenAPI から生成します。
* 型定義 (TS、PHP) は、それぞれ異なる視点で投影し、自動生成します。
* DTO、TypeScript 型、cliant は、すべて同一の Schema から生成します。

### Source of Truth `{@openapi_spec:s-source-of-truth}`

OpenAPI 定義を、本プロジェクトにおける唯一の契約定義 (Source of Truth) とします。

* [契約 - 入出力仕様](./data_contract_spec.md) は、説明用ドキュメントとします。
* 実際の型、バリデーション、API 仕様は、OpenAPI に従います。

## 対象範囲 `{@openapi_spec:s-h004}`

OpenAPI は、下記を対象とします。

* REST API エンドポイント
* リクエスト DTO、レスポンス DTO
* エラー構造

## 非対象 (Out of Scope) `{@openapi_spec:s-out-of-scope}`

* Embedding Provider API
* 外部サービスの契約
* Core ロジック
* 内部データ構造

「Embedding Provider API」「外部サービスの契約」は、Strategy パターンにより抽象化されます。

## 期待効果 `{@openapi_spec:s-h006}`

* 契約と実装の、乖離防止
* フロントエンドとの、整合性確保
* 開発効率の向上

## Contracts との関係 `{@openapi_spec:s-contracts}`

* `data_contract_spec.md` は、概念仕様です。
* OpenAPI は、実行可能な仕様です。

## Strategy パターンとの関係 `{@openapi_spec:s-strategy}`

Embedding API は、下記の理由から、OpenAPI の対象外とします。

* 外部依存であるため
* Strategy により抽象化されるため

## 型生成 `{@openapi_spec:s-h009}`

OpenAPI 定義から、下記を生成します。

* TypeScript 型
* Zod スキーマ (ランタイム検証)
* API クライアント

## 型定義ルール (`required`、`nullable`、`enum`) `{@openapi_spec:s-required-nullable-enum}`

### 設計意図 (ゴール) `{@openapi_spec:s-h011}`

OpenAPI と各言語 (TypeScript、PHP) の型不整合を防ぎ、codegen の安定性を確保します。

### 設計方針 (規約) `{@openapi_spec:s-h012}`

* `required` によって、必須項目を明示します。
* `null` と未定義 (`undefined`) を明確に区別します。
* `enum` は、完全列挙とします。

### 責務 `{@openapi_spec:s-h013}`

* OpenAPI 記述の厳密性を確保すること。
* codegen の安定性を保証すること。

### 非責務 `{@openapi_spec:s-h014}`

* DTO の利用方法
* 実行時バリデーション
* UI 表現

### `required` のルール `{@openapi_spec:s-required}`

* `required` に含まれるフィールドは、必須とします。
* `required` に含まれない場合、そのフィールドは `optional` とします。

```yaml id="required_example"
type: object
required:
  - text
properties:
  text:
    type: string
  metadata:
    type: string
```

### `nullable` のルール `{@openapi_spec:s-nullable}`

* `nullable` は、「値として null を許容する」ことを意味します。
* `undefined` (未定義) とは別概念とします。

```yaml id="nullable_example"
type: object
properties:
  description:
    type: string
    nullable: true
```

### `enum` のルール `{@openapi_spec:s-enum}`

* `enum` は、すべての許容値を列挙します。
* 不明な値は、許容しません。

```yaml id="enum_example"
type: string
enum:
  - openai
  - claude
  - gemini
```

### TypeScript へのマッピング `{@openapi_spec:s-typescript}`

| OpenAPI | TypeScript |
| --- | --- |
| `required` | 必須プロパティ |
| `optional` | `?` |
| `nullable` | `\| null` |

### PHP へのマッピング `{@openapi_spec:s-php}`

| OpenAPI | PHP |
| --- | --- |
| `required` | non-null |
| `optional` | `?Type` または未設定 |
| `nullable` | `?Type` |

### 禁止事項 `{@openapi_spec:s-h020}`

* `nullable` と `required` の意味を混同すること。
* `enum` を省略する (string で逃げる) こと。
* `optional` + `nullable` を無秩序に併用すること。

## バリデーション `{@openapi_spec:s-h021}`

* ランタイム検証は、Zod により実施します。
* スキーマは、OpenAPI から生成します。

## OpenAPI におけるバージョン `{@openapi_spec:s-openapi}`

### 設計方針 (規約) `{@openapi_spec:s-h023}`

* `info.version` に API バージョンを記載します。
* `servers` に `versioned path` を含めます。

### 例 `{@openapi_spec:s-h024}`

```yaml id="openapi_version"
info:
  version: "1.0.0"

servers:
  - url: https://api.example.com/v1
```

### 注意 `{@openapi_spec:s-h025}`

URL パスのバージョンと、整合性を保つこと。
