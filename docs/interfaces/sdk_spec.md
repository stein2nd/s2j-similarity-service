<!-- 
 SDK 設計
 -->

# S2J Similarity Service - 型安全な SDK 設計

## 概要 `{@sdk_spec:s-h001}`

本仕様は、型安全な SDK の設計および API クライアントの構成を定義します。

## 設計意図、設計方針、非対象 `{@sdk_spec:s-h002}`

### 設計意図 (ゴール) `{@sdk_spec:s-h003}`

型安全な API クライアントを提供します。

* 型安全な API コールを目指します。
* ユーザーの実装負担を軽減します。
* API 変更に追従します。

### 設計方針 (規約) `{@sdk_spec:s-h004}`

* generated client を内部利用します。
* HttpClient を抽象化します。
* DI による拡張性を確保します。

* fetch abstraction
* retry / timeout
* DI 可能

### 責務 `{@sdk_spec:s-h005}`

* SDK の構造を設計すること。
* ApiClient / HttpClient を定義すること。
* 型安全インターフェースを提供すること。

### 非責務 `{@sdk_spec:s-h006}`

* OpenAPI 契約定義
* codegen 実装
* runtime 分岐

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope}`

* UI 提供
* サーバー実装
* 認証基盤

### 構成 `{@sdk_spec:s-h008}`

* ApiClient
* HttpClient (Decorator)
* Error (DomainError)

### 依存 `{@sdk_spec:s-h009}`

* generated client を内部利用

## 設定スコープ (API キー管理) `{@sdk_spec:s-api}`

### 設計意図 (ゴール) `{@sdk_spec:s-h011}`

API キーなどの機密情報を、適切なスコープで管理し、セキュリティと柔軟性を両立します。

### 設計方針 (規約) `{@sdk_spec:s-h012}`

* SDK は、API キーを保持しません。
* API キーは、コール側で管理します。
* 必要に応じて、Strategy に注入します。

### 責務 `{@sdk_spec:s-h013}`

* API キー管理のスコープを定義すること。
* 機密情報の取り扱いルールを定義すること。

### 非責務 `{@sdk_spec:s-h014}`

* API キーの発行管理
* 認証基盤
* secrets 管理ツール

### 設定スコープ `{@sdk_spec:s-h015}`

| レイヤ | API キー保持 |
| --- | --- |
| SDK (ApiClient / Service) | ❌ 保持しない |
| EmbeddingStrategy | ⭕ 注入により保持可能 |
| コール側 (アプリケーション) | ⭕ 保持する |

### 注入方法 `{@sdk_spec:s-h016}`

#### パターン A (推奨) `{@sdk_spec:s-a}`

Strategy に注入します。

```ts id="cfg_strategy"
new OpenAIEmbeddingStrategy({
  apiKey: process.env.OPENAI_API_KEY
})
```

#### パターン B `{@sdk_spec:s-b}`

コール時に渡します。

```ts id="cfg_call"
await strategy.embed(text, {
  apiKey
})
```

### 禁止事項 `{@sdk_spec:s-h019}`

* SDK 内で API キーを保持しません。
* グローバル変数で管理しません。
* ログに API キーを出力しません。

### セキュリティ考慮 `{@sdk_spec:s-h020}`

* API キーは環境変数で管理します。
* クライアント (browser) で直接保持しません。
* 必要に応じて、プロキシ経由で利用します。

## 非同期 API 設計 `{@sdk_spec:s-api-2}`

### 設計意図 (ゴール) `{@sdk_spec:s-h022}`

非同期 I/O と同期計算を、統一された API で扱います。

### 設計方針 (規約) `{@sdk_spec:s-h023}`

* SDK の公開 API は、async とします。
* 内部で async → sync の橋渡しをします。

### 責務 `{@sdk_spec:s-h024}`

* 非同期と同期の橋渡しをすること。
* 一貫した API を提供すること。

### 非責務 `{@sdk_spec:s-h025}`

* 低レベル I/O
* 計算ロジック

### API 例 `{@sdk_spec:s-api-3}`

```ts id="sdk_async"
async function similarity(
  a: string,
  b: string
): Promise<number>
```

### 内部処理 `{@sdk_spec:s-h027}`

```plaintext id="async_flow"
1. embed(a) → async
2. embed(b) → async
3. cosineSimilarity → sync
```

### ルール `{@sdk_spec:s-h028}`

* 外部 I/O は、すべて async で統一します。
* 計算は、sync で統一します。
* API は、async で統一します。

## SimilarityService (公開 API) `{@sdk_spec:s-similarityservice-api}`

### 設計意図 (ゴール) `{@sdk_spec:s-h030}`

ユーザーに対して、シンプルで一貫した類似度計算 API を提供します。

### 設計方針 (規約) `{@sdk_spec:s-h031}`

* SDK の最上位 API は、本メソッドとします。
* EmbeddingStrategyInterface の model 引数を透過します。
* model 未指定時は、Strategy のデフォルトを使用します。

### 責務 `{@sdk_spec:s-h032}`

* ユースケースを提供すること。
* Strategy コールを調整すること。

### 非責務 `{@sdk_spec:s-h033}`

* Embedding 生成ロジック
* 外部 API コール

### メソッド定義 `{@sdk_spec:s-h034}`

```php
public function similarity(
    string $a,
    string $b,
    ?string $model = null
): float
```

### 内部フロー `{@sdk_spec:s-h035}`

```plaintext
1. embed(a, model)
2. embed(b, model)
3. cosineSimilarity
```

## 並列制御のスコープ `{@sdk_spec:s-h036}`

### 設計意図 (ゴール) `{@sdk_spec:s-h037}`

過剰な API コールを防ぎます。

### 設計方針 (規約) `{@sdk_spec:s-h038}`

* concurrency は、ApiClient インスタンス単位で管理します。

### 注意 `{@sdk_spec:s-h039}`

* グローバル制御は、行いません。
* 複数インスタンス利用時は、コール側で制御します。

## ApiClient 仕様 (型安全インターフェース) `{@sdk_spec:s-apiclient}`

本セクションでは、外部 API との通信を担う `ApiClient` の仕様を定義します。
本クライアントは、OpenAPI から生成された型 (TypeScript、Zod) を利用し、型安全な API コールを提供します。

* ApiClient は、Interfaces 層に属します。
* Application 層は、ApiClient のみを依存対象とします。
* 実装は、DI により差し替え可能とします。

### 設計意図 (ゴール) `{@sdk_spec:s-h041}`

* API コールを、型安全にします。
* 契約 (OpenAPI) と実装の、乖離を防ぎます。
* エラーハンドリングとリトライを、統一します。

### 設計方針 (規約) `{@sdk_spec:s-h042}`

* OpenAPI から生成された型のみを使用します。
* raw client (generated/api) は、直接使用しません。
* ApiClient が、唯一の外部 API 窓口となります。
* 入出力は、すべて型で保証します。

### エラーハンドリング方針 `{@sdk_spec:s-h043}`

* `4xx`: ValidationError
* `5xx`: ServerError
* Network: Retry 対象

### 責務 `{@sdk_spec:s-h044}`

| 項目 | 内容 |
| --- | --- |
| 認証 | API キーを付与すること。 |
| 通信 | HTTP リクエストを実行すること。 |
| バリデーション | Zod によるランタイム検証を実行すること。 |
| エラー処理 | HTTP エラーの統一処理を実行すること。 |

### 非責務 `{@sdk_spec:s-h045}`

| 項目 | 内容 |
| --- | --- |
| DTO 定義 | generated に委譲 |
| 類似度計算 | Core に委譲 |
| プロバイダ処理 | EmbeddingStrategy に委譲 |

### rawClient との関係 `{@sdk_spec:s-rawclient}`

* generated/api の raw client は、低レベル API です。
* ApiClient は、これをラップします。
* raw client の直接使用は、禁止します。

### インターフェース定義 `{@sdk_spec:s-h047}`

```ts
import { SimilarityRequest, SimilarityResponse } from "@s2j/similarity-client";

export interface ApiClient {
  calculateSimilarity(
    request: SimilarityRequest
  ): Promise<SimilarityResponse>;

  generateEmbedding(
    request: EmbeddingRequest
  ): Promise<EmbeddingResponse>;
}
```

### 実装例 (fetch ベース) `{@sdk_spec:s-fetch}`

```ts
import { z } from "zod";
import {
  SimilarityRequest,
  SimilarityResponse,
} from "@s2j/similarity-client";
import { SimilarityResponseSchema } from "@s2j/similarity-client";

export class DefaultApiClient implements ApiClient {
  constructor(
    private readonly baseUrl: string,
    private readonly apiKey?: string
  ) {}

  async calculateSimilarity(
    request: SimilarityRequest
  ): Promise<SimilarityResponse> {
    const res = await fetch(`${this.baseUrl}/v1/similarity`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        ...(this.apiKey && { Authorization: `Bearer ${this.apiKey}` }),
      },
      body: JSON.stringify(request),
    });

    if (!res.ok) {
      throw new Error(`API error: ${res.status}`);
    }

    const json = await res.json();

    // ランタイム検証 (Zod)
    return SimilarityResponseSchema.parse(json);
  }
}
```

### エラーのロギング戦略 `{@sdk_spec:s-h049}`

ApiClient は、エラー発生時にログを出力するが、ログ処理は、抽象化された Logger インターフェースを通じて行います。

#### 設計意図 (ゴール) `{@sdk_spec:s-h050}`

* ログ出力先は、差し替え (console、Datadog、Sentry) 可能にします。
* エラー観測性を向上させます。
* ドメインロジックとログ処理を分離します。

#### 設計方針 (規約) `{@sdk_spec:s-h051}`

* ログは、Logger インターフェース経由で出力します。
* DomainError を、そのままログに出しません (整形します)。
* 個人情報 (PII) は、ログに含めません。

#### 責務 `{@sdk_spec:s-h052}`

* エラーの観測性を向上すること。
* ログ出力を統一すること。

#### 非責務 `{@sdk_spec:s-h053}`

* ログ保存先の管理
* アラート設定

#### ログポリシー `{@sdk_spec:s-h054}`

| 項目 | 内容 |
| --- | --- |
| エラー内容 | 必須 |
| HTTP ステータス | 必須 |
| リクエストボディ | 原則非出力 |
| 個人情報 | 出力禁止 |

#### Logger インターフェース `{@sdk_spec:s-logger}`

```ts id="logger_if"
export interface Logger {
  error(message: string, meta?: Record<string, unknown>): void;
  warn(message: string, meta?: Record<string, unknown>): void;
  info(message: string, meta?: Record<string, unknown>): void;
}
```

#### デフォルト実装 `{@sdk_spec:s-h056}`

```ts id="logger_console"
export class ConsoleLogger implements Logger {
  error(msg: string, meta?: any) {
    console.error(msg, meta);
  }
  warn(msg: string, meta?: any) {
    console.warn(msg, meta);
  }
  info(msg: string, meta?: any) {
    console.info(msg, meta);
  }
}
```

#### ApiClient 内での利用 `{@sdk_spec:s-apiclient-2}`

```ts id="logger_use"
try {
  return await this.http.request(...);
} catch (err) {
  this.logger.error("API request failed", {
    errorType: err?.type,
    message: err?.message,
  });
  throw err;
}
```

### OpenAPI Error Schema の拡張 `{@sdk_spec:s-openapi-error-schema}`

OpenAPI にエラー用スキーマを定義し、DomainError との対応関係を明確化します。

#### 設計意図 (ゴール) `{@sdk_spec:s-h059}`

* API エラーの構造を統一します。
* クライアント側で型安全に扱います。
* エラーハンドリングの一貫性を確保します。

#### 設計方針 (規約) `{@sdk_spec:s-h060}`

* すべてのエラーは、共通フォーマットで返します。
* `error.code` によって、分類可能とします。
* OpenAPI に、明示的に定義します。

#### 責務 `{@sdk_spec:s-h061}`

* エラー構造を標準化すること。
* API 契約との整合性を確保すること。

#### 非責務 `{@sdk_spec:s-h062}`

* エラー表示のデザイン
* メッセージ翻訳

#### OpenAPI 例 `{@sdk_spec:s-openapi}`

```yaml id="error_schema"
components:
  schemas:
    ErrorResponse:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
          example: INVALID_INPUT
        message:
          type: string
        details:
          type: object
          nullable: true
```

#### ステータス別レスポンス `{@sdk_spec:s-h064}`

```yaml id="error_response"
responses:
  '400':
    description: Validation Error
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/ErrorResponse'
```

#### DomainError との対応 `{@sdk_spec:s-domainerror}`

| error.code | DomainError |
| --- | --- |
| INVALID_INPUT | ValidationError |
| UNAUTHORIZED | ApiError |
| RATE_LIMIT | ApiError |
| INTERNAL_ERROR | ApiError |

#### マッピング実装例 `{@sdk_spec:s-h066}`

```ts id="error_map2"
function mapErrorResponse(body: any): DomainError {
  switch (body.code) {
    case "INVALID_INPUT":
      return new ValidationError(body.message);
    default:
      return new ApiError(500, body.message);
  }
}
```

#### 拡張ポイント `{@sdk_spec:s-h067}`

* エラーコードの、列挙型化 (enum)
* i18n 対応
* フロント UI との連携

## ApiClient の DI (Dependency Injection) 設計 `{@sdk_spec:s-apiclient-di-dependency-injection}`

ApiClient は、依存性注入 (DI) により、構築されます。
これにより、通信実装・設定・ポリシーを柔軟に差し替え可能とします。

### 設計意図 (ゴール) `{@sdk_spec:s-h069}`

* テスト容易性を向上します (モック可能)。
* 環境ごとの差し替え (開発、本番) を可能とします。
* 通信ポリシー (Retry、Timeout) を外部化します。

### 設計方針 (規約) `{@sdk_spec:s-h070}`

* ApiClient は、具象 HttpClient に依存しません。
* 依存は、すべてコンストラクタで注入します。
* デフォルト構成を、ファクトリで提供します。

### 責務 `{@sdk_spec:s-h071}`

* 依存関係を明示化すること。
* 「実装の差し替え性」を確保すること。

### 非責務 `{@sdk_spec:s-h072}`

* 設定値の管理 (環境変数など)
* インスタンスのグローバル管理

### コンストラクタ定義 `{@sdk_spec:s-h073}`

```ts id="di_ctor"
export class DefaultApiClient implements ApiClient {
  constructor(
    private readonly http: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey?: string
  ) {}
}
```

### ファクトリ (推奨) `{@sdk_spec:s-h074}`

```ts id="di_factory"
export function createApiClient(config: {
  baseUrl: string;
  apiKey?: string;
  timeoutMs?: number;
  retryCount?: number;
}): ApiClient {
  const base = new FetchHttpClient();

  const http =
    new RetryHttpClient(
      new TimeoutHttpClient(
        base,
        config.timeoutMs ?? 5000
      ),
      config.retryCount ?? 2
    );

  return new DefaultApiClient(http, config.baseUrl, config.apiKey);
}
```

### テスト時の差し替え `{@sdk_spec:s-h075}`

```ts id="di_mock"
const mockHttpClient: HttpClient = {
  request: async () => ({ similarityScore: 0.9 })
};

const client = new DefaultApiClient(mockHttpClient, "http://test");
```

## Dependency Injection (DI) 設計 `{@sdk_spec:s-dependency-injection-di}`

### 設計意図 (ゴール) `{@sdk_spec:s-h077}`

依存関係を明示的に注入することで、テスト容易性と実装の柔軟性を確保します。

### 設計方針 (規約) `{@sdk_spec:s-h078}`

* コンストラクタインジェクションを採用します。
* Service は、外部依存を直接生成しません。
* Interface に依存し、実装には依存しません。

### 責務 `{@sdk_spec:s-h079}`

* 依存関係の注入方法を定義すること。
* 初期化パターンを統一すること。

### 非責務 `{@sdk_spec:s-h080}`

* 実装の詳細
* runtime 判定
* DI フレームワーク導入

### コンストラクタ定義 `{@sdk_spec:s-h081}`

```ts id="di_constructor"
type SimilarityServiceOptions = {
  embeddingStrategy: EmbeddingStrategyInterface
  httpClient: HttpClient
}

class SimilarityService {
  constructor(private options: SimilarityServiceOptions) {}
}
```

### 初期化例 `{@sdk_spec:s-h082}`

```ts id="di_usage"
const service = new SimilarityService({
  embeddingStrategy: new OpenAIEmbeddingStrategy(...),
  httpClient: new FetchHttpClient(...)
})
```

### Factory (任意) `{@sdk_spec:s-factory}`

#### 設計意図 (ゴール) `{@sdk_spec:s-h084}`

初期化ロジックを集中管理します。

#### 例 `{@sdk_spec:s-h085}`

```ts id="di_factory"
function createSimilarityService(): SimilarityService {
  return new SimilarityService({
    embeddingStrategy: new OpenAIEmbeddingStrategy(),
    httpClient: new FetchHttpClient()
  })
}
```

### DI のルール `{@sdk_spec:s-di}`

* new は、entry ポイント (Factory / usage) に限定します。
* Service 内で new を行ってはなりません。
* runtime 差異は、DI により吸収します。

### テスト戦略 `{@sdk_spec:s-h087}`

```ts id="di_test"
const mockStrategy = {
  embed: async () => mockEmbedding
}

const service = new SimilarityService({
  embeddingStrategy: mockStrategy,
  httpClient: mockHttpClient
})
```

## Dependency Injection (Embedding) `{@sdk_spec:s-dependency-injection-embedding}`

### 設計意図 (ゴール) `{@sdk_spec:s-h089}`

Embedding の実装を差し替え可能にします。

### 設計方針 (規約) `{@sdk_spec:s-h090}`

* SimilarityService は、EmbeddingStrategyInterface のみを受け取ります。

### 例 `{@sdk_spec:s-h091}`

```php
final class SimilarityService
{
    public function __construct(
        private EmbeddingStrategyInterface $strategy
    ) {}
}
```

### 禁止事項 `{@sdk_spec:s-h092}`

* 具象クラスへの依存
* EmbeddingProvider の使用

## Embedding 実装クラス `{@sdk_spec:s-embedding}`

### 設計意図 (ゴール) `{@sdk_spec:s-h094}`

プロバイダ差異を Strategy として吸収します。

### 命名規則 `{@sdk_spec:s-h095}`

* *EmbeddingStrategy を使用します。

### 例 `{@sdk_spec:s-h096}`

```plaintext
OpenAIEmbeddingStrategy
ClaudeEmbeddingStrategy
GeminiEmbeddingStrategy
```

### ルール `{@sdk_spec:s-h097}`

* すべて EmbeddingStrategyInterface を実装します。
* Provider という名称は、使用しません。

## EmbeddingStrategy の注入 `{@sdk_spec:s-embeddingstrategy}`

### 設計意図 (ゴール) `{@sdk_spec:s-h099}`

プロバイダ切替を可能にします。

### 設計方針 (規約) `{@sdk_spec:s-h100}`

* Strategy は、外部から注入します。

### 例 `{@sdk_spec:s-h101}`

```php id="infra_di"
$service = new SimilarityService(
    new CachedEmbeddingStrategy(
        new OpenAIEmbeddingStrategy($apiKey)
    )
);
```

## Embedding コール (オプション引数) `{@sdk_spec:s-embedding-2}`

### 設計意図 (ゴール) `{@sdk_spec:s-h103}`

モデル指定を柔軟に扱います。

### 設計方針 (規約) `{@sdk_spec:s-h104}`

* model は、オプション引数として指定可能です。
* 未指定時は、Strategy 内のデフォルトを使用します。

### 例 `{@sdk_spec:s-h105}`

```php id="v3w9je"
$vector = $strategy->embed($text);           // デフォルトモデル
$vector = $strategy->embed($text, $model);   // 明示指定
```

## Logger、Tracer の注入 `{@sdk_spec:s-logger-tracer}`

### 設計意図 (ゴール) `{@sdk_spec:s-h107}`

ログ出力を、外部から制御可能にします。

### 設計方針 (規約) `{@sdk_spec:s-h108}`

* SDK は、logger を保持するが実装しません。
* ログ出力は、DI により制御します。

### インターフェース `{@sdk_spec:s-h109}`

```ts id="logger_interface"
export interface Logger {
  info(message: string, meta?: Record<string, unknown>): void
  error(message: string, meta?: Record<string, unknown>): void
}
```

### 利用例 `{@sdk_spec:s-h110}`

```ts id="logger_usage"
new ApiClient({
  httpClient,
  logger
})
```

## エラーハンドリングモデル `{@sdk_spec:s-h111}`

### 設計意図 (ゴール) `{@sdk_spec:s-h112}`

ApiClient の失敗時挙動を一意に定義し、ユーザーおよび SDK 実装間での扱いの不一致を防ぎます。

### 設計方針 (規約) `{@sdk_spec:s-h113}`

* ApiClient は、**例外 (throw) モデル** を採用します。
* 成功時はデータを返却し、失敗時は例外を throw します。
* Result 型 (ok / error) は、採用しません。

### 責務 `{@sdk_spec:s-h114}`

* エラー処理モデルを統一すること。
* コール側の利用パターンを固定すること。

### 非責務 `{@sdk_spec:s-h115}`

* ログ出力
* リトライ制御
* UI 表示

### インターフェース `{@sdk_spec:s-h116}`

```ts id="api_throw_model"
const result = await client.similarity(input)
// エラー時は例外が throw される
```

### エラー分類 `{@sdk_spec:s-h117}`

| 種別 | 内容 |
| --- | --- |
| NetworkError | 通信失敗 |
| TimeoutError | タイムアウト |
| ApiError | API レスポンスエラー |
| ValidationError | 入力不正 |
| EmbeddingError | 外部 API 失敗 |

### エラー型 `{@sdk_spec:s-h118}`

```ts id="api_error_type"
class DomainError extends Error {
  code: string
  cause?: unknown
}
```

### 例外の伝播ルール `{@sdk_spec:s-h119}`

* HttpClient → DomainError に変換
* EmbeddingStrategy → DomainError に変換
* ApiClient → そのまま throw

## Runtime 非依存設計 `{@sdk_spec:s-runtime}`

### 設計意図 (ゴール) `{@sdk_spec:s-h121}`

ApiClient を runtime から独立させます。

### 設計方針 (規約) `{@sdk_spec:s-h122}`

* ApiClient は、HttpClient インターフェースにのみ依存します。
* fetch 実装は、DI により注入します。

### 例 `{@sdk_spec:s-h123}`

```ts id="sdk_di"
new ApiClient({
  httpClient: new NodeHttpClient()
})
```

### 注意 `{@sdk_spec:s-h124}`

ApiClient 内で runtime を判定しません。

## HttpClient 実装 (Decorator パターン) `{@sdk_spec:s-httpclient-decorator}`

本プロジェクトでは、HttpClient に対する機能拡張を、デコレータパターンで実現します。

### 設計意図 (ゴール) `{@sdk_spec:s-h126}`

* Retry、Timeout、Circuit Breaker を、疎結合に追加します。
* 機能の組み合わせを柔軟にします。
* 単一責務を維持します。

### 設計方針 (規約) `{@sdk_spec:s-h127}`

* HttpClient は、最小インターフェースとします。
* 機能は、すべてデコレータとして実装します。
* デコレータは、HttpClient をラップします。

### 責務 `{@sdk_spec:s-h128}`

* 各デコレータは、単一の通信機能を提供すること。
* 合成によって、機能を拡張すること。

### 非責務 `{@sdk_spec:s-h129}`

* API 仕様の解釈 (ApiClient)
* DTO の検証 (Zod)

### インターフェース `{@sdk_spec:s-h130}`

```ts
export interface HttpClient {
  request<TResponse>(
    input: RequestInfo,
    init?: RequestInit
  ): Promise<TResponse>;
}
```

### ベース実装 `{@sdk_spec:s-h131}`

```ts
export class FetchHttpClient implements HttpClient {
  async request<TResponse>(
    input: RequestInfo,
    init?: RequestInit
  ): Promise<TResponse> {
    const res = await fetch(input, init);

    if (!res.ok) {
      throw new Error(`HTTP Error: ${res.status}`);
    }

    return res.json() as Promise<TResponse>;
  }
}
```

### デコレータ例 `{@sdk_spec:s-h132}`

#### RetryHttpClient `{@sdk_spec:s-retryhttpclient}`

```ts
export class RetryHttpClient implements HttpClient {
  constructor(
    private readonly inner: HttpClient,
    private readonly maxRetries = 2
  ) {}

  async request<T>(input: RequestInfo, init?: RequestInit): Promise<T> {
    let lastError;

    for (let i = 0; i <= this.maxRetries; i++) {
      try {
        return await this.inner.request<T>(input, init);
      } catch (e) {
        lastError = e;
      }
    }

    throw lastError;
  }
}
```

#### TimeoutHttpClient `{@sdk_spec:s-timeouthttpclient}`

```ts
export class TimeoutHttpClient implements HttpClient {
  constructor(
    private readonly inner: HttpClient,
    private readonly timeoutMs = 5000
  ) {}

  async request<T>(input: RequestInfo, init?: RequestInit): Promise<T> {
    const controller = new AbortController();
    const id = setTimeout(() => controller.abort(), this.timeoutMs);

    try {
      return await this.inner.request<T>(input, {
        ...init,
        signal: controller.signal,
      });
    } finally {
      clearTimeout(id);
    }
  }
}
```

### 構成例 `{@sdk_spec:s-h135}`

```ts
const httpClient =
  new RetryHttpClient(
    new TimeoutHttpClient(
      new FetchHttpClient()
    )
  );
```

## レート制限対応 `{@sdk_spec:s-h136}`

### 設計意図 (ゴール) `{@sdk_spec:s-h137}`

外部 API の制限に、適切に対応します。

### 設計方針 (規約) `{@sdk_spec:s-h138}`

* `HTTP 429` は、リトライ対象とします。
* Retry-After ヘッダーを優先します。

### 非責務 `{@sdk_spec:s-h139}`

* グローバルレート制御

### 仕様 `{@sdk_spec:s-h140}`

```plaintext
if 429:
  wait Retry-After
  retry
```

## 通信制御 (リトライ、タイムアウト、サーキットブレーカー) `{@sdk_spec:s-h141}`

ApiClient は、外部 API コールにおける信頼性を確保するため、下記の通信制御を提供します。

### 設計意図 (ゴール) `{@sdk_spec:s-h142}`

通信障害に対する挙動を統一し、SDK 利用時の再試行、タイムアウト、回復戦略の不整合を防ぎます。

* 一時的なネットワーク障害から回復すること。
* API の応答遅延による、処理停止を防止すること。
* 外部サービス障害時の、システム全体への影響を抑制すること。

### 設計方針 (規約) `{@sdk_spec:s-h143}`

* 設定値は、コンストラクタ経由で注入可能とします。
* リトライは、SDK (ApiClient) で制御します。
* リトライ対象は、「安全な再実行が可能なリクエスト」のみとします。
* タイムアウトは、HttpClient で一元管理し、全リクエストに適用します。
* サーキットブレーカーは、オプション機能とし、外部 API 単位で管理します。

### 責務 `{@sdk_spec:s-h144}`

* 「通信の信頼性」を確保すること。
* エラーを分類すること、制御すること。
* 通信リトライ戦略を提供すること。
* 通信失敗時の一貫した挙動を定義すること。

### 非責務 `{@sdk_spec:s-h145}`

* ビジネスロジックのリトライ判断 (Application 側)
* API 仕様変更への対応 (Contracts 側)
* 実際の HTTP 実装 (fetch / axios 等)
* ログ出力
* インフラストラクチャレベルのリトライ

### 責務分離 `{@sdk_spec:s-h146}`

| 機能 | 担当 |
| --- | --- |
| リトライ | ApiClient |
| タイムアウト | HttpClient |
| サーキットブレーカー | HttpClient (任意) |

### エラーとの関係 `{@sdk_spec:s-h147}`

* タイムアウト → TimeoutError
* リトライ 上限到達 → NetworkError
* circuit open → CircuitBreakerError

### エラー分類との関係 (リトライ、サーキットブレーカー) `{@sdk_spec:s-h148}`

| エラー種別 | リトライ | サーキットブレーカー |
| --- | --- | --- |
| NetworkError | 可 | 可 |
| `5xx` | 可 | 可 |
| `4xx` | 不可 | 不可 |

### サーキットブレーカー `{@sdk_spec:s-h149}`

#### 方針 `{@sdk_spec:s-h150}`

* 障害時の過負荷防止のため、導入可能です。
* デフォルトでは無効です。

```ts id="circuit_config"
{
  failureThreshold: 5,
  resetTimeoutMs: 30000
}
```

#### 状態 `{@sdk_spec:s-h151}`

* `CLOSED`: 通常動作
* `OPEN`: リクエスト遮断
* `HALF-OPEN`: 試験的に1リクエスト許可

#### 遷移条件 `{@sdk_spec:s-h152}`

| 条件 | 動作 |
| --- | --- |
| 連続失敗の回数超過 | OPEN |
| 一定時間の経過 | HALF-OPEN |
| 成功 | CLOSED |
| 再失敗 | OPEN |

#### デフォルト設定 `{@sdk_spec:s-h153}`

| 項目 | 値 |
| --- | --- |
| 失敗閾値 | 5回 |
| 回復時間 | 30秒 |

### リトライ `{@sdk_spec:s-h154}`

#### 方針 `{@sdk_spec:s-h155}`

* idempotent なリクエストのみ対象とします。
* exponential backoff を採用します。

```ts id="retry_policy"
{
  retries: 3,
  backoff: "exponential",
  baseDelayMs: 100
}
```

#### ポリシー `{@sdk_spec:s-h156}`

* 対象
  * ネットワークエラー
  * `5xx` レスポンス
* 非対象
  * `4xx` (バリデーションエラー等)

#### デフォルト設定 `{@sdk_spec:s-h157}`

| 項目 | 値 |
| --- | --- |
| 最大リトライ回数 | 2 |
| バックオフ | exponential |
| 初期の待機時間 | 100ms |

### タイムアウト `{@sdk_spec:s-h158}`

#### 方針 `{@sdk_spec:s-h159}`

* HttpClient に統一して実装します。
* ApiClient は timeout を直接扱いません。

```ts id="timeout_config"
{
  timeoutMs: 5000
}
```

#### ポリシー `{@sdk_spec:s-h160}`

* 全リクエストに適用します。
* fetch の AbortController を使用します。

#### デフォルト設定 `{@sdk_spec:s-h161}`

| 項目 | 値 |
| --- | --- |
| タイムアウト | 5000ms |

## Fetch Abstraction (通信レイヤ抽象化) `{@sdk_spec:s-fetch-abstraction}`

ApiClient は、HTTP 通信を直接扱わず、抽象化された Fetch インターフェースを経由して実行します。

### 設計意図 (ゴール) `{@sdk_spec:s-h163}`

* 通信実装 (fetch、axios、node-fetch) の差し替えを可能にします。
* テスト容易性を向上させます (Mock 可能)。
* 通信制御 (Retry、Timeout、Circuit Breaker) を一元化します。

### 設計方針 (規約) `{@sdk_spec:s-h164}`

* ApiClient は、Fetch 実装に依存しません。
* Fetch 実装は、DI (依存性注入) で渡します。
* 通信制御は、Fetch 層に集約します。

### 責務 `{@sdk_spec:s-h165}`

* 通信を抽象化すること。
* 実装差し替えを提供すること。
* テスト容易性を確保すること。

### 非責務 `{@sdk_spec:s-h166}`

* API 仕様の管理 (OpenAPI)
* DTO 定義 (generated)

### インターフェース定義 `{@sdk_spec:s-h167}`

```ts
export interface HttpClient {
  request<TResponse>(
    input: RequestInfo,
    init?: RequestInit
  ): Promise<TResponse>;
}
```

### 実装構成 `{@sdk_spec:s-h168}`

```mermaid
flowchart TD
  A["ApiClient"] --> B["HttpClient (抽象)"]
  B --> C["FetchHttpClient (実装)"]
  C --> D["fetch、axios"]
```

### デフォルト実装 (FetchHttpClient) `{@sdk_spec:s-fetchhttpclient}`

```ts
export class FetchHttpClient implements HttpClient {
  async request<TResponse>(
    input: RequestInfo,
    init?: RequestInit
  ): Promise<TResponse> {
    const res = await fetch(input, init);

    if (!res.ok) {
      throw new Error(`HTTP Error: ${res.status}`);
    }

    return res.json() as Promise<TResponse>;
  }
}
```

### ApiClient との統合 `{@sdk_spec:s-apiclient-3}`

```ts
export class DefaultApiClient implements ApiClient {
  constructor(
    private readonly http: HttpClient,
    private readonly baseUrl: string
  ) {}

  async calculateSimilarity(request: SimilarityRequest) {
    return this.http.request<SimilarityResponse>(
      `${this.baseUrl}/v1/similarity`,
      {
        method: "POST",
        body: JSON.stringify(request),
        headers: {
          "Content-Type": "application/json",
        },
      }
    );
  }
}
```

### 拡張ポイント `{@sdk_spec:s-h171}`

* RetryHttpClient (デコレータ)
* TimeoutHttpClient (デコレータ)
* CircuitBreakerHttpClient (デコレータ)

### デコレータ構成例 `{@sdk_spec:s-h172}`

```mermaid
flowchart TD
  A["ApiClient"] --> B["RetryHttpClient"]
  B --> C["TimeoutHttpClient"]
  C --> D["FetchHttpClient"]
```

## バッチ処理 API `{@sdk_spec:s-api-4}`

### 設計意図 (ゴール) `{@sdk_spec:s-h174}`

大量データに対する、効率的な類似度計算を可能にします。

### 責務 `{@sdk_spec:s-h175}`

* バッチ API を提供すること。
* 並列制御を提供すること。

### 非責務 `{@sdk_spec:s-h176}`

* アルゴリズム定義
* インフラストラクチャ制御

### API 例 `{@sdk_spec:s-api-5}`

```ts id="batch_api"
similarityOneToMany(
  query: string,
  candidates: string[]
): Promise<number[]>

similarityMatrix(
  inputs: string[]
): Promise<number[][]>
```

### Embedding バッチ `{@sdk_spec:s-embedding-3}`

```ts id="batch_embed"
embedBatch(texts: string[]): Promise<Embedding[]>
```

### 並列実行の制御 `{@sdk_spec:s-h179}`

#### 設計方針 (規約) `{@sdk_spec:s-h180}`

* concurrency を設定可能とします。
* デフォルト上限を設けます。

```ts id="batch_concurrency"
{
  concurrency: 5
}
```

#### ルール `{@sdk_spec:s-h181}`

* 外部 API のレート制限を超えません。
* retry と組み合わせて制御します。

## 並列実行と順序保証 `{@sdk_spec:s-h182}`

### 設計意図 (ゴール) `{@sdk_spec:s-h183}`

バッチ処理の結果整合性を保証します。

### 設計方針 (規約) `{@sdk_spec:s-h184}`

* 出力は、入力順を維持します。

### 仕様 `{@sdk_spec:s-h185}`

```ts
results[i] corresponds to inputs[i]
```

## 部分成功 `{@sdk_spec:s-h186}`

### 設計意図 (ゴール) `{@sdk_spec:s-h187}`

バッチ処理の柔軟性を確保します。

### 設計方針 (規約) `{@sdk_spec:s-h188}`

* 一部失敗時は、全体を失敗とします (fail-fast)。

### 将来拡張 `{@sdk_spec:s-h189}`

* partial result モードは、optional とします。

## リトライ可否 `{@sdk_spec:s-h190}`

### 設計意図 (ゴール) `{@sdk_spec:s-h191}`

不要な再試行を防ぎます。

### 設計方針 (規約) `{@sdk_spec:s-h192}`

* リトライ可否は、エラー種別で判断します。

### 分類 `{@sdk_spec:s-h193}`

| エラー | リトライ |
| --- | --- |
| `NetworkError` | ⭕ |
| `TimeoutError` | ⭕ |
| `ApiError(5xx)` | ⭕ |
| `ValidationError` | ❌ |

## 再試行と再現性 `{@sdk_spec:s-h194}`

### 設計方針 (規約) `{@sdk_spec:s-h195}`

* リトライによる結果の変動を、許容します。
* deterministic は、保証しません。

### 注意 `{@sdk_spec:s-h196}`

Embedding は、プロバイダ依存で変動する可能性があります。

## キャッシュ戦略 (Embedding) `{@sdk_spec:s-embedding-4}`

### 設計意図 (ゴール) `{@sdk_spec:s-h198}`

Embedding API のコストとレイテンシを削減するため、再利用可能な結果をキャッシュします。

### 設計方針 (規約) `{@sdk_spec:s-h199}`

* キャッシュは、オプションとします。
* SDK は、キャッシュを内包せず、DI により注入します。
* キャッシュキーは、入力テキストにもとづいて決定します。

### 責務 `{@sdk_spec:s-h200}`

* キャッシュ利用のルールを定義すること。
* キーと TTL を標準化すること。

### 非責務 `{@sdk_spec:s-h201}`

* キャッシュストレージ実装 (Redis 等)
* キャッシュインフラストラクチャ管理
* 永続化戦略

### キャッシュキー `{@sdk_spec:s-h202}`

```plaintext id="cache_key"
key = hash(text, model, provider, true)
```

### 注意 `{@sdk_spec:s-h203}`

* 正規化 (trim / lowercase 等) を適用します。
* 同一意味でも異なる文字列は、別キーとなります。

### TTL (Time To Live) `{@sdk_spec:s-ttl-time-to-live}`

```plaintext id="cache_ttl"
デフォルト: 24時間 (推奨)
```

#### 設計方針 (規約) `{@sdk_spec:s-h205}`

* プロバイダ変更時は、キャッシュを無効化します。
* モデル変更時も、同様に、キャッシュを無効化します。

### インターフェース `{@sdk_spec:s-h206}`

```ts id="cache_interface"
export interface Cache {
  get(key: string): Promise<Embedding | null>
  set(key: string, value: Embedding, ttl?: number): Promise<void>
}
```

### 利用例 (Decorator) `{@sdk_spec:s-decorator}`

```mermaid id="cache_decorator"
flowchart TD
  A["EmbeddingStrategy"] --> B["CachedEmbeddingStrategy"]
  B --> C["External API"]
```

#### 挙動 `{@sdk_spec:s-h208}`

1. `cache.get(key)`
2. 存在すれば、返却
3. なければ API コール
4. `cache.set`

## キャッシュキー詳細仕様 `{@sdk_spec:s-h209}`

### 設計意図 (ゴール) `{@sdk_spec:s-h210}`

キャッシュの衝突と不整合を防ぎます。

### 設計方針 (規約) `{@sdk_spec:s-h211}`

* text 単体でキーを生成してはなりません。
* model / provider を必ず含めます。
* 正規化状態も考慮します。

### 正式仕様 `{@sdk_spec:s-h212}`

```plaintext
key = hash({
  text,
  model,
  provider,
  normalized: true
})
```

### 削除対象 `{@sdk_spec:s-h213}`

下記の簡易定義は、削除します。

```plaintext
key = hash(text)
```

#### 理由 `{@sdk_spec:s-h214}`

* モデル差異を吸収できない。
* プロバイダ差異で衝突します。

### 注意 `{@sdk_spec:s-h215}`

* text のみでキーを作成してはなりません。
* モデル差異は、必ず区別します。

## PHP SDK の構成 `{@sdk_spec:s-php-sdk}`

### 設計意図 (ゴール) `{@sdk_spec:s-h217}`

PHP ユーザーに対して一貫した API を提供します。

### 設計方針 (規約) `{@sdk_spec:s-h218}`

* SDK は、ドメインモデルを扱います。
* DTO は、内部で変換されます。

### 例 `{@sdk_spec:s-h219}`

```php
$result = $service->similarity($textA, $textB);
```

### 注意 `{@sdk_spec:s-h220}`

ユーザーは、DTO を意識しません。

## Embedding Strategy の利用 `{@sdk_spec:s-embedding-strategy}`

### 設計意図 (ゴール) `{@sdk_spec:s-h222}`

SDK 利用時の、型安全性と命名一貫性を確保します。

### 設計方針 (規約) `{@sdk_spec:s-h223}`

* 型ヒントは、常に EmbeddingStrategyInterface を使用します。
* 実装クラスは、Strategy 命名とします。

### 例 `{@sdk_spec:s-h224}`

```php
function __construct(
    EmbeddingStrategyInterface $strategy
) {}
```

### 実装例 `{@sdk_spec:s-h225}`

```php
class OpenAIEmbeddingStrategy implements EmbeddingStrategyInterface {}
class ClaudeEmbeddingStrategy implements EmbeddingStrategyInterface {}
```

### 禁止事項 `{@sdk_spec:s-h226}`

* EmbeddingProvider という名称の使用
* 複数の抽象インターフェース定義

## SDK 配布戦略 `{@sdk_spec:s-sdk}`

本プロジェクトは、OpenAPI を起点として複数言語向け SDK を生成・配布します。

### 設計意図 (ゴール) `{@sdk_spec:s-h228}`

* フロントエンドとバックエンド間の契約を共有します。
* ユーザーの実装コストを削減します。
* 型安全な API 利用を促進します。

### 設計方針 (規約) `{@sdk_spec:s-h229}`

* OpenAPI を、唯一の契約とします。
* SDK は、すべて codegen により生成します。
* 手動実装の SDK は、提供しません。

### 責務 `{@sdk_spec:s-h230}`

* 契約を配布すること。
* 型安全な利用を提供すること。

### 非責務 `{@sdk_spec:s-h231}`

* 実装ロジックの提供
* アプリケーション固有処理

### 配布対象 `{@sdk_spec:s-h232}`

| SDK | 配布方法 |
| --- | --- |
| TypeScript | npm |
| PHP | Composer |

### 非配布対象 `{@sdk_spec:s-h233}`

* ApiClient (実装)
* HttpClient (通信層)
* Strategy (Embedding)

### バージョン整合性 `{@sdk_spec:s-h234}`

* OpenAPI version と SDK version を同期させます。
* Git tag を基準とします。

### リリースフロー `{@sdk_spec:s-h235}`

```mermaid id="sdk_release"
flowchart TD
  A["`openapi.yaml` 更新"] --> B["generate 実行"]
  B --> C["CI 検証"]
  C --> D["version 更新"]
  D --> E["`npm publish`"]
  D --> F["`composer publish`"]
```

### TypeScript SDK `{@sdk_spec:s-typescript-sdk}`

#### パッケージ `{@sdk_spec:s-h237}`

```plaintext id="sdk_ts_pkg"
@s2j/similarity-client
```

#### 内容 `{@sdk_spec:s-h238}`

* TypeScript 型
* Zod スキーマ
* (任意) raw API client

#### 公開対象 `{@sdk_spec:s-h239}`

```plaintext id="sdk_ts_files"
dist/
  index.js
  index.d.ts
```

#### バージョニング `{@sdk_spec:s-h240}`

* OpenAPI の変更に追従します。
* 破壊的変更 → major
* 互換追加 → minor
* 修正 → patch

### PHP SDK `{@sdk_spec:s-php-sdk-2}`

#### パッケージ `{@sdk_spec:s-h242}`

```plaintext id="sdk_php_pkg"
s2j/similarity-client
```

#### 内容 `{@sdk_spec:s-h243}`

* DTO (`Contracts/DTO`)

#### 配布方法 `{@sdk_spec:s-h244}`

* Packagist
* GitHub リポジトリ

## SDK の分割戦略 (client と core の分離) `{@sdk_spec:s-sdk-client-core}`

本プロジェクトでは、SDK を責務ごとに分割し、疎結合な構成とします。

### 設計意図 (ゴール) `{@sdk_spec:s-h246}`

* 依存関係を最小化します。
* ユーザーの選択肢を拡張します。
* 再利用性を向上させます。

### 設計方針 (規約) `{@sdk_spec:s-h247}`

* 契約 (Contracts) と実装 (Client) を、分離します。
* Core ロジックは、独立パッケージとします。
* 各パッケージは、単一責務を持ちます。

### 責務 `{@sdk_spec:s-h248}`

* SDK の構造を設計すること。
* 依存関係を明確化すること。

### 非責務 `{@sdk_spec:s-h249}`

* アプリケーション統合
* UI 層の設計

### 利点 `{@sdk_spec:s-h250}`

* 軽量利用 (型のみ)
* 高度利用 (フル SDK)
* テスト容易性向上

### 注意点 `{@sdk_spec:s-h251}`

* 過剰分割を避けてください。
* バージョン整合性を維持してください。

### パッケージ構成 `{@sdk_spec:s-h252}`

```plaintext id="sdk_split"
packages/
  ts-client/   ← 契約 (型、Zod)
  core/        ← 類似度ロジック
  client/      ← ApiClient 実装
```

### 各パッケージの責務 `{@sdk_spec:s-h253}`

#### ts-client (Contracts) `{@sdk_spec:s-ts-client-contracts}`

* OpenAPI 由来の型
* Zod スキーマ
* raw API client (任意)

#### core (Domain) `{@sdk_spec:s-core-domain}`

* 類似度計算ロジック
* ベクトル操作
* 外部依存なし

#### client (Interfaces) `{@sdk_spec:s-client-interfaces}`

* ApiClient 実装
* HttpClient、Retry、Timeout
* DomainError、Logger

### 依存関係 `{@sdk_spec:s-h257}`

```mermaid id="sdk_dep"
flowchart TD
  A["client"] --> B["ts-client (独立)"]
  A --> C["core (独立、任意)"]
```

### 配布戦略 `{@sdk_spec:s-h258}`

| パッケージ | 配布 |
| --- | --- |
| ts-client | npm |
| core | npm |
| client | npm |

### 利用例 `{@sdk_spec:s-h259}`

#### 最小利用 (型のみ) `{@sdk_spec:s-h260}`

```ts id="sdk_use1"
import { SimilarityRequest } from "@s2j/similarity-client";
```

#### フル利用 (API コール) `{@sdk_spec:s-api-6}`

```ts id="sdk_use2"
import { createApiClient } from "@s2j/similarity-client-client";
```

#### コアのみ利用 `{@sdk_spec:s-h262}`

```ts id="sdk_use3"
import { cosineSimilarity } from "@s2j/similarity-core";
```

## SDK のマルチバージョン管理 `{@sdk_spec:s-sdk-2}`

本プロジェクトでは、複数バージョンの SDK を並行して維持可能とします。

### 設計意図 (ゴール) `{@sdk_spec:s-h264}`

* 既存クライアントの、互換性を維持します。
* 段階的なアップグレードを、可能にします。
* breaking change の影響を、局所化します。

### 設計方針 (規約) `{@sdk_spec:s-h265}`

* SemVer に従います。
* major バージョンは、互換性を持ちません。
* 過去バージョンも、一定期間サポートします。

### 責務 `{@sdk_spec:s-h266}`

* SDK を長期運用すること。
* 互換性を維持すること。

### 非責務 `{@sdk_spec:s-h267}`

* バージョン間の自動移行
* データのマイグレーション

### OpenAPI との対応 `{@sdk_spec:s-openapi-2}`

* OpenAPI version と SDK version を同期。
* breaking change は、major とします。

### バージョニングモデル `{@sdk_spec:s-h269}`

| バージョン | 意味 |
| --- | --- |
| v1.x | 安定版 |
| v2.x | breaking change 含む |
| v3.x | 新仕様 |

### リリース戦略 `{@sdk_spec:s-h270}`

```mermaid id="multi_release"
flowchart TD
  A["v1: 保守"] --> B["v2: 開発"]
  B --> C["v3: 実験"]
```

### 互換性ポリシー `{@sdk_spec:s-h271}`

| 変更 | 対応 |
| --- | --- |
| フィールド追加 | minor |
| フィールド削除 | major |
| 型変更 | major |

### 廃止 (Deprecation) `{@sdk_spec:s-deprecation}`

* deprecated フラグを OpenAPI に付与
* SDK に警告を出す

### npm (TypeScript SDK) `{@sdk_spec:s-npm-typescript-sdk}`

* major ごとに、共存可能とします。
* import は、バージョン固定します。

```ts id="sdk_import"
import { SimilarityRequest } from "@s2j/similarity-client@1";
```

### Composer (PHP) `{@sdk_spec:s-composer-php}`

* バージョン制約で管理します。

```json id="composer_req"
{
  "require": {
    "s2j/similarity-client": "^1.0"
  }
}
```

## default パッケージ設計 (入口統一) `{@sdk_spec:s-default}`

本プロジェクトでは、複数の runtime 向けパッケージが存在する中で、ユーザーが迷わないように「標準入口 (default package)」を定義します。

### 設計意図 (ゴール) `{@sdk_spec:s-h276}`

* 初学者・ユーザーの迷いを排除します。
* ドキュメントと実装の入口を統一します。
* ユースケースの80%を簡単にします。

### 設計方針 (規約) `{@sdk_spec:s-h277}`

* default は、最も一般的な環境 (Node.js) を指します。
* 他 runtime は、明示的に選択させます。
* default は、薄いラッパーとして実装します。

### 責務 `{@sdk_spec:s-h278}`

* SDK の入口を統一すること。
* 利用体験を簡素化すること。

### 非責務 `{@sdk_spec:s-h279}`

* runtime の自動判定
* 最適化の判断

### 利点 `{@sdk_spec:s-h280}`

* 学習コストが低減できること。
* 導入が簡易化できること。
* 一貫した利用方法であること。

### 注意点 `{@sdk_spec:s-h281}`

* default の責務を肥大化させないでください。
* runtime 固有ロジックを含めないでください。

### ドキュメント方針 `{@sdk_spec:s-h282}`

* 基本例は、default を使用します。
* runtime 別は、応用として説明します。

### 実装方針 `{@sdk_spec:s-h283}`

default パッケージは、内部的に node 実装に委譲します。

```ts id="default_impl"
export * from "@s2j/similarity-client-node";
```

### パッケージ構成 `{@sdk_spec:s-h284}`

```plaintext id="default_pkg"
@s2j/similarity-client         ← default (Node)
@s2j/similarity-client-node
@s2j/similarity-client-edge
@s2j/similarity-client-browser
```

### 利用例 `{@sdk_spec:s-h285}`

```ts id="default_use"
import { createClient } from "@s2j/similarity-client";
```

### 明示利用 (上級者) `{@sdk_spec:s-h286}`

```ts id="explicit_use"
import { createClient } from "@s2j/similarity-client-edge";
```

## SDK 命名規則 `{@sdk_spec:s-sdk-3}`

本プロジェクトでは、長期運用と可読性を確保するため、パッケージおよびモジュールの命名規則を統一します。

### 設計意図 (ゴール) `{@sdk_spec:s-h288}`

* パッケージの役割を、名前から即座に理解できるようにします。
* モノレポ運用での混乱を防ぎます。
* 将来的な拡張に対応します。

### 設計方針 (規約) `{@sdk_spec:s-h289}`

* `@s2j/` 接頭辞を統一します。
* `<domain>-<role>-<runtime>` の構造を採用します。
* role は、固定語彙を使用します。

### 責務 `{@sdk_spec:s-h290}`

* 命名を統一すること。
* 構造を明確化すること。

### 非責務 `{@sdk_spec:s-h291}`

* 実装内容を保証すること。
* バージョンを管理すること。

### 利点 `{@sdk_spec:s-h292}`

* 可読性を向上できること。
* 一貫性を確保できること。
* 拡張の容易性を期待できること。

### 注意点 `{@sdk_spec:s-h293}`

* 命名変更は、breaking change としてください。
* 初期設計で固定してください。

### 禁止事項 `{@sdk_spec:s-h294}`

* (utils、lib など) あいまいな名前にしないでください。
* runtime を省略した、特殊パッケージにしないでください。
* role が不明確な命名をしないでください。

### 命名フォーマット `{@sdk_spec:s-h295}`

```plaintext id="naming_format"
@s2j/<domain>-<role>-<runtime>
```

### 例 `{@sdk_spec:s-h296}`

```plaintext id="naming_examples"
@s2j/similarity-client          ← default
@s2j/similarity-client-node
@s2j/similarity-client-edge
@s2j/similarity-client-browser
@s2j/similarity-core
@s2j/similarity-contracts
```

### role 定義 `{@sdk_spec:s-role}`

| role | 意味 |
| --- | --- |
| client | API クライアント |
| core | ドメインロジック |
| contracts | 型・スキーマ |

### runtime 定義 `{@sdk_spec:s-runtime-2}`

| runtime | 意味 |
| --- | --- |
| node | Node.js |
| edge | Edge runtime |
| browser | Browser |

### import 一貫性 `{@sdk_spec:s-import}`

```ts id="naming_import"
import { createClient } from "@s2j/similarity-client-node";
```

### 将来拡張 `{@sdk_spec:s-h300}`

```plaintext id="naming_future"
@s2j/similarity-client-deno
@s2j/similarity-client-worker
```

## SDK と API バージョン `{@sdk_spec:s-sdk-api}`

### 設計意図 (ゴール) `{@sdk_spec:s-h302}`

SDK と API の互換性を、明確にします。

### 設計方針 (規約) `{@sdk_spec:s-h303}`

* SDK は、特定の API バージョンに対応します。
* breaking change 時は、SDK もメジャーアップします。

### 例 `{@sdk_spec:s-h304}`

```plaintext id="sdk_version"
API v1 ↔ SDK v1.x
API v2 ↔ SDK v2.x
```

### 注意 `{@sdk_spec:s-h305}`

SDK は、複数 API バージョンを同時サポートしません。

## メソッド命名規則 `{@sdk_spec:s-h306}`

### 設計意図 (ゴール) `{@sdk_spec:s-h307}`

SDK の公開 API を一貫した命名で統一し、ユーザーの理解コストを下げます。

### 設計方針 (規約) `{@sdk_spec:s-h308}`

* ドメイン用語を優先します。
* REST API と命名をそろえます。
* 汎用的すぎる名前 (calculate 等) は使用しません。

### 責務 `{@sdk_spec:s-h309}`

* SDK API の命名を統一すること。

### 非責務 `{@sdk_spec:s-h310}`

* REST エンドポイント定義

### 標準メソッド `{@sdk_spec:s-h311}`

```php
$result = $service->similarity($textA, $textB);
```

### 拡張例 `{@sdk_spec:s-h312}`

```php
$service->similarityBatch(...)
$service->similarityMatrix(...)
```

### 禁止事項 `{@sdk_spec:s-h313}`

* calculate / execute 等のあいまいな名称
* 同一機能に複数名称を持たせる

## 生成物の公開範囲 (Public Surface) `{@sdk_spec:s-public-surface}`

### 設計意図 (ゴール) `{@sdk_spec:s-h315}`

SDK の公開範囲を明確に定義し、ユーザーにとって安定した API と拡張性のバランスを提供します。

### 設計方針 (規約) `{@sdk_spec:s-h316}`

* 公開対象は、`contracts / core / client` の3層に分離します。
* ユーザーは、原則 `client (高レベル API)` のみを使用します。
* `contracts` は、型共有のために公開します。
* `core` は、低レベルユーザー向けに公開します (準公開扱い)。
* `raw client` は、デフォルトでは非公開とします。
* 低レベルアクセスは、明示的な opt-in とします。

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope-2}`

* バンドラ固有の最適化 (tree-shaking 詳細)
* 各言語 (PHP/TS) の細かな export 差異
* CDN 配布時の entry ポイント

### 責務 `{@sdk_spec:s-h318}`

* SDK の公開範囲を定義すること。
* 破壊的変更の影響範囲を最小化すること。
* ユーザーの選択肢 (高レベル / 低レベル) を提供すること。

### 非責務 `{@sdk_spec:s-h319}`

* raw client の具体実装
* 各 API エンドポイントの仕様
* 内部モジュール分割の詳細

### export 戦略 `{@sdk_spec:s-export}`

```json id="sdk_exports"
{
  "exports": {
    ".": "./client/index.js",
    "./core": "./core/index.js",
    "./contracts": "./contracts/index.js",
    "./raw": "./raw/index.js"
  }
}
```

### 設計上の原則 `{@sdk_spec:s-h321}`

```plaintext id="sdk_principle"
client   = 安定API (推奨)
core     = 拡張API (上級者向け)
contracts= 型共有
raw      = 非安定API (opt-in)
```

### 一貫性ルール `{@sdk_spec:s-h322}`

* README / Usage / Playground は、client を使用します。
* テストでは、core / contracts の直接利用を許可します。
* raw client は、ドキュメント上で明示的に「非推奨」扱いとします。

### ルール `{@sdk_spec:s-h323}`

* デフォルト import は、client のみ
* raw は、明示的 import のみ許可

### 公開範囲の定義 `{@sdk_spec:s-h324}`

#### 1. contracts (公開) `{@sdk_spec:s1}`

* DTO (codegen)
* 型定義
* エラー型 (DomainError など)

##### 用途 `{@sdk_spec:s-h326}`

* 型安全な連携
* 外部 SDK との境界

#### 2. core (公開・低レベル) `{@sdk_spec:s2}`

* 類似度計算 (CosineSimilarity 等)
* 純粋関数群

##### 用途 `{@sdk_spec:s-h328}`

* カスタム実装
* テスト用途

#### 3. client (公開・推奨) `{@sdk_spec:s3}`

* SimilarityService
* 高レベル API

##### 用途 `{@sdk_spec:s-h330}`

* 通常利用
* 最小のコードで機能利用

#### 4. raw client (非公開・限定公開) `{@sdk_spec:s4}`

##### 設計方針 (規約) `{@sdk_spec:s-h332}`

* デフォルトでは公開しません。
* 上級者向けに限定的に公開可能とします。

##### 用途 `{@sdk_spec:s-h333}`

* REST レベルの直接操作
* デバッグ・検証
* カスタムラッパー実装

##### 公開方法 (例) `{@sdk_spec:s-h334}`

```plaintext id="sdk_raw"
import { RawClient } from "sdk/raw"   // 明示的import
```

##### 注意 `{@sdk_spec:s-h335}`

* 破壊的変更の対象となる可能性があります。
* 安定 API としては、保証しません。

## OpenAPI Codegen と公開範囲 (Public Surface) `{@sdk_spec:s-openapi-codegen-public-surface}`

### 設計意図 (ゴール) `{@sdk_spec:s-h337}`

OpenAPI schema を source of truth とし、codegen による型安全な SDK 生成と、安定した公開 API (Public Surface) を提供します。

### 設計原則 `{@sdk_spec:s-h338}`

```plaintext id="codegen_principle"
契約は、生成
ロジックは、手書き
入口は、client
raw は、裏口
```

### 設計方針 (規約) `{@sdk_spec:s-h339}`

* OpenAPI schema を唯一の契約定義とします。
* DTO / contracts は、codegen により生成します。
* Application / core は、手書き実装とします。
* codegen 出力物は、contracts 層に配置します。
* SDK の公開範囲を、contracts / core / client に分離します。
* raw client は、opt-in の限定公開とします。

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope-3}`

* GraphQL codegen
* O/R マッパ codegen
* DB migration generation
* IDE plugin integration
* Swagger UI hosting

### 責務 `{@sdk_spec:s-h341}`

* OpenAPI と SDK の整合を保証すること。
* codegen の境界を定義すること。
* 公開 API の範囲を定義すること。

### 非責務 `{@sdk_spec:s-h342}`

* OpenAPI authoring UI
* release automation
* package publishing
* runtime hosting

### OpenAPI → Codegen パイプライン `{@sdk_spec:s-openapi-codegen}`

#### Source of Truth `{@sdk_spec:s-source-of-truth}`

```plaintext id="codegen_sot"
schema/openapi.yaml
```

#### 生成対象 `{@sdk_spec:s-h345}`

##### contracts `{@sdk_spec:s-contracts}`

* Request DTO
* Response DTO
* ErrorResponse
* enum / literal types

##### TypeScript `{@sdk_spec:s-typescript}`

```plaintext id="codegen_ts"
packages/ts-sdk/src/contracts/generated/
```

##### PHP `{@sdk_spec:s-php}`

```plaintext id="codegen_php"
packages/php-sdk/src/Contracts/DTO/Generated/
```

#### 非生成対象 `{@sdk_spec:s-h349}`

```plaintext id="codegen_manual"
* SimilarityService
* EmbeddingService
* Strategy
* Retry
* Timeout
* HttpClient
```

#### codegen 実行基盤 `{@sdk_spec:s-codegen}`

##### 推奨ツール `{@sdk_spec:s-h351}`

| 言語 | ツール |
| --- | --- |
| TypeScript | `openapi-typescript` |
| PHP | JanePHP or OpenAPI Generator |

#### 実行タイミング `{@sdk_spec:s-h352}`

##### 必須 `{@sdk_spec:s-h353}`

```plaintext id="codegen_trigger"
* schema/openapi.yaml 更新時
* CI
* release build
```

##### 推奨 `{@sdk_spec:s-h354}`

```plaintext id="codegen_optional"
* pre-commit check
* local generate script
```

#### CI ルール `{@sdk_spec:s-ci}`

##### 必須 `{@sdk_spec:s-h356}`

```plaintext id="codegen_ci"
1. codegen 実行
2. 差分検出
3. 未コミット生成物が存在したら fail
```

#### package scripts `{@sdk_spec:s-package-scripts}`

##### 例 `{@sdk_spec:s-h358}`

```json id="codegen_scripts"
{
  "scripts": {
    "generate": "pnpm generate:ts && pnpm generate:php",
    "generate:ts": "...",
    "generate:php": "..."
  }
}
```

### SDK 公開範囲 (Public Surface) `{@sdk_spec:s-sdk-public-surface}`

#### 1. contracts (公開) `{@sdk_spec:s1-2}`

##### 内容 `{@sdk_spec:s-h361}`

* generated DTO
* generated schema types
* ErrorResponse types

##### 用途 `{@sdk_spec:s-h362}`

* 型共有
* 外部統合
* シリアライズ

#### 2. core (公開・低レベル) `{@sdk_spec:s2-2}`

##### 内容 `{@sdk_spec:s-h364}`

* cosine similarity
* vector utilities
* pure functions

##### 方針 `{@sdk_spec:s-h365}`

* framework 非依存とします。
* runtime 非依存とします。

#### 3. client (公開・推奨) `{@sdk_spec:s3-2}`

##### 内容 `{@sdk_spec:s-h367}`

* SimilarityService
* EmbeddingService
* ApiClient

##### 方針 `{@sdk_spec:s-h368}`

* 通常ユーザーの正式入口とします。
* README / Playground は、client を使用します。

#### 4. raw client (限定公開) `{@sdk_spec:s4-2}`

##### 方針 `{@sdk_spec:s-h370}`

* opt-in のみとします。
* default export しません。
* 安定 API として保証しません。

##### export 例 `{@sdk_spec:s-export-2}`

```json id="codegen_exports"
{
  "exports": {
    ".": "./client/index.js",
    "./contracts": "./contracts/index.js",
    "./core": "./core/index.js",
    "./raw": "./raw/index.js"
  }
}
```

#### raw client の責務 `{@sdk_spec:s-raw-client}`

* REST endpoint を直接コールすること。
* low-level debugging をすること。
* custom transport をすること。

#### raw client を推奨しない理由 `{@sdk_spec:s-raw-client-2}`

```plaintext id="codegen_raw_reason"
* retry 責務が漏れる
* error mapping が崩れる
* runtime 差異が露出する
```

### 生成物と手書きコードの境界 `{@sdk_spec:s-h374}`

| 領域 | 生成 | 手書き |
| --- | --- | --- |
| DTO | ✔ | ✖ |
| OpenAPI types | ✔ | ✖ |
| Service | ✖ | ✔ |
| Strategy | ✖ | ✔ |
| Retry | ✖ | ✔ |
| Error mapping | ✖ | ✔ |

### ディレクトリ方針 `{@sdk_spec:s-h375}`

```plaintext id="codegen_dirs"
contracts/generated/ = codegen only
core/                = handwritten
client/              = handwritten
```

### 編集禁止ルール `{@sdk_spec:s-h376}`

#### generated 配下 `{@sdk_spec:s-generated}`

```plaintext id="codegen_no_edit"
手編集禁止
```

### 理由 `{@sdk_spec:s-h378}`

* regenerate 時に消失するため

#### README / Playground `{@sdk_spec:s-readme-playground}`

##### 方針 `{@sdk_spec:s-h380}`

* contracts を直接説明しません。
* client API を主入口とします。

## TypeScript SDK の最小実装スコープ `{@sdk_spec:s-typescript-sdk-2}`

### 設計意図 (ゴール) `{@sdk_spec:s-h382}`

TypeScript SDK において、「最低限必要な通信機能」と「ユーザー側に委譲する責務」の境界を明確化します。

### 設計原則 `{@sdk_spec:s-h383}`

* SDK は、軽量に
* Retry は、最小限に
* 高度制御は、ホストに委譲

### 設計方針 (規約) `{@sdk_spec:s-h384}`

* SDK は、軽量な API Client を提供します。
* 最低限の信頼性機能 (Retry / Timeout) は、SDK に含めます。
* 高度な可用性制御 (Circuit Breaker 等) は、含めません。
* HttpClient は、抽象化し、runtime 差異を吸収します。
* Retry / Timeout は、Adapter 層の責務とします。

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope-4}`

* Circuit Breaker
* Service Discovery
* Queue / Worker 管理
* 分散トレーシング基盤
* HTTP/3最適化

### 責務 `{@sdk_spec:s-h386}`

* TypeScript SDK の最小責務を定義すること。
* runtime 差異を吸収すること。
* 軽量な信頼性機能を提供すること。

### 責務分離 `{@sdk_spec:s-h387}`

| 層 | 責務 |
| --- | --- |
| ApiClient | 高レベル API |
| HttpClient | 通信抽象 |
| Retry | 一時的な障害耐性 |
| Timeout | 時間制御 |
| Application | ビジネスロジック |

### 非責務 `{@sdk_spec:s-h388}`

* 高度な可用性制御
* インフラストラクチャレベルのリトライ
* 分散システム管理

### 推奨構成 `{@sdk_spec:s-h389}`

```mermaid id="sdk_scope_structure"
flowchart TD
  A["ApiClient"] --> B["RetryHttpClient"]
  B --> C["TimeoutHttpClient"]
  C --> D["FetchHttpClient"]
```

### Decorator パターン `{@sdk_spec:s-decorator-2}`

#### 方針 `{@sdk_spec:s-h391}`

* リトライ/タイムアウトは、Decorator として実装します。
* HttpClient をラップする形を採用します。

#### 例 `{@sdk_spec:s-h392}`

```ts id="sdk_scope_decorator"
const client = new RetryHttpClient(
  new TimeoutHttpClient(
    new FetchHttpClient(fetch)
  )
)
```

### runtime 別 fetch `{@sdk_spec:s-runtime-fetch}`

| runtime | 実装 |
| --- | --- |
| Node.js | undici |
| Browser | native fetch |
| Edge | global fetch |

### 実装対象 (Included) `{@sdk_spec:s-included}`

#### 1. ApiClient `{@sdk_spec:s1-3}`

高レベル API を提供します。

##### 例 `{@sdk_spec:s-h396}`

```ts id="sdk_scope_api"
await client.similarity(textA, textB, model)
```

#### 2. HttpClient abstraction `{@sdk_spec:s2-3}`

runtime 差異を吸収します。

##### 例 `{@sdk_spec:s-h398}`

```ts id="sdk_scope_http"
interface HttpClient {
  fetch(input: RequestInfo, init?: RequestInit): Promise<Response>
}
```

#### 3. Timeout `{@sdk_spec:s3-3}`

リクエスト単位の timeout を提供します。

##### 例 `{@sdk_spec:s-h400}`

```ts id="sdk_scope_timeout"
timeoutMs?: number
```

#### 4. Retry (軽量) `{@sdk_spec:s4-3}`

一時的失敗に対する再試行を提供します。

##### 対象例 `{@sdk_spec:s-h402}`

```plaintext id="sdk_scope_retry_targets"
* network error
* timeout
* HTTP 429
* HTTP 503
```

#### Retry 方針 `{@sdk_spec:s-retry}`

* exponential backoff を推奨します。
* retry 回数は、小さく保ちます (たとえば `max: 3`)。
* idempotent な request のみ対象とします。

### 実装対象外 (Excluded) `{@sdk_spec:s-excluded}`

#### Circuit Breaker `{@sdk_spec:s-circuit-breaker}`

実装対象外とする理由は、下記のとおりです。

* SDK レイヤには過剰
* ホスト環境で制御すべき

#### Queue / Batch orchestration `{@sdk_spec:s-queue-batch-orchestration}`

実装対象外とする理由は、下記のとおりです。

* アプリケーション責務
* runtime ごとの差異が大きい

#### 自動キャッシュ `{@sdk_spec:s-h407}`

実装対象外とする理由は、下記のとおりです。

* キャッシュ戦略は、ユーザー依存
* 保存先 (memory / Redis 等) が未定義

## TypeScript SDK のエラー型 (DomainError) `{@sdk_spec:s-typescript-sdk-domainerror}`

### 設計意図 (ゴール) `{@sdk_spec:s-h409}`

REST API、OpenAPI、PHP SDK と整合した、型安全かつ判定容易な TypeScript エラー表現を提供します。

### 設計原則 `{@sdk_spec:s-h410}`

```plaintext id="ts_error_principle"
識別は、literal
型安全は、union
runtime 利便性は、class
```

### 設計方針 (規約) `{@sdk_spec:s-h411}`

* エラー識別は、`error.type` を基準とします。
* TypeScript 側では discriminated union を採用します。
* runtime 利便性のため Error class を併用します。
* enum は、使用せず、string literal union を使用します。
* REST の `error.type` と1対1対応を維持します。

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope-5}`

* i18n エラーメッセージ
* React ErrorBoundary 統合
* GraphQL エラー互換
* stack trace 標準化

### 責務 `{@sdk_spec:s-h413}`

* TS SDK のエラー表現を統一すること。
* REST / PHP と整合した型体系を提供すること。
* リトライ判定可能な分類を保証すること。

### 非責務 `{@sdk_spec:s-h414}`

* UI 表示
* ログ収集
* エラー監視基盤
* circuit breaker 制御

### 基本構造 `{@sdk_spec:s-h415}`

#### Error Type (string literal) `{@sdk_spec:s-error-type-string-literal}`

```ts id="ts_error_type"
type ErrorType =
  | 'validation_error'
  | 'auth_error'
  | 'permission_error'
  | 'not_found'
  | 'timeout'
  | 'rate_limit'
  | 'provider_error'
  | 'network_error'
  | 'internal_error'
```

#### DomainError (共通構造) `{@sdk_spec:s-domainerror-2}`

```ts id="ts_error_base"
interface DomainError {
  type: ErrorType
  message: string
  details?: unknown
}
```

#### Discriminated Union `{@sdk_spec:s-discriminated-union}`

```ts id="ts_error_union"
type SDKError =
  | ValidationError
  | AuthenticationError
  | AuthorizationError
  | TimeoutError
  | RateLimitError
  | ProviderError
  | NetworkError
  | InternalError
```

#### 具体型 `{@sdk_spec:s-h419}`

```ts id="ts_error_validation"
interface ValidationError extends DomainError {
  type: 'validation_error'
  details?: {
    field?: string
    reason?: string
  }
}
```

### Error Class (runtime 補助) `{@sdk_spec:s-error-class-runtime}`

#### 設計方針 (規約) `{@sdk_spec:s-h421}`

* `instanceof` 判定を可能にするため class を提供します。
* 型安全の正本は union とします。

#### 例 `{@sdk_spec:s-h422}`

```ts id="ts_error_class"
class SDKErrorBase extends Error {
  constructor(
    public type: ErrorType,
    message: string,
    public details?: unknown
  ) {
    super(message)
  }
}
```

### 判定方法 `{@sdk_spec:s-h423}`

#### 推奨 `{@sdk_spec:s-h424}`

```ts id="ts_error_check"
if (error.type === 'rate_limit') {
  // retry
}
```

#### 補助 `{@sdk_spec:s-h425}`

```ts id="ts_error_instanceof"
if (error instanceof RateLimitError) {
  // optional
}
```

### enum を使用しない理由 `{@sdk_spec:s-enum}`

* OpenAPI / JSON と整合しにくい
* tree-shaking に不利
* ESM / bundler 環境差異を増やす

### 採用方針 `{@sdk_spec:s-h427}`

```ts id="ts_error_literal"
type ErrorType = 'timeout' | 'network_error'
```

### REST との整合 `{@sdk_spec:s-rest}`

| REST error.type | TS type |
| --- | --- |
| validation_error | ValidationError |
| timeout | TimeoutError |
| rate_limit | RateLimitError |
| provider_error | ProviderError |

### throw モデル `{@sdk_spec:s-throw}`

#### 設計方針 (規約) `{@sdk_spec:s-h430}`

* SDK は、throw モデルを採用します。

```ts id="ts_error_throw"
await client.similarity(...)
```

失敗時は、下記のように catch 句で補足されます。

```ts id="ts_error_catch"
try {
  await client.similarity(...)
} catch (error) {
  if (isSDKError(error)) {
    ...
  }
}
```

### Type Guard `{@sdk_spec:s-type-guard}`

```ts id="ts_error_guard"
function isSDKError(error: unknown): error is SDKError
```

### OpenAPI との関係 `{@sdk_spec:s-openapi-3}`

#### 設計方針 (規約) `{@sdk_spec:s-h433}`

* OpenAPI の error schema を source of truth とします。
* TS 型は、codegen または mapping により生成可能とします。

## TypeScript SDK の最小実装スコープとエラー設計 `{@sdk_spec:s-typescript-sdk-3}`

### 設計意図 (ゴール) `{@sdk_spec:s-h435}`

TypeScript SDK において、下記を明確化し、WordPress 主用途の本ライブラリと整合した、安定 SDK を提供します。

* 公開 API の責務境界
* 通信レイヤの最小限の実装範囲
* 型安全なエラー表現

本 SDK は、standalone frontend SDK ではなく、下記での利用を主用途とします。

* 開発用途
* 管理画面
* Playground
* internal tooling

### 設計原則 `{@sdk_spec:s-h436}`

```plaintext
SDK is a stable wrapper
Generated code stays internal
Retry is lightweight
Errors are discriminated unions
```

### 設計方針 (規約) `{@sdk_spec:s-h437}`

* SDK は、高レベル wrapper client を提供します。
* generated raw client は、公開 API としません。
* HttpClient abstraction を持ちます。
* Timeout を SDK が提供します。
* 軽量 Retry を SDK が提供します。
* Circuit Breaker は、提供しません。
* Queue / orchestration は、提供しません。
* エラー識別は、`error.type` を基準とします。
* エラー型は、discriminated union を正本とします。
* ランタイム利便性のため、Error class を補助提供します。
* enum は、採用しません。

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope-6}`

* React hooks SDK
* browser UI SDK
* npm public package as primary product
* websocket transport
* GraphQL client
* offline sync

### 責務 `{@sdk_spec:s-h439}`

* stable TypeScript API を提供すること。
* ランタイム差異を吸収すること。
* timeout / retry を標準化すること。
* REST エラーを型安全に扱えるようにすること。
* OpenAPI 契約と整合すること。

### 非責務 `{@sdk_spec:s-h440}`

* circuit breaker
* queue orchestration
* distributed caching
* rate limiting enforcement
* infrastructure retry policy
* standalone production SDK

### 最小実装スコープ `{@sdk_spec:s-h441}`

#### 公開対象: ApiClient `{@sdk_spec:s-apiclient-4}`

下記のコード例のように、正式な公開入口です。

```ts
await client.similarity(textA, textB)
```

その責務は、下記のとおりです。

* high-level API
* request orchestration
* response mapping
* error normalization

#### 公開対象: HttpClient abstraction `{@sdk_spec:s-httpclient-abstraction}`

下記のコード例のように、ランタイム差異を吸収します。

```ts
interface HttpClient {
  fetch(input: RequestInfo, init?: RequestInit): Promise<Response>
}
```

#### 公開対象: Timeout `{@sdk_spec:s-timeout}`

SDK 標準機能として、下記を対象に提供します。

* hung request
* provider timeout
* transport timeout

#### 公開対象: Retry `{@sdk_spec:s-retry-2}`

下記の方針で、軽量 retry を提供します。

* exponential backoff
* small retry count
* idempotent request only

提供の対象は、下記のとおりです。

* network failure
* timeout
* HTTP `429`
* HTTP `503`

### 非公開対象 `{@sdk_spec:s-h446}`

下記は、公開 API としません。

* generated raw client
* transport internals
* low-level OpenAPI client

### 実装対象外: Circuit Breaker `{@sdk_spec:s-circuit-breaker-2}`

下記の理由により、実装対象外とします。

* SDK レイヤには過剰。
* 状態管理の責務を増やすため。

### 実装対象外: Queue / Batch orchestration `{@sdk_spec:s-queue-batch-orchestration-2}`

下記の理由により、実装対象外とします。

* application responsibility

### 実装対象外: distributed retry coordination `{@sdk_spec:s-distributed-retry-coordination}`

下記の理由により、実装対象外とします。

* deployment concern

### 実装対象外: caching `{@sdk_spec:s-caching}`

下記の理由により、実装対象外とします。

* storage policy がユーザー依存

### エラー型設計 `{@sdk_spec:s-h451}`

#### 正式方針 `{@sdk_spec:s-h452}`

TypeScript SDK のエラー型は、下記を正式仕様とします。

```ts
discriminated union
```

#### Error Type `{@sdk_spec:s-error-type}`

```ts
type ErrorType =
  | 'validation_error'
  | 'auth_error'
  | 'permission_error'
  | 'timeout'
  | 'rate_limit'
  | 'provider_error'
  | 'network_error'
  | 'internal_error'
```

#### SDK Error `{@sdk_spec:s-sdk-error}`

```ts
interface SDKError {
  type: ErrorType
  message: string
  details?: unknown
}
```

#### 具体型 `{@sdk_spec:s-h455}`

```ts
type SDKDomainError =
  | ValidationError
  | AuthenticationError
  | TimeoutError
  | RateLimitError
  | ProviderError
```

#### ランタイム補助 `{@sdk_spec:s-h456}`

`instanceof` や `runtime ergonomics` に対する補助用途として、下記のコード例のような、Error class を提供しても良いでしょう。

```ts
class SDKErrorBase extends Error
```

#### enum 不採用 `{@sdk_spec:s-enum-2}`

下記の理由により、enum は、採用しません。

* OpenAPI とズレる
* JSON と不整合
* bundle 増加
* tree shaking 不利

### OpenAPI / REST との整合 `{@sdk_spec:s-openapi-rest}`

error.type は、`snake_case` で統一します。

一致対象は、下記のとおりです。

* REST `payload`
* OpenAPI `enum`
* TS literal
* PHP `DomainError::$type`

### ランタイム差異 `{@sdk_spec:s-h459}`

| ランタイム | 転送 |
| --- | --- |
| Browser | native fetch |
| Edge | global fetch |
| Node | fetch / undici adapter |

## TypeScript SDK (@s2j/similarity-client) `{@sdk_spec:s-typescript-sdk-s2j-similarity-client}`

### 設計意図 (ゴール) `{@sdk_spec:s-h461}`

OpenAPI 契約に対応する TypeScript SDK として、HTTP ユーザー向けの安定した公開 API を提供します。

本 SDK は、generated raw client を直接公開せず、下記を含む wrapper SDK として提供し、HTTP ユーザーがランタイム差異や generated implementation detail を意識せず利用できる状態を目標とします。

* 型安全
* transport abstraction
* timeout / retry
* REST エラー正規化

また、WordPress 主用途の本プロジェクトにおいて、Node / Browser / Edge 等の差異を SDK 内部で吸収し、利用導線を簡潔に保ちます。

### 設計原則 `{@sdk_spec:s-h462}`

```plaintext
Public API is stable wrapper
Generated code stays internal
Retry is lightweight
Errors are normalized
Transport is replaceable
```

### 設計方針 (規約) `{@sdk_spec:s-h463}`

* 公開 API は、`@s2j/similarity-client` のみとします。
* generated raw client は、公開 API としません。
* OpenAPI generated code は、internal implementation とします。
* `ApiClient` を、高レベル HTTP entrypoint とします。
* transport は、`HttpClient` abstraction で差し替え可能とします。
* timeout は、SDK 標準機能とします。
* retry は、lightweight retry とします。
* retry 対象は、transient failure のみとします。
* REST ErrorResponse は、SDKError に正規化します。
* error 判定は、`error.type` を基準とします。
* SDK error は、discriminated union を正本とします。
* ランタイム ergonomics のため、Error class を補助提供します。
* enum は、採用しません。

### 責務 `{@sdk_spec:s-h464}`

SDK の責務は、下記のとおりです。

* 公開 HTTP API を安定したものにすること。
* トランスポートを抽象化すること。
* タイムアウト
* 軽量なリトライ
* REST エラーを標準化すること。
* 実行環境に依存しないクライアントアクセスにすること。
* 生成された実装を分離すること。

### 非責務 `{@sdk_spec:s-h465}`

SDK は、下記を責務としません。

* 成された raw クライアントデータの公開
* サーキットブレーカー
* キューのオーケストレーション
* 分散リトライの調整
* キャッシュの永続化
* インフラストラクチャのレート制限
* ブラウザー UI
* React フック

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope-7}`

* スタンドアローン型フロントエンドフレームワーク SDK
* websocket トランスポート
* GraphQL SDK
* primary product としての npm 公開エコシステムパッケージ
* ブラウザーサイドのランタイム・コード生成

### 実装済み `{@sdk_spec:s-h467}`

下記は、実装済みとします。

#### 公開 API `{@sdk_spec:s-api-7}`

パッケージ `packages/ts-client` の公開対象は、下記のとおりです。

* `createApiClient`
* `ApiClient`
* `ApiClient.similarity()`
* `ApiClient.embedding()`

#### Transport abstraction `{@sdk_spec:s-transport-abstraction}`

下記は、実装済みとします。

* `HttpClient`
* fetch abstraction
* ランタイム転送境界

#### Resilience `{@sdk_spec:s-resilience}`

下記は、実装済みとします。

* `withTimeout`
* `withRetry`

retry 対象は、下記のとおりです。

* network failure
* timeout
* HTTP `429`
* HTTP `503`

retry 方針は、下記のとおりです。

* exponential backoff
* lightweight retry
* idempotent transport retry

#### Error model `{@sdk_spec:s-error-model}`

下記は、実装済みとします。

* `SDKError`
* `SDKErrorBase`
* `isSDKError`
* REST ErrorResponse normalization

下記は、判定のコード例です。

```ts
if (error.type === 'rate_limit') { ... }
```

#### Generated code boundary `{@sdk_spec:s-generated-code-boundary}`

生成されたコードは、`tools/generated/ts` に配置され、その用途は下記となります。

* 開発
* 内部ツール
* コード生成成果物

公開 API ではありません。

### 100% 完了条件 `{@sdk_spec:s100}`

#### 利用導線 `{@sdk_spec:s-h474}`

[READ ME](README.md) (必要に応じて [使用方法](docs/interfaces/usage_spec.md)) に、下記を追記します。

* モノレポのパス
* install / workspace の使用方法
* createApiClient の最小限のサンプル
* ビルドコマンド
* codegen verify コマンド
* REST エンドポイントの使用方法

コード例は、下記のとおりです。

```plaintext
npm run build -w @s2j/similarity-client
npm run verify:codegen
```

HTTP ユーザーが利用方法で迷わない状態を「完成」とします。

#### テスト `{@sdk_spec:s-h475}`

`packages/ts-client` に、automated test を追加します。その対象は、下記のとおりです。

* モック化 HttpClient
* タイムアウト
* リトライ
* SDKError の正規化
* レスポンスの解析

#### CI ポリシー `{@sdk_spec:s-ci-2}`

engineering にて確定します。

* テストが必須
* CI の実行が必須
* 失敗ブロックはマージ

### 任意の品質向上 `{@sdk_spec:s-h477}`

成功レスポンスのランタイム検証の候補は、下記のとおりです。現状は、形状検証を中心としてます。

* Zod
* 軽量なスキーマガード

正式導入は、[型安全な SDK 設計](docs/interfaces/sdk_spec.md) / 運用ポリシーで別途確定します。

## TypeScript SDK の品質保証の方針 `{@sdk_spec:s-typescript-sdk-4}`

### 設計意図 (ゴール) `{@sdk_spec:s-h479}`

TypeScript SDK (`@s2j/similarity-client`) について、公開 API の安定性と回帰検知を保証しつつ、本プロジェクトの主製品である Composer ライブラリ (WordPress プラグイン / テーマへの組込み用途) と整合した、過不足のない品質保証の方針を定義します。

本 SDK は、スタンドアローンフロントエンド SDK ではなく、REST API 利用を補助するラッパークライアントです。
そのためブラウザー E2E やランタイム・スキーマ検証を標準の品質要件とはせず、責務に見合った軽量な品質保証を採用します。

### 設計方針 (規約) `{@sdk_spec:s-h480}`

* TypeScript SDK の品質保証は、軽量ユニットテストを基本とします。
* TypeScript SDK に ブラウザー E2E を要求しません。
* TypeScript SDK に WordPress 統合ライブテストを要求しません。
* HTTP 通信は、`HttpClient` abstraction をモック化して検証します。
* タイムアウト / リトライ / エラー標準化は、SDK の責務として検証します。
* OpenAPI 契約整合は、コード生成の再現性により保証します。
* success response のランタイム検証 (Zod 等) は、標準採用しません。
* generated raw クライアントの品質は、公開 API ではなく内部実装の品質として扱います。

### 責務 `{@sdk_spec:s-h481}`

TypeScript SDK の責務は、下記のとおりです。

* 公開 API の安定性
* リクエスト構築の正確性
* タイムアウトの正確性
* リトライの正確性
* REST エラーの標準化
* 型安全なエラー処理
* 軽量な回帰テスト

### 非責務 `{@sdk_spec:s-h482}`

TypeScript SDK の非責務は、下記のとおりです。

* ブラウザー自動化
* UI テスト
* フロントエンド E2E
* インフラストラクチャ統合
* プロバイダのライブ検証
* 分散リトライ
* サーキットブレーカー
* ランタイム・スキーマ検証

### 非対象 (Out of Scope) `{@sdk_spec:s-out-of-scope-8}`

* React SDK
* ブラウザー SDK のセキュリティ強化
* スタンドアローン npm SDK の製品化
* Playwright による自動化
* Cypress による自動化
* 本番環境のレスポンススキーマの検証

### テスト戦略: 採用 `{@sdk_spec:s-h484}`

TypeScript SDK の自動テストには、下記を採用します。

```plaintext
Vitest
mocked HttpClient
```

### テスト戦略: テスト対象 `{@sdk_spec:s-h485}`

#### ApiClient リクエスト構築 `{@sdk_spec:s-apiclient-5}`

検証対象は、下記のとおりです。

* HTTP メソッド
* エンドポイントパス
* ヘッダー
* 認証
* JSON ボディ
* リクエストのシリアライズ

#### タイムアウト `{@sdk_spec:s-h487}`

```ts
withTimeout()
```

上記コードを対象に、下記を検証します。

* 中断
* タイムアウトエラーのマッピング

#### リトライ `{@sdk_spec:s-h488}`

```ts
withRetry()
```

上記コードを対象に、下記を検証します。

* ネットワーク障害
* タイムアウト
* HTTP `429`
* HTTP `503`

下記は、非対象です。

* HTTP `400`
* HTTP `401`
* HTTP `403`

#### エラーの標準化 `{@sdk_spec:s-h489}`

REST ErrorResponse:

```json
{
  "error": {
    "type": "rate_limit"
  }
}
```

↓

```ts
SDKError
```

#### 型ガード `{@sdk_spec:s-h490}`

対象は、下記のとおりです。

```ts
isSDKError()
```

### 不採用 `{@sdk_spec:s-h491}`

下記は、採用しません。

* Playwright
* Cypress
* ブラウザー E2E
* HTTP ライブ統合
* 外部 API アクセス
* WordPress ランタイム統合

### ランタイム検証: 方針 `{@sdk_spec:s-h492}`

成功レスポンスの ランタイム検証 (Zod 等) は、標準採用しません。

### ランタイム検証: 理由 `{@sdk_spec:s-h493}`

本プロジェクトでは、下記の構成により、producer / consumer が同一リポジトリ内で管理されているためです。

```mermaid
flowchart TD
  A["schema/openapi.yaml"] --> B["generated TS"]
  B --> C["wrapper SDK"]
```

ランタイム検証を追加すると、下記が発生します。

* バンドルサイズの増加
* ランタイム・コスト
* 契約の重複
* ドリフトのリスク

### ランタイム検証: 例外 `{@sdk_spec:s-h494}`

下記コード例のような、開発アサーションとしてのみ、許容します。製品の依存関係としては、採用しません。

```ts
if (__DEV__) {
  schema.parse(response)
}
```
