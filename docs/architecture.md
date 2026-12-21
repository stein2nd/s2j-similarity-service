<!--
目的：「フォルダー構成、主要ファイル、技術スタック、ビルド、責務、実行ロジック」の明文化
-->

# S2J Similarity Service - アーキテクチャー

本ドキュメントでは、本プロジェクトを **Composer パッケージとして実装するための指針** を定義します。

## 全体構成 `{@architecture:s-h001}`

### 設計意図 (ゴール) `{@architecture:s-h002}`

類似度算出ロジックを、環境非依存かつ再利用可能な形で提供しつつ、副作用 (外部 API、I/O) を制御可能にします。

### 設計方針 (規約) `{@architecture:s-h003}`

* コアロジックと副作用を分離します。
* レイヤーごとに責務を限定します。
* 外部依存は、インターフェース経由で扱います。

### フォルダー構成 (想定) `{@architecture:s-h004}`

* dist は、スコープごとに独立する生成物です。他コードから、直接依存してはなりません (常に src または generated を参照すること)。
  * `root/dist`: アプリケーションビルド成果物
  * `packages/*/dist`: 各パッケージの配布成果物
* generated ディレクトリは、src とは独立した領域であり、schema (OpenAPI) から生成される契約の派生物です。手動編集は禁止します。
* generate スクリプトは、下記を保証します。
  * 冪等性 (べきとうせい。何度実行しても同じ結果)
  * 生成物の完全上書き
  * 手動編集の消去

```plaintext id="arch_structure"
s2j-similarity-service/
├─── `README.md`
├─── `README.txt`
├─── `LICENSE`
├─── `package.json`  # ビルド設定
├─── node_modules/  # 依存 npm モジュール
├─── `vite.config.ts`
├─── `tsconfig.json`
├─── `eslint.config.js`  # ESLint 設定
├─── docs/  # 仕様・設計ドキュメント
├┬── src/  # TypeScript
│├┬─ Core/  # ドメインロジック
││└─ ...
│├┬─ Contracts/  # データ構造、外部契約
││└─ ...
│├┬─ Infrastructure/  # 外部 API、I/O
││└─ ...
│├┬─ Application/  # ユースケース単位の処理
││└─ ...
│├┬─ Interfaces/  # 外部 (PHP、REST、UI) との接続点
││├─ `ApiClient.ts`
││└─ ...
│└┬─ types/  # グローバル型定義 (手書き型のみ)
│　├─ `index.ts`
│　└─ `dom.d.ts`  # DOM
├┬─── packages/
│├┬── ts-client/  # Contracts
││├┬─ generated/  # schema/openai.yaml から codegen
│││├┬─ models/
││││└─ `types.ts`  # TypeScript 型 (契約型のみ)
│││├┬─ schemas/
││││└─ `schema.ts`  # Zod スキーマ
│││└┬─ api/  # 任意 (純粋生成のみ)
│││　└─ `rawClients.ts`
││├┬─ dist/  # npm パッケージ配布用
│││├─ `types.js`  # types.ts のトランスパイル物
│││├─ `schema.js`  # schema.ts のトランスパイル物
│││└─ `rawClients.js`  # 任意の純粋生成された api ファイルのトランスパイル物
││├─ `package.json`
││└─ ...
│└┬── php/
│　├┬─ src/
│　│└┬─ Contracts/
│　│　└┬─ DTO/  # scripts/generate/php.sh で schema/openai.yaml から codegen された php DTO
│　│　　├─ `SimilarityRequest.php`
│　│　　├─ `SimilarityResponse.php`
│　│　　├─ `EmbeddingRequest.php`
│　│　　└─ `EmbeddingResponse.php`
│　└─ ...
├┬── schema/  # Source of Truth
│├─ `openapi.yaml`
│└─ ...
├┬── scripts/
│└┬─ generate/
│　├─ `all.zsh`  # 共通の入り口
│　├─ `ts.zsh`
│　├─ `php.zsh`
│　└─ ...
└┬── dist/  # Vite ビルド成果物 (Git 管理外)
　└┬─ js/
　　└─ ...  # src 直下の Core、Contracts、Infrastructure、Application、Interfaces のトランスパイル物
```

## レイヤー構成 `{@architecture:s-h005}`

### Core `{@architecture:s-core}`

#### 設計意図 (ゴール) `{@architecture:s-h007}`

純粋なドメインロジックを保持します。

#### 設計方針 (規約) `{@architecture:s-h008}`

* 副作用を持ちません。
* 外部依存を持ちません。

### Contracts `{@architecture:s-contracts}`

#### 設計意図 (ゴール) `{@architecture:s-h010}`

データ構造と外部契約を定義します。

#### 設計方針 (規約) `{@architecture:s-h011}`

* 型・スキーマを Source of Truth とします。
* 入出力仕様を一元管理します。

### Contracts の分類 `{@architecture:s-contracts-2}`

本プロジェクトにおける Contracts は、2種類存在します。

* External Contracts (OpenAPI)
  * `schema/openapi.yaml` を唯一の Source of Truth します。
  * codegen により生成されます。
* Internal Contracts (`src/Contracts`)
  * アプリケーション内部のインターフェース定義です。
  * 外部契約とは独立して定義されます。

### Infrastructure `{@architecture:s-infrastructure}`

#### 設計意図 (ゴール) `{@architecture:s-h014}`

外部 API や I/O を扱います。

#### 設計方針 (規約) `{@architecture:s-h015}`

* Core から直接参照させません。
* インターフェースを介して接続します。

### Application `{@architecture:s-application}`

#### 設計意図 (ゴール) `{@architecture:s-h017}`

ユースケース単位の処理を定義します。

#### 設計方針 (規約) `{@architecture:s-h018}`

* Core と Infrastructure を調停します。
* トランザクション境界を担います。

#### SimilarityService `{@architecture:s-similarityservice}`

本サービスは、ユースケース単位のエントリーポイントです。
本サービスの責務は、下記の通りです。

* テキスト入力を受け取ること。
* EmbeddingStrategyInterface を用いて、ベクトルを取得すること。
* Core に委譲して、類似度スコアを算出すること。

#### 補足 `{@architecture:s-h020}`

* Application 層は、EmbeddingStrategyInterface にのみ依存します。
* 具体実装 (OpenAI / Claude / Gemini) は、Infrastructure 層で提供されます。
### Interfaces `{@architecture:s-interfaces}`

#### 設計意図 (ゴール) `{@architecture:s-h022}`

外部 (PHP、REST、UI) との接続点とします。

#### 設計方針 (規約) `{@architecture:s-h023}`

* 入出力の整形と検証を担当します。
* 認証・認可をここで扱います。

#### ApiClient の責務 `{@architecture:s-apiclient}`

ApiClient は、外部 API コールの高レベルインターフェースを提供します。

ApiClient の責務は、下記の通りです。

* 認証すること (API キー付与)。
* リトライを制御すること。
* エラーをハンドリングすること。
* rawClient をラップすること。

下記は、ApiClient の責務に含まれません。

* DTO 定義 (generated に委譲)
* ビジネスロジック (Application に委譲)

## `generated/api` の位置付け `{@architecture:s-generated-api}`

`generated/api` は、OpenAPI から自動生成される低レベルクライアントです。

* 認証、リトライ、エラーハンドリングは含みません。
* 直接利用は推奨しません。
* `src/Interfaces/ApiClient` から利用します。

## 責務分離ポリシー `{@architecture:s-h026}`

### 設計意図 (ゴール) `{@architecture:s-h027}`

変更影響を局所化し、保守性を高めます。

### 設計方針 (規約) `{@architecture:s-h028}`

* What (契約・仕様) と How (実装) を分離します。
* Source of Truth は Contracts に集約します。

### レイヤーごとの責務 `{@architecture:s-h029}`

| レイヤー | 責務 |
| --- | --- |
| Contracts | What |
| Core | How (純ロジック) |
| Infrastructure | How (副作用) |
| Application | 制御 |
| Interfaces | 入出力 |

### 検証の Source of Truth `{@architecture:s-source-of-truth}`

バリデーションの定義は、Contracts 層の OpenAPI を唯一の正とします。

* Contracts は、概念仕様です。
* Interfaces は、OpenAPI 由来のスキーマでランタイム検証を実施します。

## PHP パッケージの責務分離 `{@architecture:s-php}`

### 設計意図 (ゴール) `{@architecture:s-h032}`

生成コード (DTO) とドメインロジックを分離し、変更耐性と保守性を確保します。

### 設計方針 (規約) `{@architecture:s-h033}`

* PHP パッケージは、DTO とドメインロジックを分離します。
* 生成コード (DTO) は、契約境界に限定します。
* ドメインロジックは、手書き実装とします。

### 責務 `{@architecture:s-h034}`

* レイヤ分離を定義すること。
* PHP 実装の構造を決定すること。

### 非責務 `{@architecture:s-h035}`

* DTO の生成方法
* API 仕様の定義

### DTO の位置付け `{@architecture:s-dto}`

* 外部 API との入出力専用です。
* 内部ロジックでは、直接使用しません。

### 構成 `{@architecture:s-h037}`

```plaintext id="php_structure"
packages/php/
  src/
    Contracts/
      DTO/        ← codegen (OpenAPI)
    Domain/
      Model/
      ValueObject/
    Application/
      SimilarityService
    Infrastructure/
      Embedding/
```

### データ変換 `{@architecture:s-h038}`

```plaintext id="php_mapping"
DTO → Domain Model → 計算 → Domain Model → DTO
```

### 禁止事項 `{@architecture:s-h039}`

* DTO をドメインモデルとして使用する。
* DTO をそのままビジネスロジックに渡す。

## 通信レイヤの責務分離 `{@architecture:s-h040}`

```mermaid id="net_layer"
flowchart TD
  A["ApiClient (retry)"] --> B["HttpClient (timeout / circuit breaker)"]
  B --> C["fetch / transport"]
```

### ルール `{@architecture:s-h041}`

* リトライは、HttpClient に持たせない。
* タイムアウトは、ApiClient に持たせない。
* サーキットブレーカーは、HttpClient の責務とする。

## Observability の責務分離 `{@architecture:s-observability}`

### 構造 `{@architecture:s-h043}`

```plaintext id="obs_arch"
Core        → ログなし
Application → 軽量ログ
Interfaces  → 主要イベント
Infra       → 詳細ログ
```

### ルール `{@architecture:s-h044}`

* Core は、ログ出力を行いません。
* Application / Interfaces で emit します。
* Infrastructure は、詳細ログを出してよい

## ランタイム依存の分離 `{@architecture:s-h045}`

### 構造 `{@architecture:s-h046}`

```mermaid id="runtime_arch"
flowchart TD
  A["Core"] --> B["Application"]
  B --> C["Interfaces (ApiClient)"]
  C --> D["Infrastructure (HttpClient / ランタイム実装)"]
```

### ルール `{@architecture:s-h047}`

* ランタイム依存は、Infrastructure 層に閉じ込めます。
* Core / Application は、ランタイムを知りません。
* Interfaces は、抽象のみを扱います。

## 非同期境界の分離 `{@architecture:s-h048}`

### 構造 `{@architecture:s-h049}`

```mermaid id="async_arch"
flowchart TD
  A["Infrastructure (async I/O)"] --> B["Interfaces (async API)"]
  B --> C["Application (sync)"]
  C --> D["Core (sync)"]
```

### ルール `{@architecture:s-h050}`

* 非同期は、Infrastructure に閉じ込めます。
* Core は、完全同期。
* Interfaces が境界となります。

## 副作用 (External API) の扱い `{@architecture:s-external-api}`

### 設計意図 (ゴール) `{@architecture:s-h052}`

外部 API 依存を隔離し、テスト容易性を確保します。

### 設計方針 (規約) `{@architecture:s-h053}`

* Embedding API は Infrastructure に閉じ込めます。
* Application 経由でのみコールします。
* 例外は、ドメインエラーに変換します。

## 外部 API 連携の設計 (Strategy + Adapter) `{@architecture:s-api-strategy-adapter}`

### 設計意図 (ゴール) `{@architecture:s-h055}`

外部 Embedding API への依存を分離し、プロバイダ差し替えとテスト容易性を確保します。

### 設計方針 (規約) `{@architecture:s-h056}`

* Strategy パターンにより、抽象化します。
* Adapter パターンにより、外部 API をラップします。
* Core、Application は、具体実装に依存しません。

### 構成 `{@architecture:s-h057}`

```mermaid
flowchart TD
  A["SimilarityService"] --> B["EmbeddingStrategyInterface"]
  B --> C["OpenAIEmbeddingStrategy、ClaudeEmbeddingStrategy、…"]
  C --> D["External API"]
```

### インターフェース定義 (概念) `{@architecture:s-h058}`

```php
interface EmbeddingStrategyInterface
{
    public function embed(
        string $text,
        ?string $model = null
    ): array;
}
```

#### ルール `{@architecture:s-h059}`

* 概念コードも [外部 API 仕様](./contracts/embedding_api_spec.md) に完全追従します。 
* 省略シグネチャを許可しません。

### 実装責務 `{@architecture:s-h060}`

| 要素 | 責務 |
| --- | --- |
| Interface | 契約定義 |
| Strategy | API コール |
| Adapter | レスポンス変換 |

### 依存の向き `{@architecture:s-h061}`

* Application → Interface に依存します。
* Interface → 実装には依存しません。
* 実装 → 外部 API に依存します。

### 効果 `{@architecture:s-h062}`

* プロバイダの差し替えが、可能になります。
* Mock 実装が容易になります。
* 外部 API の変更影響を局所化できます。

## Embedding 実装 (Strategy + Adapter) `{@architecture:s-embedding-strategy-adapter}`

### 設計意図 (ゴール) `{@architecture:s-h064}`

外部 Embedding API の差異を吸収し、ドメインロジックを純粋に保ちます。

### Strategy の責務 `{@architecture:s-strategy}`

* 外部 API をコールすること (HTTP / SDK)。
* レスポンスを取得すること。

### Adapter の責務 (Strategy 内に内包) `{@architecture:s-adapter-strategy}`

* JSON → float[] に変換すること。
* 正規化 (L2) すること。
* 次元整合を保証すること。

### 構成 `{@architecture:s-h067}`

```mermaid id="infra_structure"
flowchart TD
  A["Application"] --> B["EmbeddingStrategyInterface"]
  B --> C["[Decorator] CachedEmbeddingStrategy (任意)"]
  C --> D["OpenAIEmbeddingStrategy"]
  C --> E["ClaudeEmbeddingStrategy"]
  C --> F["GeminiEmbeddingStrategy"]
```

### ルール `{@architecture:s-h068}`

* Adapter は、独立クラスに分離しなくてもよい
* Strategy 内部に実装してよい

## API キーの扱い `{@architecture:s-api}`

### 方針 `{@architecture:s-h070}`

* API キーは、Strategy に注入します。
* ライブラリは、永続保持しません。

### 例 `{@architecture:s-h071}`

```plaintext id="infra_apikey"
new OpenAIEmbeddingStrategy({ apiKey })
```

## キャッシュ (Decorator) `{@architecture:s-decorator}`

### 設計意図 (ゴール) `{@architecture:s-h073}`

Embedding API のコストを削減し、性能を改善します。

### 責務 `{@architecture:s-h074}`

* 外部 API 依存を吸収すること。
* データを変換すること。
* 拡張 (cache 等) を受け入れること。

### 非責務 `{@architecture:s-h075}`

* 類似度計算
* ビジネスロジック

### 構造 `{@architecture:s-h076}`

```mermaid id="infra_cache"
flowchart TD
  A["EmbeddingStrategyInterface"] --> B["CachedEmbeddingStrategy"]
  B --> C["Inner Strategy (OpenAI 等)"]
```

### ルール `{@architecture:s-h077}`

* キャッシュは、Infrastructure 層に配置
* Strategy をラップします。

## Embedding 抽象化レイヤー `{@architecture:s-embedding}`

### 設計意図 (ゴール) `{@architecture:s-h079}`

外部 Embedding API への依存を分離し、ドメインロジックの純粋性を維持し、差し替え可能な構造を提供します。

### 責務 `{@architecture:s-h080}`

* 依存方向を明確化すること。
* レイヤ分離を保証すること。

### 非責務 `{@architecture:s-h081}`

* Strategy の具体仕様
* 外部 API 設計

### 依存構造 `{@architecture:s-h082}`

```mermaid id="dep_structure"
flowchart TD
  A["Infrastructure (API 実装)"] --> B["Application (Strategy 依存)"]
  B --> C["Core (純粋関数)"]
```

```mermaid id="emb_arch"
flowchart TD
  A["Application"] --> B["EmbeddingStrategyInterface"]
  B --> C["OpenAIEmbeddingStrategy"]
  B --> D["ClaudeEmbeddingStrategy"]
  B --> E["GeminiEmbeddingStrategy"]
```

### 依存ルール `{@architecture:s-h083}`

* Core は、外部依存を持たない (インターフェースにも依存しない)
* Application が、EmbeddingStrategyInterface に依存する
* Infrastructure が、その実装を提供する

* EmbeddingStrategyInterface を唯一の抽象とします。
* 各プロバイダは、Strategy + Adapter として実装します。

### ルール `{@architecture:s-h084}`

* Core は、純粋計算のみを担当します。
* Embedding 取得は、Application 層で行います。
* Core は、EmbeddingStrategyInterface を参照してはなりません。

* Provider という別インターフェースは、定義しません。
* Strategy が、その役割を兼ねます。

## 権限設計 `{@architecture:s-h085}`

### 設計意図 (ゴール) `{@architecture:s-h086}`

最小権限の原則を維持し、安全な API 利用を保証します。

### 設計方針 (規約) `{@architecture:s-h087}`

* 認証と認可を Interfaces 層に集約します。
* UI と API の権限モデルを一致させます。

### 認証・認可フロー `{@architecture:s-h088}`

```mermaid id="auth_flow"
flowchart TD
  A["UI"] --> B["認証情報付与"]
  B --> C["REST API"]
  B --> D["認可チェック"]
  D --> E["Application 実行"]
```

### 認可チェック `{@architecture:s-h089}`

* 各エンドポイントで明示的に実施します。
* ユースケース単位で権限を定義します。

## DI と依存方向 `{@architecture:s-di}`

### 構造 `{@architecture:s-h091}`

```mermaid id="di_arch"
flowchart TD
  A["Application / Service"] --> B["Interface (抽象)"]
  B --> C["Infrastructure (実装)"]
```

### ルール `{@architecture:s-h092}`

* 上位層は、Interface のみを参照します。
* 実装は、外部から注入します。
* Service 内で依存を生成しません。

## Contracts 層の構成 (補足) `{@architecture:s-contracts-3}`

### 設計意図 (ゴール) `{@architecture:s-h094}`

生成コードと手書き契約を明確に分離します。

### 構成 `{@architecture:s-h095}`

```plaintext
src/
  Contracts/
    EmbeddingStrategyInterface.php   ← 手書き契約
    DTO/                             ← codegen (OpenAPI)
```

### 依存関係 `{@architecture:s-h096}`

```mermaid id="auth_flow"
flowchart TD
  A["Application"] --> B["EmbeddingStrategyInterface (Contracts)"]
  B --> C["Infrastructure (Strategy 実装)"]
```

### ルール `{@architecture:s-h097}`

* Contracts は、「抽象契約」と「DTO」を含みます。
* DTO は、生成物として扱う (編集禁止) します。
* 抽象インターフェースは、手書きで管理します。

## ランタイム検証 `{@architecture:s-h098}`

### 設計意図 (ゴール) `{@architecture:s-h099}`

不正入力を早期に検出し、システム全体の整合性を維持します。

### 設計方針 (規約) `{@architecture:s-h100}`

* スキーマを Source of Truth とします。
* Interfaces 層で検証します。

## エラーハンドリング、ログ `{@architecture:s-h101}`

### 設計意図 (ゴール) `{@architecture:s-h102}`

エラーの一貫性とデバッグ容易性を確保します。

### 設計方針 (規約) `{@architecture:s-h103}`

* エラー構造を統一します。
* ログは Infrastructure に集約します。

## フロントエンドとの状態管理 `{@architecture:s-h104}`

### 設計意図 (ゴール) `{@architecture:s-h105}`

API レスポンスに応じた、一貫した UI 挙動を保証します。

### 設計方針 (規約) `{@architecture:s-h106}`

* ステータスごとに、状態遷移を定義します。
* リトライ可能な設計とします。

## レイヤー横断の処理フロー `{@architecture:s-h107}`

### 設計意図 (ゴール) `{@architecture:s-h108}`

処理の流れと、責務境界を明確にします。

### 設計方針 (規約) `{@architecture:s-h109}`

* Application をトランザクション境界とします。

```mermaid id="flow_layers"
flowchart TD
  A["Interfaces"] --> B["Application"]
  B --> C["Core + Infrastructure"]
  C --> D["Response"]
```

## キャッシュの配置 `{@architecture:s-h110}`

### 構造 `{@architecture:s-h111}`

```mermaid id="cache_arch"
flowchart TD
  A["EmbeddingStrategy"] --> B["CacheDecorator"]
  B --> C["External API"]
```

### ルール `{@architecture:s-h112}`

* キャッシュは、Infrastructure 層に配置します。
* Core / Application は、キャッシュを認識しません。

## 冪等性 (べきとうせい) `{@architecture:s-h113}`

### 設計意図 (ゴール) `{@architecture:s-h114}`

再実行時の副作用を制御します。

### 設計方針 (規約) `{@architecture:s-h115}`

* 読み取り系は、冪等を確保します。
* 書き込み系は、設計に応じて制御します。

## 技術スタック `{@architecture:s-h116}`

* PHP (Composer)
* Node.js (npm)
* OpenAI Embedding API

## ビルド、契約生成 `{@architecture:s-h117}`

### 設計意図 (ゴール) `{@architecture:s-h118}`

契約と実装の乖離を防ぎます。

### 設計方針 (規約) `{@architecture:s-h119}`

* OpenAPI を契約の Source of Truth とします。
* 型、バリデーションを自動生成します。

## End-to-End 実行フロー `{@architecture:s-end-to-end}`

### 設計意図 (ゴール) `{@architecture:s-h121}`

ユーザーが、最短で動作理解できるようにします。

### 設計方針 (規約) `{@architecture:s-h122}`

* 最小構成で動作する例を提供します。

```php id="sample_e2e"
$service = new SimilarityService($config);
$score = $service->similarity($textA, $textB);
```

```plaintext
1. similarity(textA, textB, model)
2. embed(textA, model)
3. embed(textB, model)
4. cosineSimilarity
```
