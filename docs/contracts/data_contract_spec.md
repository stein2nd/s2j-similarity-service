<!--
目的：「入出力仕様」の明文化
-->

# S2J Similarity Service - 入出力仕様

本ドキュメントは、類似度算出における **入出力データ契約 (DTO)** を定義します。
本仕様は、PHP、TypeScript、REST API 間で共有される **Source of Truth** とします。

## 概要 `{@data_contract_spec:s-h001}`

* 本仕様は、REST、PHP、JS のすべてで共通の「コアロジックに対する契約」とします。
* スキーマは、将来的に OpenAPI として統合可能です。
* バリデーションは、Interfaces 層で実施することを推奨します。

本仕様は、下記を定義します。

* 類似度算出の入力データ構造
* 出力データ構造
* 型定義 (JSON、PHP、TypeScript)
* バリデーションルール
* エラー仕様

REST API など外部インターフェースでは、本契約をもとにした「変換レイヤ (Application)」を介して利用されます。

## 本仕様の位置付け `{@data_contract_spec:s-h002}`

本ドキュメントは、概念仕様であり、実行可能な契約は [OpenAPI 契約統合仕様](./openapi_spec.md) に定義されます。

## 類似度スコアの定義 `{@data_contract_spec:s-h003}`

### 設計意図 (ゴール) `{@data_contract_spec:s-h004}`

API レスポンスに含まれるスコアの意味を明確にします。

### 定義 `{@data_contract_spec:s-h005}`

* score は、0.0〜1.0の範囲を取る。
* 1.0に近いほど、意味的に類似している。

### 注意 `{@data_contract_spec:s-h006}`

スコアは、[類似度算出の仕様](../core/similarity_spec.md) に定義されたアルゴリズムにもとづきます。

## 空値の取り扱い `{@data_contract_spec:s-h007}`

### 設計意図 (ゴール) `{@data_contract_spec:s-h008}`

不正な入力による不具合を防ぎます。

### 設計方針 (規約) `{@data_contract_spec:s-h009}`

* 空文字列は、無効入力とします。
* 空配列は、エラーとします。

### 仕様 `{@data_contract_spec:s-h010}`

```plaintext
"" → ValidationError
[] → ValidationError
```

## 入力 DTO `{@data_contract_spec:s-dto}`

### フィールド定義 `{@data_contract_spec:s-h012}`

```json
{
  "vectorA": [number],
  "vectorB": [number],
  "model": "string"
}
```

### フィールド詳細 `{@data_contract_spec:s-h013}`

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| vectorA | number[] | 必須 | テキスト A の Embedding ベクトル |
| vectorB | number[] | 必須 | テキスト B の Embedding ベクトル |
| model | string | - | - |

### フィールド制約 `{@data_contract_spec:s-h014}`

vectorA と vectorB は、「同一モデル」から生成されている必要があります。

## 出力 DTO `{@data_contract_spec:s-dto-2}`

### フィールド定義 `{@data_contract_spec:s-h016}`

```json
{
  "similarityScore": number
}
```

### フィールド詳細 `{@data_contract_spec:s-h017}`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| similarityScore | number | 0.0〜1.0の類似度スコア |

## 型定義 `{@data_contract_spec:s-h018}`

### JSON Schema (概念定義) `{@data_contract_spec:s-json-schema}`

```json
{
  "SimilarityRequest": {
    "type": "object",
    "required": ["vectorA", "vectorB"],
    "properties": {
      "vectorA": {
        "type": "array",
        "items": { "type": "number" }
      },
      "vectorB": {
        "type": "array",
        "items": { "type": "number" }
      }
    }
  },
  "SimilarityResponse": {
    "type": "object",
    "required": ["similarityScore"],
    "properties": {
      "similarityScore": {
        "type": "number",
        "minimum": 0,
        "maximum": 1
      }
    }
  }
}
```

### PHP 型定義 `{@data_contract_spec:s-php}`

```php
class SimilarityRequest {
    /** @var float[] */
    public array $vectorA;

    /** @var float[] */
    public array $vectorB;
}

class SimilarityResponse {
    public float $similarityScore;
}
```

### TypeScript 型定義 `{@data_contract_spec:s-typescript}`

```ts
export type SimilarityRequest = {
  vectorA: number[];
  vectorB: number[];
};

export type SimilarityResponse = {
  similarityScore: number;
};
```

## Embedding 型定義 `{@data_contract_spec:s-embedding}`

### 設計意図 (ゴール) `{@data_contract_spec:s-h023}`

Embedding ベクトルをプロバイダ非依存で扱うための、統一フォーマットを定義します。

### 責務 `{@data_contract_spec:s-h024}`

* Embedding の構造を定義すること。
* 型安全を保証すること。

### 非責務 `{@data_contract_spec:s-h025}`

* Embedding の取得処理
* プロバイダ固有ロジック

### 型定義 (TypeScript) `{@data_contract_spec:s-typescript-2}`

```ts
export type Embedding = {
  vector: number[]
  dimension: number
  model: string
  provider: string
}
```

### フィールド定義 `{@data_contract_spec:s-h027}`

| フィールド | 説明 |
| --- | --- |
| vector | 埋め込みベクトル |
| dimension | ベクトル次元数 |
| model | 使用モデル |
| provider | プロバイダ識別子 |

### 制約 `{@data_contract_spec:s-h028}`

* `vector.length === dimension` を保証すること。
* dimension は、同一計算内で一致する必要があること。
* vector は、数値配列 (float) とすること。

### 正規化ルール `{@data_contract_spec:s-h029}`

* ベクトルは、unit vector (L2正規化) とすること。
* 正規化は、Strategy 実装側で実施すること。

### エラー仕様 `{@data_contract_spec:s-h030}`

Embedding 取得失敗時は、例外を throw します。

```ts
class EmbeddingError extends Error {
  provider: string
  cause?: unknown
}
```

## バリデーション `{@data_contract_spec:s-h031}`

### 必須チェック `{@data_contract_spec:s-h032}`

* `vectorA`、`vectorB` は、必須です。
* null、undefined は、不可です。

### 型チェック `{@data_contract_spec:s-h033}`

* 各要素は、number 型です。
* NaN、Infinity は、不可です。

### 構造チェック `{@data_contract_spec:s-h034}`

* 配列長は、一致していること。
* 配列長は、1以上。

### 範囲チェック `{@data_contract_spec:s-h035}`

* 要素値は、有限数であること。
* 出力スコアは、0.0〜1.0に収まること。

### モデル整合性 (重要制約) `{@data_contract_spec:s-h036}`

下記の制約を満たさない場合、類似度スコアの意味は保証されません。

* vectorA と vectorB は、「同一モデルから生成されたもの」でなければならない。

## エラー仕様 `{@data_contract_spec:s-h037}`

### エラーのレイヤ分類 `{@data_contract_spec:s-h038}`

本プロジェクトでは、エラーを下記のレイヤで分類します。
各レイヤの責務範囲で生成されたエラーは、上位レイヤで変換されます。

* Domain Error (Core)
* Application Error
* Infrastructure Error
* Transport Error (HTTP)

### エラー分類 `{@data_contract_spec:s-h039}`

| 種別 | 内容 |
| --- | --- |
| ValidationError | 入力不正 |
| InvalidArgumentError | 次元不一致 |
| CalculationError | 計算不可 (ゼロベクトル等) |

### エラー構造 (共通) `{@data_contract_spec:s-h040}`

```json
{
  "error": {
    "type": "ValidationError",
    "message": "Invalid input",
    "details": {}
  }
}
```

### エラー例 `{@data_contract_spec:s-h041}`

#### 次元の不一致 `{@data_contract_spec:s-h042}`

```json
{
  "error": {
    "type": "InvalidArgumentError",
    "message": "Vector dimensions do not match"
  }
}
```

#### 不正値 `{@data_contract_spec:s-h043}`

```json
{
  "error": {
    "type": "ValidationError",
    "message": "Vector contains NaN or Infinity"
  }
}
```

## エラー型定義 `{@data_contract_spec:s-h044}`

### 設計意図 (ゴール) `{@data_contract_spec:s-h045}`

API および SDK 間で、共通のエラー構造を定義します。

### 型定義 `{@data_contract_spec:s-h046}`

```ts id="error_shape"
export type ErrorResponse = {
  code: string
  message: string
  details?: unknown
}
```

### 注意 `{@data_contract_spec:s-h047}`

SDK では、ErrorResponse を DomainError に変換して throw します。

## エラー型 (DomainError) 統一 `{@data_contract_spec:s-domainerror}`

ApiClient では、すべてのエラーを DomainError に正規化します。

### 設計意図 (ゴール) `{@data_contract_spec:s-h049}`

* エラー処理を一貫させます。
* UI、Application 層での分岐を、単純化します。
* 外部 API 依存を、隠蔽します。

### 設計方針 (規約) `{@data_contract_spec:s-h050}`

* 外部エラーは、直接投げません。
* 必ず DomainError に変換します。
* 型で分類可能にします。

### 責務 `{@data_contract_spec:s-h051}`

* エラーを分類することと標準化すること。
* 「型安全なエラーハンドリング」を提供すること。

### 非責務 `{@data_contract_spec:s-h052}`

* UI 表示ロジック
* ログフォーマット

### エラー型定義 `{@data_contract_spec:s-h053}`

```ts
export type DomainError =
  | NetworkError
  | TimeoutError
  | ValidationError
  | ApiError
  | UnknownError;
```

### 各エラー `{@data_contract_spec:s-h054}`

```ts
export class NetworkError extends Error {
  readonly type = "NetworkError";
}

export class TimeoutError extends Error {
  readonly type = "TimeoutError";
}

export class ValidationError extends Error {
  readonly type = "ValidationError";
}

export class ApiError extends Error {
  readonly type = "ApiError";
  constructor(public status: number, message: string) {
    super(message);
  }
}

export class UnknownError extends Error {
  readonly type = "UnknownError";
}
```

### 変換ルール `{@data_contract_spec:s-h055}`

| 元エラー | DomainError |
| --- | --- |
| fetch 失敗 | NetworkError |
| AbortError | TimeoutError |
| Zod 失敗 | ValidationError |
| HTTP `4xx`/`5xx` | ApiError |
| その他 | UnknownError |

## `nullable`、`undefined` の意味 `{@data_contract_spec:s-nullable-undefined}`

### 設計意図 (ゴール) `{@data_contract_spec:s-h057}`

フィールドの欠如と null 値の意味を明確に区別します。

### 定義 `{@data_contract_spec:s-h058}`

* `undefined`: フィールド自体が存在しない
* `nullable`: フィールドは存在し、値として null を許容する

### 例 `{@data_contract_spec:s-h059}`

```ts id="ts_example"
type Example = {
  name: string
  description?: string | null
}
```

### 注意 `{@data_contract_spec:s-h060}`

`nullable`、`undefined` の使い分けは、[OpenAPI 契約の統合仕様](./openapi_spec.md) に従います。
