<!--
目的：「外部 API 仕様」の明文化
-->

# S2J Similarity Service - 外部 API 仕様

本ドキュメントは、Embedding 生成に利用する外部 API との **契約仕様** を定義します。
本仕様は、プロバイダ (OpenAI、Claude、Gemini 等) に依存しない、**抽象インターフェース** として扱います。

## 概要 `{@embedding_api_spec:s-h001}`

* 本仕様は、Provider 非依存の契約です。
* 実装は、OpenAI、Claude、Gemini 等に対応可能とします。
* 将来的なプロバイダ追加に影響しない設計とします。

本仕様は、下記を定義します。

* Embedding 生成 API の抽象インターフェース
* 入出力データ構造
* プロバイダ差異の吸収方針
* エラーおよびリトライ方針

## 本仕様の位置付け `{@embedding_api_spec:s-h002}`

本仕様は、Embedding 生成の「抽象契約」を定義します。

具体的な HTTP 通信や、SDK コールは、Infrastructure 層で実装されます。

## 設計意図、方針、非対象 `{@embedding_api_spec:s-h003}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h004}`

Embedding プロバイダやモデルの変更に対して、**コール側の実装変更を最小化します**。

### 設計方針 (規約) `{@embedding_api_spec:s-h005}`

* プロバイダ依存を、Infrastructure 層に閉じ込めます。
* Contracts 層では、抽象インターフェースのみ定義します。
* レスポンス形式を統一します。

### 非対象 (Out of Scope) `{@embedding_api_spec:s-out-of-scope}`

* 各プロバイダ固有の詳細仕様
* API キー管理の実装
* ネットワーク通信の具体実装

## 本仕様の責務 `{@embedding_api_spec:s-h007}`

本仕様は、下記のみを扱います。

* テキストから Embedding Vector に契約を変換すること。
* API コールの入力/出力を定義すること。
* エラーを分類すること。

## 用語、前提 `{@embedding_api_spec:s-h008}`

* **Embedding**
  * テキストを、数値ベクトルに変換したものです。
* **Provider**
  * Embedding を提供する、外部サービスです。
* **Model**
  * Embedding 生成に使用する、モデル識別子です。

## 命名統一と廃止 `{@embedding_api_spec:s-h009}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h010}`

抽象インターフェースの重複を排除し、実装の一貫性を確保します。

### 設計方針 (規約) `{@embedding_api_spec:s-h011}`

* EmbeddingStrategyInterface を唯一の抽象とします。
* EmbeddingProvider という名称は、廃止します。

### 廃止ルール `{@embedding_api_spec:s-h012}`

* 新規コードで、EmbeddingProvider を使用してはならない
* 既存記述は、すべて EmbeddingStrategyInterface に置換する

### 補足 `{@embedding_api_spec:s-h013}`

Strategy が「プロバイダの役割」を兼ねます。

## API キーの取り扱い `{@embedding_api_spec:s-api}`

### 設計方針 (規約) `{@embedding_api_spec:s-h015}`

* API キーは、Strategy に注入されます。
* Strategy は、API コール時にのみ利用します。
* 内部状態として保持してよい。

### 非責務 `{@embedding_api_spec:s-h016}`

* API キーの生成・保存
* セキュリティポリシー管理

## 入力サイズ制限 `{@embedding_api_spec:s-h017}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h018}`

外部 API 制限による失敗を防ぎます。

### 設計方針 (規約) `{@embedding_api_spec:s-h019}`

* 最大トークン数を考慮します。
* 必要に応じて分割処理を行います。

### 非責務 `{@embedding_api_spec:s-h020}`

* 自動要約

## 入力 DTO `{@embedding_api_spec:s-dto}`

### フィールド定義 `{@embedding_api_spec:s-h022}`

```json id="input_embed"
{
  "text": "string",
  "model": "string"
}
```

### フィールド詳細 `{@embedding_api_spec:s-h023}`

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| text  | string | 必須 | Embedding 対象テキスト |
| model | string | 任意 | 使用するモデル識別子 |

## 出力 DTO `{@embedding_api_spec:s-dto-2}`

### フィールド定義 `{@embedding_api_spec:s-h025}`

```json id="output_embed"
{
  "vector": [number],
  "dimension": number
}
```

### フィールド詳細 `{@embedding_api_spec:s-h026}`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| vector | number[] | Embedding ベクトル |
| dimension | number | ベクトル次元数 |

## Strategy パターンとの関係 `{@embedding_api_spec:s-strategy}`

本仕様は、EmbeddingStrategyInterface の契約を定義します。

* Strategy 実装は、Infrastructure 層に属します。
* Contracts は、インターフェースのみ定義します。

## 抽象インターフェース `{@embedding_api_spec:s-h028}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h029}`

外部 Embedding API プロバイダを差し替え可能にする、唯一の抽象契約を定義します。

### 設計方針 (規約) `{@embedding_api_spec:s-h030}`

* プロバイダ差異を吸収する単一契約とします。
* model は、optional とします。
* 戻り値は、正規化済みベクトルとします。

* 抽象は、EmbeddingStrategyInterface のみとします。
* 旧称 EmbeddingProvider は、廃止し、使用しません。
* すべてのプロバイダ実装は、本インターフェースを実装します。

### 責務 `{@embedding_api_spec:s-h031}`

* Embedding 取得を抽象化すること。

### 非責務 `{@embedding_api_spec:s-h032}`

* API キー管理
* リトライ制御
* キャッシュ

### インターフェース (唯一の契約) `{@embedding_api_spec:s-h033}`

```php id="emb_interface"
namespace S2J\Similarity\Contracts;

interface EmbeddingStrategyInterface
{
    /**
     * @return float[] 正規化済みベクトル
     */
    public function embed(
        string $text,
        ?string $model = null
    ): array;
}
```

### 配置ルール (重要) `{@embedding_api_spec:s-h034}`

* 本インターフェースは **手書きコードとして Contracts に配置** します。
* DTO (codegen) とは別ディレクトリに分離します。

```plaintext
src/
  Contracts/
    EmbeddingStrategyInterface.php   ← 手書き (本契約)
    DTO/                             ← codegen (OpenAPI)
```

### 注意 `{@embedding_api_spec:s-h035}`

* 旧来の `EmbeddingProvider` という名称は、使用しません。
* ドキュメント・実装ともに本インターフェースに統一します。
* DTO は、外部入出力の表現。本インターフェースは、振る舞い契約。両者は、責務が異なるため、混在させてはなりません。

## Embedding Strategy / Adapter `{@embedding_api_spec:s-embedding-strategy-adapter}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h037}`

複数の Embedding API プロバイダを差し替え可能にします。

### 設計方針 (規約) `{@embedding_api_spec:s-h038}`

* Strategy パターンで抽象化します。
* Adapter で外部 API をラップします。
* 戻り値は Embedding 型に統一します。

### 責務 `{@embedding_api_spec:s-h039}`

* 外部 API との接続
* データ変換

### 非責務 `{@embedding_api_spec:s-h040}`

* 類似度計算
* キャッシュ戦略

### Adapter の責務 `{@embedding_api_spec:s-adapter}`

* 外部 API レスポンスを Embedding に変換すること。
* 正規化を適用すること。
* 次元整合性を保証すること。

### インターフェース `{@embedding_api_spec:s-h042}`

```ts
export interface EmbeddingStrategyInterface {
  embed(text: string): Promise<Embedding>
}
```

### プロバイダ差異 `{@embedding_api_spec:s-h043}`

| 項目 | 差異 |
| --- | --- |
| 次元数 | モデルごとに異なる |
| 正規化 | API によって未実施 |
| レスポンス形式 | JSON 構造が異なる |

## バッチ版 Embedding `{@embedding_api_spec:s-embedding}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h045}`

プロバイダごとのバッチ処理能力を吸収します。

### 設計方針 (規約) `{@embedding_api_spec:s-h046}`

* バッチ対応可否は、プロバイダに依存します。
* 未対応の場合は、逐次実行にフォールバックします。

### 責務 `{@embedding_api_spec:s-h047}`

* 外部 API 仕様を吸収すること。

### 非責務 `{@embedding_api_spec:s-h048}`

* 並列制御
* リトライ戦略

### 差異例 `{@embedding_api_spec:s-h049}`

| Provider | バッチ |
| --- | --- |
| OpenAI | 対応 |
| 他 | 未対応の場合あり |

## 非同期性 (Embedding) `{@embedding_api_spec:s-embedding-2}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h051}`

外部 API コールを前提とした、非同期処理を明確化します。

### 設計方針 (規約) `{@embedding_api_spec:s-h052}`

* Embedding 取得は、必ず非同期とします。
* Promise を返します。

### 責務 `{@embedding_api_spec:s-h053}`

* Embedding を取得すること。

### 非責務 `{@embedding_api_spec:s-h054}`

* 類似度計算
* 同期処理

### インターフェース `{@embedding_api_spec:s-h055}`

```ts id="embedding_async"
embed(text: string): Promise<Embedding>
```

### 理由 `{@embedding_api_spec:s-h056}`

* 外部 API コール
* ネットワーク I/O
* レイテンシが存在

## Embedding データ保証 `{@embedding_api_spec:s-embedding-3}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h058}`

プロバイダ差異を吸収し、統一データ形式を保証します。

### 設計方針 (規約) `{@embedding_api_spec:s-h059}`

* 出力は、float[] とします。
* ベクトルは、正規化済みとします。
* 次元は、同一モデル内で一致します。

### 注意 `{@embedding_api_spec:s-h060}`

* 未正規化の場合は、Strategy 側で正規化します。

## ベクトル正規化 `{@embedding_api_spec:s-h061}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h062}`

類似度計算の前提を統一します。

### 設計方針 (規約) `{@embedding_api_spec:s-h063}`

* Embedding は、正規化済みであることを前提とします。
* 未正規化の場合は、Strategy が正規化します。

### 仕様 `{@embedding_api_spec:s-h064}`

```ts
v = v / ||v||
```

### 注意 `{@embedding_api_spec:s-h065}`

Similarity 側では、正規化を行いません。

## バリデーション `{@embedding_api_spec:s-h066}`

### 入力 `{@embedding_api_spec:s-h067}`

* text は、(trim 後) 空文字を不可とします。
* 最大長は、プロバイダ制約に従います。
* model は、未指定時、デフォルトを使用します。

### 出力 `{@embedding_api_spec:s-h068}`

* vector は、number[]
* 次元数は、1以上です。
* NaN、Infinity を含みません。

## プロバイダ差異の吸収 `{@embedding_api_spec:s-h069}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h070}`

プロバイダごとの差異を統一し、上位レイヤを単純化します。

### 方針 `{@embedding_api_spec:s-h071}`

* Infrastructure 層で変換します。
* Contracts 層には、統一形式のみ公開します。

### 吸収対象 `{@embedding_api_spec:s-h072}`

* レスポンス形式
* エラー形式
* モデル指定方法
* トークン制限

## プロバイダ互換性 `{@embedding_api_spec:s-h073}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h074}`

異なる Embedding プロバイダ間の差異を明確化します。

### 設計方針 (規約) `{@embedding_api_spec:s-h075}`

* ベクトル次元は、プロバイダごとに異なる可能性があります。
* 異なるプロバイダ間での類似度計算は、非推奨とします。

### ルール `{@embedding_api_spec:s-h076}`

* 同一モデル・同一プロバイダ間でのみ、比較します。

## エラー仕様 `{@embedding_api_spec:s-h077}`

### エラー分類 `{@embedding_api_spec:s-h078}`

| 種別 | 内容 |
| --- | --- |
| ValidationError | 入力不正 |
| ProviderError | API レスポンスエラー |
| RateLimitError | レート制限 |
| TimeoutError | タイムアウト |
| NetworkError | 通信失敗 |

### エラー構造 `{@embedding_api_spec:s-h079}`

```json id="error_embed"
{
  "error": {
    "type": "ProviderError",
    "message": "Embedding API failed",
    "details": {}
  }
}
```

## リトライ方針 `{@embedding_api_spec:s-h080}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h081}`

一時的障害に対する耐性を確保します。

### 設計方針 (規約) `{@embedding_api_spec:s-h082}`

* RateLimit、Timeout、NetworkError は、リトライ対象とします。
* 最大リトライ回数を設定します。
* Exponential Backoff を推奨します。

## キャッシュ対象 `{@embedding_api_spec:s-h083}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h084}`

どのデータをキャッシュ対象とするかを、明確化します。

### 対象 `{@embedding_api_spec:s-h085}`

* Embedding (vector)

### 非対象 `{@embedding_api_spec:s-h086}`

* 類似度スコア  
* API レスポンス全体  

### 注意 `{@embedding_api_spec:s-h087}`

Embedding は、同一入力に対して deterministic であることを、前提とします。

## 決定性 (Determinism) `{@embedding_api_spec:s-determinism}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h089}`

キャッシュおよび再現性の、前提条件を明確にします。

### 設計方針 (規約) `{@embedding_api_spec:s-h090}`

* 同一入力・同一モデル・同一プロバイダにおいては、同一ベクトルが返ることを前提とします。
* モデル変更時は、結果が変化する可能性を許容します。

### 非責務 `{@embedding_api_spec:s-h091}`

* プロバイダ側の完全な再現性保証

### ルール `{@embedding_api_spec:s-h092}`

* キャッシュキーには、model / provider を含めます。
* モデル更新時は、キャッシュを無効化します。

## キャッシュ戦略 (参考) `{@embedding_api_spec:s-h093}`

### 設計意図 (ゴール) `{@embedding_api_spec:s-h094}`

API コストの削減とパフォーマンスを向上します。

### 設計方針 (規約) `{@embedding_api_spec:s-h095}`

* text + model を、キーとします。
* ハッシュ化して保存します。
* TTL は、用途に応じて設定します。

### キャッシュの位置付け `{@embedding_api_spec:s-h096}`

キャッシュは、パフォーマンス最適化であり、本 Contracts には含まれません。

実装は、Infrastructure 層に委ねます。
