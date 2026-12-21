<!--
目的：「モデルの型、設定配列、メタキー、option、データフロー、データ更新内容」の明文化
-->

# S2J Similarity Service - データ辞書

本ドキュメントは、本プロジェクトで扱うデータ型の **意味、制約、利用文脈** を定義します。
本仕様は、Contracts 層における **Source of Truth (意味定義)** とします。

## 概要 `{@data_dictionary:s-h001}`

本仕様は、下記を定義します。

* 各データ型の意味 (Semantic)
* 型 (Type)
* 制約 (Constraints)
* 利用箇所 (Usage)

## 非対象 (Out of Scope) `{@data_dictionary:s-out-of-scope}`

* 永続化データ構造 (DB スキーマ)
* キャッシュ実装
* UI 表示形式

## 一貫性ルール `{@data_dictionary:s-h003}`

### ベクトル整合性 `{@data_dictionary:s-h004}`

* 同一モデルで生成された Embedding のみ、比較可能です。

### 型の一貫性 `{@data_dictionary:s-h005}`

* JSON、PHP、TypeScript で、同一意味を維持します。

### 正規化の一貫性 `{@data_dictionary:s-h006}`

* スコアは、常に0〜1に正規化されます。

## 基本データ型 `{@data_dictionary:s-h007}`

### 1. EmbeddingVector `{@data_dictionary:s1}`

#### 定義 `{@data_dictionary:s-h009}`

テキストを、数値ベクトルに変換したものです。

* 各要素は、意味空間における特徴量を表します。
* 同一モデルで生成されたベクトル同士のみ、比較可能です。

#### 型 `{@data_dictionary:s-h010}`

```plaintext id="type_embedding"
float[]
```

#### 制約 `{@data_dictionary:s-h011}`

* 配列長は、1以上の固定です (同一モデル内で一致)。
* 要素は、有限数です (NaN、Infinity 不可)。

#### 利用箇所 `{@data_dictionary:s-h012}`

* [コア - 類似度算出の仕様](../core/similarity_spec.md) (入力)
* [契約 - 外部 API 仕様](./embedding_api_spec.md) (出力)

### 2. SimilarityScore `{@data_dictionary:s2}`

#### 定義 `{@data_dictionary:s-h014}`

2つのテキストの、意味的近さを表すスコアです。

#### 型 `{@data_dictionary:s-h015}`

```plaintext id="type_score"
float
```

#### 範囲 `{@data_dictionary:s-h016}`

```plaintext id="range_score"
0.0 <= score <= 1.0
```

#### 意味 `{@data_dictionary:s-h017}`

* 0.0: 無関係
* 0.5: 中程度の関連
* 1.0: 意味的にほぼ同一

#### 制約 `{@data_dictionary:s-h018}`

* 正規化済み (cosine similarity 変換後)
* 浮動小数の誤差を考慮し、clamp される

#### 利用箇所 `{@data_dictionary:s-h019}`

* [コア - 類似度算出の仕様](../core/similarity_spec.md) (出力)
* [契約 - 入出力仕様](./data_contract_spec.md)

### 3. InputText `{@data_dictionary:s3}`

#### 定義 `{@data_dictionary:s-h021}`

Embedding 対象となる、自然言語テキスト (日本語、英語など) です。

#### 型 `{@data_dictionary:s-h022}`

```plaintext id="type_text"
string
```

#### 制約 `{@data_dictionary:s-h023}`

* (trim 後) 空文字は、不可です。
* 最大長は、プロバイダ制約に依存します。

#### 利用箇所 `{@data_dictionary:s-h024}`

* [契約 - 外部 API 仕様](./embedding_api_spec.md) (入力)

### 4. ModelIdentifier `{@data_dictionary:s4}`

#### 定義 `{@data_dictionary:s-h026}`

Embedding モデルを識別する文字列で、Embedding の生成方法を決定します。

#### 型 `{@data_dictionary:s-h027}`

```plaintext id="type_model"
string
```

#### 制約 `{@data_dictionary:s-h028}`

* プロバイダに依存します。
* 未指定時は、デフォルトモデルを使用します。

#### 利用箇所 `{@data_dictionary:s-h029}`

* [契約 - 外部 API 仕様](./embedding_api_spec.md)

## 複合データ型 (DTO) `{@data_dictionary:s-dto}`

### 1. SimilarityRequest `{@data_dictionary:s1-2}`

#### 定義 `{@data_dictionary:s-h032}`

類似度計算の入力です。

#### 構造 `{@data_dictionary:s-h033}`

```plaintext id="dto_req"
{
  vectorA: EmbeddingVector
  vectorB: EmbeddingVector
}
```

#### 制約 `{@data_dictionary:s-h034}`

* vectorA と vectorB は、同一次元です。

#### 利用箇所 `{@data_dictionary:s-h035}`

* [契約 - 入出力仕様](./data_contract_spec.md)

### 2. SimilarityResponse `{@data_dictionary:s2-2}`

#### 定義 `{@data_dictionary:s-h037}`

類似度計算の結果です。

#### 構造 `{@data_dictionary:s-h038}`

```plaintext id="dto_res"
{
  similarityScore: SimilarityScore
}
```

### 3. EmbeddingRequest `{@data_dictionary:s3-2}`

#### 定義 `{@data_dictionary:s-h040}`

Embedding API コールの入力です。

#### 構造 `{@data_dictionary:s-h041}`

```plaintext id="dto_embed_req"
{
  text: InputText
  model?: ModelIdentifier
}
```

### 4. EmbeddingResponse `{@data_dictionary:s4-2}`

#### 定義 `{@data_dictionary:s-h043}`

Embedding API コールの結果です。

#### 構造 `{@data_dictionary:s-h044}`

```plaintext id="dto_embed_res"
{
  vector: EmbeddingVector
  dimension: number
}
```

#### 制約 `{@data_dictionary:s-h045}`

* dimension === vector.length

## 補助概念 `{@data_dictionary:s-h046}`

### 1. Dimension `{@data_dictionary:s1-3}`

#### 定義 `{@data_dictionary:s-h048}`

ベクトルの次元数です。

#### 型 `{@data_dictionary:s-h049}`

```plaintext id="type_dim"
integer
```

#### 制約 `{@data_dictionary:s-h050}`

* 1以上で、モデルごとに固定です。

### 2. NormalizedScore `{@data_dictionary:s2-3}`

#### 定義 `{@data_dictionary:s-h052}`

正規化済みスコアです。[SimilarityScore](#2-similarityscore) と同義 (概念名) です。
