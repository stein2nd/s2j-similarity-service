<!--
目的：「使用方法」の明文化
-->

# S2J Similarity Service - 使用方法

本ドキュメントは、本ライブラリの **具体的な使用方法 (PHP、JavaScript、TypeScript HTTP クライアント)** を定義します。
ユーザーが、最小構成で類似度を算出できることを目的とします。

## 概要 `{@usage_spec:s-h001}`

本ライブラリは、下記の機能を提供します。

* テキストから Embedding を生成します。
* 2つのテキストの、類似度を算出します。

ユーザーは、EmbeddingStrategyInterface を注入し、SimilarityService を利用します。

* Contracts 層の変更は、本仕様に影響します。
* Provider は、差し替え可能です。
* 将来的に REST API と併用可能です。

## 設計意図、設計方針、非対象 `{@usage_spec:s-h002}`

### 設計意図 (ゴール) `{@usage_spec:s-h003}`

ユーザーが内部実装を意識せず、**シンプルな API で類似度を利用できるようにします。**

### 設計方針 (規約) `{@usage_spec:s-h004}`

* DI (依存性注入) を前提とする。
* Strategy (Embedding 実装) を差し替え可能とする。
* インプロセスの計算は **PHP ライブラリ** が正本である。HTTP 経由は OpenAPI 契約を共有する **TypeScript SDK (`@s2j/similarity-client`)** (同一ファイル内の後述節) を参照する。

### 非対象 (Out of Scope) `{@usage_spec:s-out-of-scope}`

* フレームワークの統合 (WordPress、React 等)
* UI コンポーネント
* API キー管理の実装

## 基本構成 `{@usage_spec:s-h006}`

```mermaid id="usage_structure"
flowchart TD
  A["EmbeddingStrategyInterface (外部 API)"] --> B["SimilarityService (アプリケーション)"]
  B --> C["結果 (SimilarityScore)"]
```

## 処理フロー - End-to-End `{@usage_spec:s-end-to-end}`

```mermaid id="e2e_flow"
flowchart TD
  A["textA、textB"] --> B["EmbeddingStrategyInterface"]
  B --> C["EmbeddingVector"]
  C --> D["SimilarityCalculator"]
  D --> E["SimilarityScore"]
```

<!-- 小見出し「ApiClient 仕様 (型安全インターフェース)」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「通信制御 (Retry、Timeout、Circuit Breaker)」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「Fetch Abstraction (通信レイヤ抽象化)」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「HttpClient 実装 (Decorator パターン)」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「エラー型 (DomainError) 統一」は、docs/contracts/data_contract_spec.md に移動 -->

<!-- 小見出し「OpenAPI → Error 型マッピング」は、docs/contracts/codegen_spec.md に移動 -->

<!-- 小見出し「ApiClient の DI (Dependency Injection) 設計」は、docs/interfaces/sdk_spec.md に移動 -->

## PHP 使用例 `{@usage_spec:s-php}`

### 1. 初期化 `{@usage_spec:s1}`

```php id="php_init"
use S2J\Similarity\Application\SimilarityService;
use S2J\Similarity\Infrastructure\Embedding\OpenAIEmbeddingStrategy;

$strategy = new OpenAIEmbeddingStrategy($apiKey);
$service = new SimilarityService($strategy);
```

### 2. 類似度算出 `{@usage_spec:s2}`

```php id="php_usage"
$textA = "WordPress プラグイン開発";
$textB = "WP plugin development";

$score = $service->similarity(
    $textA,
    $textB,
    $model // optional
);

echo $score; // 0.0 - 1.0
```

### 3. 低レベル利用 (Embedding + Core) `{@usage_spec:s3}`

```php id="php_low"
use S2J\Similarity\Core\SimilarityCalculator;

$vectorA = $strategy->embed($textA);
$vectorB = $strategy->embed($textB);

$score = SimilarityCalculator::calculate($vectorA, $vectorB);
```

### ルール `{@usage_spec:s-h012}`

* DI 対象は、常に `strategy` と命名する。
* `provider` という変数名は、使用しない。

### 補足 `{@usage_spec:s-h013}`

* `$model` は、省略可能。
* 未指定時は、Strategy のデフォルトモデルが使用される。

## JavaScript / TypeScript (擬似コード) `{@usage_spec:s-javascript-typescript}`

本リポジトリは **PHP のライブラリ** として類似度計算を提供します。同一プロセスで動く TypeScript / JavaScript の `OpenAIEmbeddingStrategy` / `SimilarityService` クラスは **同梱していません**。下記は、PHP API と **対応関係を示す擬似コード** です。実運用では **PHP を呼び出す** か、デプロイ済み REST に **TypeScript SDK (`@s2j/similarity-client`)** からアクセスしてください。

### 1. 初期化 (擬似) `{@usage_spec:s1-2}`

```ts id="ts_init"
// 擬似コード (実装は PHP。import パスは存在しない)
const strategy = openAiEmbeddingStrategyFromEnv();
const service = new SimilarityService(strategy);
```

### 2. 類似度算出 (擬似) `{@usage_spec:s2-2}`

```ts id="ts_usage"
const textA = "WordPress プラグイン開発";
const textB = "WP plugin development";

const score = await service.similarity(textA, textB);

console.log(score);
```

### 3. 低レベル利用 (擬似) `{@usage_spec:s3-2}`

```ts id="ts_low"
const vectorA = await strategy.embed(textA);
const vectorB = await strategy.embed(textB);

const score = cosineSimilarity(vectorA, vectorB); // PHP では SimilarityCalculator::calculate に相当
```

## TypeScript SDK (`@s2j/similarity-client`) `{@usage_spec:s-typescript-sdk-s2j-similarity-client}`

本節は、モノレポの **`@s2j/similarity-client`** により、デプロイ済みの **REST API** に HTTP でアクセスする場合の手順です (PHP の `SimilarityService` を同一プロセスで呼ぶユースケースとは別層)。契約・公開境界・エラー型の正本は [**SDK 仕様**](sdk_spec.md) の「TypeScript SDK (@s2j/similarity-client)」です。

### パッケージの場所 `{@usage_spec:s-h019}`

| 項目 | 値 |
| --- | --- |
| ディレクトリ | `packages/ts-client` |
| npm 名 | `@s2j/similarity-client` |

### リポジトリ内でのインストールとビルド `{@usage_spec:s-h020}`

ルートで workspaces を解決してから、SDK をビルドします。

```zsh
npm ci
npm run build -w @s2j/similarity-client
```

OpenAPI / 生成コードとリポジトリ成果物に差分がないことを確認するには、ルートで下記を実行します。

```zsh
npm run verify:codegen
```

### 外部プロジェクトからの依存 (例) `{@usage_spec:s-h021}`

同一マシン上に本リポジトリがある場合、`package.json` の依存にパス指定が使えます。

```json
{
  "dependencies": {
    "@s2j/similarity-client": "file:../s2j-similarity-service/packages/ts-client"
  }
}
```

### `createApiClient` の最小例 `{@usage_spec:s-createapiclient}`

`createApiClient` は `POST /v1/similarity` と `POST /v1/embedding` を呼び出します。WordPress REST アダプタ利用時は、`baseUrl` に **`https://<サイト>/wp-json/s2j`** (末尾スラッシュなし) を渡すと、実行時 URL は `https://<サイト>/wp-json/s2j/v1/similarity` 等となり、[README.md](../../README.md) の REST 表と整合します。

```ts
import { createApiClient, isSDKError } from "@s2j/similarity-client";

const client = createApiClient({
  baseUrl: "https://example.com/wp-json/s2j",
  apiKey: process.env.S2J_REST_TOKEN,
});

try {
  const score = await client.similarity("文章 A", "文章 B");
  const { vector, dimension } = await client.embedding("文章");
  console.log(score, dimension, vector.length);
} catch (e) {
  if (isSDKError(e)) {
    if (e.type === "rate_limit") {
      /* … */
    }
  }
  throw e;
}
```

エラーは `error.type` (snake_case) で判別できる union です。例外クラスは補助であり、詳細は SDK 仕様のエラー節を参照してください。

## 設定 `{@usage_spec:s-h023}`

### 設定項目 `{@usage_spec:s-h024}`

| 項目 | 説明 |
| --- | --- |
| apiKey | Embedding API キー (`OpenAIEmbeddingStrategy` の第1引数) |
| defaultModel | デフォルトモデル (省略時は `text-embedding-3-small`) |
| endpoint | Embeddings API の URL (省略時は OpenAI デフォルト URL) |
| timeoutSeconds | cURL タイムアウト (秒、デフォルトは30) |

### 例 - PHP `{@usage_spec:s-php-2}`

```php id="php_config"
use S2J\Similarity\Infrastructure\Embedding\OpenAIEmbeddingStrategy;

$strategy = new OpenAIEmbeddingStrategy(
    apiKey: 'xxx',
    defaultModel: 'text-embedding-3-small',
    endpoint: 'https://api.openai.com/v1/embeddings',
    timeoutSeconds: 30,
);
```

## API キーの設定 `{@usage_spec:s-api}`

API キーは、アプリケーション側で管理し、Strategy に渡します。

```php id="usage_api_key"
use S2J\Similarity\Infrastructure\Embedding\OpenAIEmbeddingStrategy;

$strategy = new OpenAIEmbeddingStrategy(
    apiKey: getenv('OPENAI_API_KEY') ?: '',
);
```

## エラーハンドリング `{@usage_spec:s-h027}`

PHP の `SimilarityService` は、`S2J\Similarity\Contracts\Errors` 以下の **`DomainError` 派生** で失敗を表します。HTTP 経由で **TypeScript SDK (`@s2j/similarity-client`)** を使う場合は `isSDKError` と `error.type` を参照してください ([SDK 仕様](sdk_spec.md))。

### PHP (`SimilarityService`) `{@usage_spec:s-php-similarityservice}`

```php id="usage_try_catch"
use S2J\Similarity\Contracts\Errors\ProviderError;
use S2J\Similarity\Contracts\Errors\ValidationError;

try {
    $score = $service->similarity($textA, $textB);
} catch (ValidationError $e) {
    // 入力エラー
} catch (ProviderError $e) {
    // API エラー
}
```

### TypeScript SDK (HTTP) `{@usage_spec:s-typescript-sdk-http}`

```ts id="usage_try_catch_ts"
import { createApiClient, isSDKError } from "@s2j/similarity-client";

const client = createApiClient({
  baseUrl: "https://example.com/wp-json/s2j",
  apiKey: process.env.S2J_REST_TOKEN,
});

try {
  const score = await client.similarity(textA, textB);
} catch (e) {
  if (isSDKError(e) && e.type === "validation_error") {
    // 入力・契約エラー
  }
}
```

### 推奨 `{@usage_spec:s-h030}`

* エラー種別 (`error.type` または例外クラス) で分岐する。
* ユーザー表示とログを分離する。

## ベストプラクティス `{@usage_spec:s-h031}`

### Strategy の再利用 `{@usage_spec:s-strategy}`

* 毎回生成しない。
* シングルトンとして扱う。

### キャッシュ `{@usage_spec:s-h033}`

* Embedding 結果をキャッシュする。
* API コストを削減する。

### 非同期処理 - JavaScript `{@usage_spec:s-javascript}`

* 並列実行を可能とする。
* Promise.all を活用する。

<!-- 小見出し「CI での契約検証」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「semantic-release (自動バージョニング)」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「SDK 配布戦略」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「SDK の分割戦略 (client と core の分離)」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「SDK のマルチバージョン管理」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「モノレポ管理 (pnpm、turborepo)」は、docs/engineering/monorepo.md に移動 -->

<!-- 小見出し「OpenAPI Breaking Change 検出」は、docs/contracts/codegen_spec.md に移動 -->

<!-- 小見出し「Changesets vs semantic-release の比較」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「pnpm + Changesets + turborepo の実構成」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「`package.json` の具体的な分割設計」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「tsconfig 分割設計」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「ESLint と Prettier 共通化」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「CI フル構成」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「Vite、build 最適化」は、docs/engineering/build_and_replace.md に移動 -->

<!-- 小見出し「package exports 戦略 (ESM、CJS 対応)」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「dual package hazard 回避設計」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「NodeNext、bundler 解像度問題」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「edge runtime (CloudFlare Workers 対応)」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「ESM only 化戦略」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「runtime 別 build 出し分け (edge、node)」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「conditional exports の高度設計」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「edge、node の完全分離 (package 分割)」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「browser 専用 build」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「runtime の自動的な検出戦略」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「runtime 自動検出の削除 (完全ビルド依存化)」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「CDN 配布 (unpkg、`esm.sh`)」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「CDN 専用パッケージ分離」は、docs/interfaces/runtime_spec.md に移動 -->

<!-- 小見出し「default パッケージ設計 (入口統一)」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「SDK 命名規則 (かなり重要)」は、docs/interfaces/sdk_spec.md に移動 -->

<!-- 小見出し「README テンプレート設計」は、docs/engineering/codegen_pipeline.md に移動 -->

## 初期化方法 `{@usage_spec:s-h035}`

`SimilarityService` は、**Embedding 用 Strategy を1つ** だけ、コンストラクタに取ります。

```php id="usage_di"
use S2J\Similarity\Application\SimilarityService;

$service = new SimilarityService($strategy);
```

## Quick Start 最適化 `{@usage_spec:s-quick-start}`

本プロジェクトでは、ユーザーが最短で成功体験を得られるように、Quick Start を最適化します。

### 設計意図 (ゴール) `{@usage_spec:s-h037}`

* 初回での成功体験を、最速で提供する。
* 離脱率を下げる。
* 学習コストを最小化する。

### 設計方針 (規約) `{@usage_spec:s-h038}`

* 10行以内で完結する。
* コピー & ペーストで動作する。
* 前提条件を最小化する。

### 責務 `{@usage_spec:s-h039}`

* 初回での成功体験を提供すること。
* 導入障壁を低減すること。

### 非責務 `{@usage_spec:s-h040}`

* 詳細設定
* 高度なユースケース

### 要件 `{@usage_spec:s-h041}`

* 外部依存なし (最低限)
* API キーは、環境変数で説明すること。
* エラー処理は、省略 (後述)

### 成功基準 `{@usage_spec:s-h042}`

* 1分以内に動くこと。
* エラーなく実行できること。
* 結果が確認できること。

### Good 例 `{@usage_spec:s-good}`

* 単一ファイル
* 即実行可能
* 結果がすぐ見える

### NG 例 `{@usage_spec:s-ng}`

* 設定が多すぎる
* ファイル分割が必要
* 長い説明

### 段階構成 `{@usage_spec:s-h045}`

```mermaid id="quick_steps"
flowchart TD
	A["最小実行"] --> B["オプション追加"]
	B --> C["実運用例"]
```

### CDN 版 Quick Start `{@usage_spec:s-cdn-quick-start}`

```html id="quick_cdn"
<script type="module">
  import { createClient } from "https://esm.sh/@s2j/similarity-client-browser";

  const client = createClient({ baseUrl: "..." });
</script>
```

### CLI (任意) `{@usage_spec:s-cli}`

```bash id="quick_cli"
curl -X POST /similarity ...
```

### 最小構成 `{@usage_spec:s-h048}`

```ts id="quick_min"
import { createClient } from "@s2j/similarity-client";

const client = createClient({ baseUrl: "..." });

await client.similarity({
  text1: "A",
  text2: "B"
});
```

<!-- 小見出し「README 自動生成 (docs から)」は、docs/engineering/codegen_pipeline.md に移動 -->

<!-- 小見出し「playground (ブラウザー実行環境)」は、docs/engineering/playground.md に移動 -->

<!-- 小見出し「docs → OpenAPI → README → Playground の完全連動」は、docs/engineering/codegen_pipeline.md に移動 -->

<!-- 小見出し「サンプルコード自動同期」は、docs/engineering/codegen_pipeline.md に移動 -->

<!-- 小見出し「examples → テスト → Playground の完全共有」は、docs/engineering/playground.md に移動 -->

<!-- 小見出し「Storybook 的な UI ドキュメント」は、docs/engineering/playground.md に移動 -->

<!-- 小見出し「examples → SDK テスト → E2E 連動」は、docs/engineering/playground.md に移動 -->

<!-- 小見出し「OpenAPI から Story 自動生成」は、docs/engineering/playground.md に移動 -->

<!-- 小見出し「OpenAPI → Playground 自動生成」は、docs/engineering/playground.md に移動 -->

<!-- 小見出し「examples → Story 双方向同期」は、docs/engineering/playground.md に移動 -->

<!-- 小見出し「完全コード生成 (SDK 含む)」は、docs/contracts/codegen_spec.md に移動 -->

## GUI で OpenAPI 編集 → 即反映 `{@usage_spec:s-gui-openapi}`

本プロジェクトでは、OpenAPI を GUI で編集し、その変更を即座に SDK、ドキュメント、Playground に反映するしくみを提供します。

### 設計意図 (ゴール) `{@usage_spec:s-h050}`

* 非エンジニアでも、仕様編集を可能にする。
* 変更の即時反映による、フィードバックの高速化を目指す。
* 開発体験の向上を目指す。

### 設計方針 (規約) `{@usage_spec:s-h051}`

* OpenAPI を中心にすべて連動させる。
* GUI 編集は、schema を直接更新する。
* 保存時に、自動で codegen を実行する。

### 責務 `{@usage_spec:s-h052}`

* OpenAPI 編集 UI を備えること。
* 即時反映すること。

### 非責務 `{@usage_spec:s-h053}`

* ビジネスの判断
* リリースの管理

### 構成 `{@usage_spec:s-h054}`

```plaintext id="gui_structure"
openapi-editor/
  UI (フォーム)
  schema viewer
  validation
```

### UI 要素 `{@usage_spec:s-ui}`

* エンドポイントの追加
* パラメータの編集
* 型の編集
* バリデーションの設定

### 技術例 `{@usage_spec:s-h056}`

| ツール | 用途 |
| --- | --- |
| Swagger Editor | 基本 UI |
| Redocly | 表示 |
| custom UI | 拡張 |

### フロー `{@usage_spec:s-h057}`

```mermaid id="gui_flow"
flowchart TD
  A["GUI 編集"] --> B["openapi.yaml 更新"]
  B --> C["codegen"]
  C --> D["SDK / README / Playground 更新"]
```

### リアルタイム反映 `{@usage_spec:s-h058}`

```mermaid id="gui_realtime"
flowchart TD
  A["変更"] --> B["watch"]
  B --> C["codegen"]
  C --> D["reload"]
```

### バリデーション `{@usage_spec:s-h059}`

* OpenAPI schema 検証
* breaking change 検出
* CI 連携

### 推奨運用 `{@usage_spec:s-h060}`

* GUI は、ブランチ上で利用する。
* Pull-Request レビューが必須である。

### 利点 `{@usage_spec:s-h061}`

* 非エンジニア対応ができること。
* 変更を即時確認できること。
* 開発速度を向上できること。

### 注意点 `{@usage_spec:s-h062}`

* 誤操作リスクが不可避である。
* バージョン管理が重要である。

<!-- 小見出し「OpenAPI → DB schema 連動」は、docs/contracts/codegen_spec.md に移動 -->

## ノーコード化 (完全 GUI 操作) `{@usage_spec:s-gui}`

本プロジェクトでは、OpenAPI を中心とした GUI 操作により、コードを書かずに API、SDK、UI、DB を構築可能とします。

### 設計意図 (ゴール) `{@usage_spec:s-h064}`

* 非エンジニアでも開発可能にする。
* 開発スピードを最大化する。
* 仕様変更のコストを最小化する。

### 設計方針 (規約) `{@usage_spec:s-h065}`

* すべての変更は GUI 経由で OpenAPI に反映する。
* GUI 操作は、codegen パイプラインに接続する。
* 手動コード編集は、最小限に抑える。

### 責務 `{@usage_spec:s-h066}`

* GUI による開発を支援すること。
* ノーコード環境を提供すること。

### 非責務 `{@usage_spec:s-h067}`

* 高度アルゴリズムの設計
* パフォーマンスの最適化

### 全体フロー `{@usage_spec:s-h068}`

```mermaid id="auth_flow"
flowchart TD
  A["GUI 操作"] --> B["OpenAPI 更新"]
  B --> C["codegen"]
  C --> D["SDK / DB / UI / Playground 更新"]
```

### GUI 機能 `{@usage_spec:s-gui-2}`

* エンドポイントの作成
* パラメータの定義
* 型の編集
* バリデーションの設定
* 認証の設定

### 制御機構 `{@usage_spec:s-h070}`

* バージョンの管理 (Git 連携)
* Breaking change の検出
* Rollback

### 生成対象 `{@usage_spec:s-h071}`

| 項目 | 内容 |
| --- | --- |
| API | エンドポイント |
| SDK | クライアント |
| DB | スキーマ |
| UI | Playground / Story |
| Docs | README |

### UI 構成 `{@usage_spec:s-ui-2}`

* API Editor
* Schema Builder
* Preview (Playground)
* Diff Viewer

### 推奨 `{@usage_spec:s-h073}`

* コア部分は、エンジニアが設計する
* GUI は、拡張・運用に利用する

### 利点 `{@usage_spec:s-h074}`

* 開発の民主化ができること。
* 高速なプロトタイピングができること。
* 一貫した設計ができること。

### 注意点 `{@usage_spec:s-h075}`

* 柔軟性が制限される。
* 高度ロジックの表現が困難になる。

<!-- 小見出し「マルチテナント対応」は、docs/governance/security.md に移動 -->

<!-- 小見出し「RBAC (権限管理)」は、docs/governance/security.md に移動 -->

## ワークフローエンジン連携 `{@usage_spec:s-h076}`

本プロジェクトでは、外部ワークフローエンジンと連携し、処理の自動化・状態管理を実現します。

### 設計意図 (ゴール) `{@usage_spec:s-h077}`

* 非同期処理を管理する。
* 業務フローを可視化する。
* 拡張性を確保する。

### 設計方針 (規約) `{@usage_spec:s-h078}`

* ワークフローは、外部エンジンに委譲する。
* SDK は、トリガー・結果取得のみ担当する。
* 状態は、明示的に管理する。

### 責務 `{@usage_spec:s-h079}`

* フローを統合すること。
* 状態を管理すること。

### 非責務 `{@usage_spec:s-h080}`

* ワークフローの定義
* UI の設計

### フロー `{@usage_spec:s-h081}`

```mermaid id="workflow_flow"
flowchart TD
  A["API コール"] --> B["Workflow trigger"]
  B --> C["処理実行 (外部)"]
  C --> D["結果取得"]
```

### 連携方法 `{@usage_spec:s-h082}`

* Webhook
* Queue (Kafka、SQS)
* REST API

### 状態管理 `{@usage_spec:s-h083}`

* `pending`
* `running`
* `completed`
* `failed`

### 利用例 `{@usage_spec:s-h084}`

* バッチ処理
* 承認フロー
* AI 処理パイプライン

### 技術例 `{@usage_spec:s-h085}`

| ツール | 用途 |
| --- | --- |
| Temporal | ワークフロー |
| n8n | ノーコード |
| Step Functions | AWS |

### 利点 `{@usage_spec:s-h086}`

* 柔軟に処理を制御できること。
* 可視化できること。
* 再実行ができること。

### 注意点 `{@usage_spec:s-h087}`

* 複雑性の増加に注意すること。
* デバッグ難易度の増加に注意すること。

<!-- 小見出し「監査ログ (Audit Log)」は、docs/governance/compliance.md に移動 -->

<!-- 小見出し「SLA / Rate Limiting」は、docs/governance/compliance.md に移動 -->

<!-- 小見出し「課金 (Billing)」は、docs/governance/compliance.md に移動 -->

<!-- 小見出し「メトリクス (Observability)」は、docs/sre/observability.md に移動 -->

<!-- 小見出し「アラート設計 (Alerting)」は、docs/sre/observability.md に移動 -->

<!-- 小見出し「コスト最適化 (FinOps)」は、docs/sre/observability.md に移動 -->

<!-- 小見出し「SLO 設計 (より精密な品質管理)」は、docs/sre/reliability.md に移動 -->

<!-- 小見出し「自動復旧 (Self-healing)」は、docs/sre/reliability.md に移動 -->

<!-- 小見出し「カオスエンジニアリング」は、docs/sre/reliability.md に移動 -->

<!-- 小見出し「自動スケーリング戦略」は、docs/sre/scaling.md に移動 -->

<!-- 小見出し「グローバル分散設計」は、docs/sre/scaling.md に移動 -->

<!-- 小見出し「災害復旧 (DR)」は、docs/sre/scaling.md に移動 -->

<!-- 小見出し「マルチクラウド戦略」は、docs/sre/scaling.md に移動 -->

<!-- 小見出し「データガバナンス」は、docs/governance/data_governance.md に移動 -->

<!-- 小見出し「セキュリティ監査 (`SOC2` / ISO)」は、docs/governance/compliance.md に移動 -->

<!-- 小見出し「ゼロトラストセキュリティ」は、docs/governance/security.md に移動 -->

<!-- 小見出し「データレジデンシー対応」は、docs/governance/data_governance.md に移動 -->

<!-- 小見出し「内部統制 (SOX)」は、docs/governance/compliance.md に移動 -->

## 用語・命名規則 (Usage / サンプルコード) `{@usage_spec:s-usage}`

### 設計意図 (ゴール) `{@usage_spec:s-h089}`

ドキュメント上の用語・命名と実装コードを完全一致させ、ユーザー・実装者の認知負荷と誤解を排除します。

### 設計方針 (規約) `{@usage_spec:s-h090}`

* サンプルコードの命名は、実装と完全一致させること。
* 抽象インターフェースとしては `EmbeddingStrategyInterface` を型の入口とする (`BatchEmbeddingStrategyInterface` はこれを拡張)。
* DI されるインスタンスは、`strategy` と命名する。
* `provider` という用語は、使用しない (概念としてのみ存在し、命名には使わない)。
* 実装クラスは、`*EmbeddingStrategy` 形式で統一する。

### 非対象 (Out of Scope) `{@usage_spec:s-out-of-scope-2}`

* README の文章表現の細かな文言
* UI / CLI における表示用ラベル
* 外部ドキュメントとの命名整合

### 責務 `{@usage_spec:s-h092}`

* ドキュメントと実装の命名を一致させること。
* サンプルコードの正確性を保証すること。
* ユーザーが迷わない命名体系を提供すること。

### 非責務 `{@usage_spec:s-h093}`

* 内部実装の詳細命名 (private 変数など)
* 外部ライブラリの命名規則
* IDE 補完やコード生成ツールの挙動

### 標準命名 `{@usage_spec:s-h094}`

| 概念 | 正式名称 | 使用例 |
| --- | --- | --- |
| 抽象 | EmbeddingStrategyInterface | 型ヒント |
| 実装 | OpenAIEmbeddingStrategy | クラス名 |
| 変数 | strategy | `$strategy` |
| サービス | SimilarityService | `$service` |

### PHP 使用例 `{@usage_spec:s-php-3}`

```php id="usage_php_correct"
use S2J\Similarity\Application\SimilarityService;
use S2J\Similarity\Infrastructure\Embedding\OpenAIEmbeddingStrategy;

$strategy = new OpenAIEmbeddingStrategy($apiKey);

$service = new SimilarityService($strategy);

$score = $service->similarity($textA, $textB, $model);
```

### TypeScript SDK (HTTP) の例 `{@usage_spec:s-typescript-sdk-http-2}`

インプロセスの `SimilarityService` は PHP のみです。Node / ブラウザーからは REST 経由で `@s2j/similarity-client` を使います。

```ts id="usage_ts_correct"
import { createApiClient } from "@s2j/similarity-client";

const client = createApiClient({
  baseUrl: "https://example.com/wp-json/s2j",
  apiKey: process.env.S2J_REST_TOKEN,
});

const score = await client.similarity(textA, textB);
```

### 用語整理 `{@usage_spec:s-h097}`

* Provider
  * 外部 API の概念 (OpenAI / Claude / Gemini)
  * **命名としては使用しない**
* Strategy
  * 実装上の抽象および具象クラスの名称として使用する。

### 禁止事項 `{@usage_spec:s-h098}`

* `provider` という変数名の使用
* `EmbeddingProvider` という型・クラス名の使用
* インターフェース名をクラス名として使用すること (たとえば、`OpenAIEmbeddingStrategyInterface`)

## API 統合方針 (旧 API 廃止) `{@usage_spec:s-api-api}`

### 設計意図 (ゴール) `{@usage_spec:s-h100}`

SDK の公開 API を単一の体系に統合し、ユーザー・実装者・ドキュメント間の不整合を排除します。

### 設計原則 `{@usage_spec:s-h101}`

* 公開入口は、1つ
* 命名は、1つ
* 責務は、1つ

### 設計方針 (規約) `{@usage_spec:s-h102}`

* `S2J\Similarity\...` を唯一の正式 API とする。
* `S2J\SimilarityService\...` は、旧 API として廃止する。
* 旧 API は、互換レイヤを提供せず削除する。
* README、examples、Playground、SDK は、新 API のみを使用する。
* API 命名は、`similarity()`、`embed()` に統一する。

### 非対象 (Out of Scope) `{@usage_spec:s-out-of-scope-3}`

* 後方互換性の維持
* 旧 API ラッパー
* 自動 migration tool
* semantic alias

### 責務 `{@usage_spec:s-h104}`

* SDK の公開 API を統一すること。
* 命名体系を安定化すること。
* ドキュメントと実装を一致させること。

### 非責務 `{@usage_spec:s-h105}`

* 旧 API ユーザーの自動移行
* legacy adapter 提供
* 廃止 warning ランタイム

### 現行 API `{@usage_spec:s-api-2}`

#### 正式 API (採用) `{@usage_spec:s-api-3}`

`S2J\Similarity\...`

たとえば

```php id="api_new_example"
$service->similarity($textA, $textB)
$strategy->embed($text)
```

### 旧 API (削除対象) `{@usage_spec:s-api-4}`

`S2J\SimilarityService\...

たとえば

```php id="api_old_example"
$service->compare(...)
$strategy->getEmbedding(...)
```

### 廃止理由 `{@usage_spec:s-h109}`

#### 1. 責務重複 `{@usage_spec:s1-3}`

* 新 API と旧 API が、実質同一の機能を提供している。

#### 2. 命名不整合 `{@usage_spec:s2-3}`

* `compare()` vs `similarity()`
* `getEmbedding()` vs `embed()`

#### 3. DI 設計との不整合 `{@usage_spec:s3-3}`

旧 API は、下記を直接引数に持ち、現在の Strategy / DI 設計と整合しません。

* API key
* language
* locale

#### 4. ドキュメント分裂防止 `{@usage_spec:s4}`

下記を単一 API に統一します。

* README
* examples
* Playground
* SDK

### 統一後の公開入口 `{@usage_spec:s-h114}`

#### Application 層 `{@usage_spec:s-application}`

* `SimilarityService`
* `EmbeddingService`

#### Strategy `{@usage_spec:s-strategy-2}`

* `EmbeddingStrategyInterface`
* `OpenAIEmbeddingStrategy`
* `ClaudeEmbeddingStrategy`
* `GeminiEmbeddingStrategy`

### 命名規則 `{@usage_spec:s-h117}`

| 役割 | 正式名称 |
| --- | --- |
| 類似度計算 | `similarity()` |
| embedding 取得 | `embed()` |
| 抽象 | `EmbeddingStrategyInterface` |

### 削除方針 `{@usage_spec:s-h118}`

* 旧 API は、段階的な廃止ではなく、即時削除となる。
* compatibility layer は、提供しない。
* namespace ごと削除する。

#### 削除対象 `{@usage_spec:s-h119}`

* `S2J\SimilarityService\...`
* `compare()`
* `getEmbedding()`

### migration 方針 `{@usage_spec:s-migration}`

#### 旧 `{@usage_spec:s-h121}`

```php id="api_before"
$service->compare($a, $b)
```

#### 新 `{@usage_spec:s-h122}`

```php id="api_after"
$service->similarity($a, $b)
```

### README / examples `{@usage_spec:s-readme-examples}`

#### ルール `{@usage_spec:s-h124}`

* すべて新 API のみ掲載する。
* 旧 API の記述を残さない。

### Playground / SDK `{@usage_spec:s-playground-sdk}`

#### ルール `{@usage_spec:s-h126}`

* Playground は、新 API のみ利用する。
* codegen 出力も、新 API 前提とする。
