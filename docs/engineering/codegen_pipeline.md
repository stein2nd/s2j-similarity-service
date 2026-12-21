<!-- 
 docs→OpenAPI→SDK
 -->

# S2J Similarity Service - コード生成パイプライン

## 概要 `{@codegen_pipeline:s-h001}`

本仕様は、docs → OpenAPI → SDK → README → Playground へと連動する、コード生成パイプラインを定義します。

## 設計意図、設計方針、非対象 `{@codegen_pipeline:s-h002}`

### 設計意図 (ゴール) `{@codegen_pipeline:s-h003}`

* ドキュメントと実装を完全同期します。
* 単一変更点から、全成果物を生成します。
* 人手による更新ミスを排除します。

### 設計方針 (規約) `{@codegen_pipeline:s-h004}`

* `docs` を起点とした、一方向フローとします。
* OpenAPI を中間表現として、統一します。
* `examples` を、実行コードの唯一のソースとします。

### 責務 `{@codegen_pipeline:s-h005}`

* docs → OpenAPI → SDK → README → Playground の生成フローを定義すること。
* 各生成ステップの依存関係を整理すること。
* 自動同期ルールを定義すること。

### 非責務 `{@codegen_pipeline:s-h006}`

* 個別 codegen ツールの実装詳細
* SDK 内部構造
* UI 表現

### 非対象 (Out of Scope) `{@codegen_pipeline:s-out-of-scope}`

* GUI 編集ツールの実装詳細
* CI/CD の詳細定義
* SDK 内部ロジック

### CI `{@codegen_pipeline:s-ci}`

* 差分チェックが必須

### フロー `{@codegen_pipeline:s-h009}`

```mermaid
flowchart TD
  A["docs"] --> B["OpenAPI"]
  B --> C["SDK"]
  C --> D["README"]
  D --> E["Playground"]
```

## README テンプレート設計 `{@codegen_pipeline:s-readme}`

本プロジェクトでは、各パッケージにおいて一貫した README 構造を採用し、ユーザーが最短で理解・導入できるようにします。

### 設計意図 (ゴール) `{@codegen_pipeline:s-h011}`

* 初見ユーザーの理解コストを下げます。
* ドキュメント品質を均一化します。
* Quick Start への導線を最短化します。

### 設計方針 (規約) `{@codegen_pipeline:s-h012}`

* README は、「導入→使用→詳細」の順で構成します。
* すべてのパッケージで、同一テンプレートを使用します。
* 1分以内に動くサンプルを、最上部に置きます。

### 責務 `{@codegen_pipeline:s-h013}`

* 初期導入のガイドであること。
* 利用の入口を提供すること。

### 非責務 `{@codegen_pipeline:s-h014}`

* 詳細な仕様説明 (docs に委譲)
* 実装の解説

### 記述ルール `{@codegen_pipeline:s-h015}`

* コードは、最小限にします。
* 冗長な説明は、docs に委譲します。
* 実行可能な例のみ、掲載します。

### Runtime 対応 `{@codegen_pipeline:s-runtime}`

| runtime | パッケージ |
| --- | --- |
| Node | @s2j/similarity-client |
| Edge | @s2j/similarity-client-edge |
| Browser | @s2j/similarity-client-browser |

### テンプレート構成 `{@codegen_pipeline:s-h017}`

```plaintext id="readme_structure"
# パッケージ名

## Overview
## Quick Start (最重要)
## Installation
## Usage
## Runtime対応
## API 概要
## Advanced (任意)
## FAQ
## License
```

### Overview `{@codegen_pipeline:s-overview}`

* 何をするライブラリか
* どの問題を解決するか
* どの環境で使えるか

### Quick Start (例) `{@codegen_pipeline:s-quick-start}`

```ts id="readme_quick"
import { createClient } from "@s2j/similarity-client";

const client = createClient({ baseUrl: "..." });

const score = await client.similarity({
  text1: "hello",
  text2: "hi"
});

console.log(score);
```

## README 自動生成 (docs から) `{@codegen_pipeline:s-readme-docs}`

本プロジェクトでは、docs 配下の仕様書を Source of Truth とし、README を自動生成することで、ドキュメントの一貫性を維持します。

### 設計意図 (ゴール) `{@codegen_pipeline:s-h021}`

* ドキュメントの二重管理を防ぎます。
* README と仕様書の乖離を排除します。
* 更新コストを削減します。

### 設計方針 (規約) `{@codegen_pipeline:s-h022}`

* docs を一次情報 (Source of Truth) とします。
* README は、生成物とします (手編集禁止)。
* CI で差分検出・強制同期します。

### 責務 `{@codegen_pipeline:s-h023}`

* README を自動生成すること。
* ドキュメントと同期すること。

### 非責務 `{@codegen_pipeline:s-h024}`

* docs の内容品質
* Markdown の整形

### 利点 `{@codegen_pipeline:s-h025}`

* 常に最新の README を維持できること。
* メンテナンスコストを削減できること。
* ドキュメントの信頼性を向上できること。

### 注意点 `{@codegen_pipeline:s-h026}`

* README の手動編集は、禁止にしてください。
* docs の構造変更に注意してください。

### データフロー `{@codegen_pipeline:s-h027}`

```mermaid id="readme_flow"
flowchart TD
	A["docs/ (Markdown)"] --> B["scripts/generate/readme.zsh"]
	B --> C["README.md (生成)"]
```

### 対象ソース `{@codegen_pipeline:s-h028}`

| docs | README 反映 |
| --- | --- |
| overview.md | Overview |
| usage_spec.md | Usage / Quick Start |
| concept.md | Background |

### 生成戦略 `{@codegen_pipeline:s-h029}`

* セクション単位で抽出します。
* Markdown をそのまま転用します。
* 必要に応じてテンプレートに埋め込みます。

### スクリプト例 `{@codegen_pipeline:s-h030}`

```bash id="readme_script"
#!/bin/zsh

cat docs/overview.md > README.md
cat docs/interfaces/usage_spec.md >> README.md
```

### CI 検証 `{@codegen_pipeline:s-ci-2}`

```bash id="readme_ci"
./scripts/generate/readme.zsh
git diff --exit-code
```

## docs → OpenAPI → README → Playground の完全連動 `{@codegen_pipeline:s-docs-openapi-readme-playground}`

本プロジェクトでは、ドキュメント・契約・実行環境を一貫したパイプラインで連動させます。

### 設計意図 (ゴール) `{@codegen_pipeline:s-h033}`

* 仕様と実装の乖離を、完全に排除します。
* すべてのアウトプットを、単一の情報源から生成します。
* ドキュメント更新を、即座に実行環境に反映します。

### 設計方針 (規約) `{@codegen_pipeline:s-h034}`

* Source of Truth は、docs と OpenAPI に限定します。
* README、SDK、Playground は、すべて生成物とします。
* 手動編集は、禁止します。

### 責務 `{@codegen_pipeline:s-h035}`

* 全レイヤの同期を保証すること。
* 情報の一貫性を維持すること。

### 非責務 `{@codegen_pipeline:s-h036}`

* コンテンツの品質
* UX のデザイン

### 利点 `{@codegen_pipeline:s-h037}`

* 常に整合した状態を維持できること。
* ドキュメント信頼性を最大化できること。
* 開発効率を向上できること。

### 注意点 `{@codegen_pipeline:s-h038}`

* 初期構築コストが高くなります。
* パイプラインが複雑化します。

### 全体フロー `{@codegen_pipeline:s-h039}`

```mermaid id="full_pipeline"
flowchart TD
	A["docs/"] --> B["OpenAPI (schema/openapi.yaml)"]
	B --> C["codegen (TS / PHP)"]
	C --> D["README 生成"]
	D --> E["Playground 反映"]
```

### 役割分担 `{@codegen_pipeline:s-h040}`

| レイヤ | 役割 |
| --- | --- |
| docs | 意図・仕様 |
| OpenAPI | 契約 |
| codegen | 実装補助 |
| README | 利用ガイド |
| Playground | 実行環境  |

### 同期ポイント `{@codegen_pipeline:s-h041}`

* OpenAPI 更新 → 型 / SDK 再生成
* docs 更新 → README 再生成
* Usage 変更 → Playground 更新

### 失敗条件 `{@codegen_pipeline:s-h042}`

* README と docs が不一致である。
* OpenAPI と型が不一致である。
* Playground サンプルが不整合である。

### CI フロー `{@codegen_pipeline:s-ci-3}`

```mermaid id="ci_pipeline"
flowchart TD
	A["docs 変更検出"] --> B["OpenAPI 検証"]
	B --> C["codegen 実行"]
	C --> D["README 生成"]
	D --> E["Playground build"]
	E --> F["差分チェック"]
```

## サンプルコード自動同期 `{@codegen_pipeline:s-h044}`

本プロジェクトでは、README、docs、Playground に掲載するサンプルコードを、単一ソースから自動同期します。

### 設計意図 (ゴール) `{@codegen_pipeline:s-h045}`

* サンプルコードの乖離を防ぎます。
* コピー & ペーストで動く保証を維持します。
* メンテナンスコスト削減します。

### 設計方針 (規約) `{@codegen_pipeline:s-h046}`

* サンプルコードは、`/examples/` に集約します。
* README、docs、Playground は、参照のみとします。
* CI で動作検証を行います。

### 責務 `{@codegen_pipeline:s-h047}`

* サンプルを一元管理すること。
* 動作を保証すること。

### 非責務 `{@codegen_pipeline:s-h048}`

* 実運用コード
* パフォーマンスの最適化

### 利点 `{@codegen_pipeline:s-h049}`

* 常に動くサンプルであること。
* ドキュメントの信頼性を向上できること。
* 開発効率を向上できること。

### 注意点 `{@codegen_pipeline:s-h050}`

* examples の責務が、肥大化します。
* サンプル粒度を管理する必要があります。

### テスト方針 `{@codegen_pipeline:s-h051}`

* すべての examples は、実行可能であること。
* 型エラーがゼロであること。
* API 応答を確認すること。

### NG パターン `{@codegen_pipeline:s-ng}`

* README に直接コードを記述しないでください。
* Playground 専用コードを分岐しないでください。
* 手動で更新しないでください。

### CI 検証 `{@codegen_pipeline:s-ci-4}`

```bash id="example_ci"
pnpm test:examples
```

### Playground 連携 `{@codegen_pipeline:s-playground}`

* examples/browser.ts を直接読み込みます。
* UI から切り替えできます。

### ディレクトリ構成 `{@codegen_pipeline:s-h055}`

```plaintext id="examples_structure"
examples/
  basic.ts
  node.ts
  edge.ts
  browser.ts
```

### スクリプト例 `{@codegen_pipeline:s-h056}`

```bash id="example_sync"
cp examples/basic.ts playground/main.ts
```

### 利用方法 `{@codegen_pipeline:s-h057}`

#### README への埋め込み `{@codegen_pipeline:s-readme-2}`

````md id="example_embed"
```ts
// examples/basic.ts
```
````

(ビルド時に内容を展開)

## OpenAPI 検証ルール `{@codegen_pipeline:s-openapi}`

### 設計意図 (ゴール) `{@codegen_pipeline:s-h060}`

契約の不整合を CI 上で検出し、生成物の破綻を防ぎます。

### CI ポリシー `{@codegen_pipeline:s-ci-5}`

* schema 変更時に、必ず検証します。
* 不整合がある場合は、ビルドを失敗します。

### チェック項目 `{@codegen_pipeline:s-h062}`

* `required` が正しく定義されているか ?
* `nullable` の使用が適切か ?
* `enum` が完全列挙されているか ?

### 推奨ツール `{@codegen_pipeline:s-h063}`

* openapi-cli / spectral など

## Codegen 再生成タイミング `{@codegen_pipeline:s-codegen}`

### 設計意図 (ゴール) `{@codegen_pipeline:s-h065}`

生成物と Source of Truth (OpenAPI) の不整合を防ぎ、常に同期された状態を維持します。

### 設計方針 (規約) `{@codegen_pipeline:s-h066}`

* OpenAPI 変更時は必ず codegen を実行します。
* 生成物は常に最新状態であることを保証します。
* 手動更新は禁止します。

### 責務 `{@codegen_pipeline:s-h067}`

* codegen 実行タイミングを定義すること。
* 生成物の整合性を維持すること。

### 非責務 `{@codegen_pipeline:s-h068}`

* codegen ツールの選定
* SDK の設計
* OpenAPI の内容定義

### 再生成トリガー `{@codegen_pipeline:s-h069}`

| トリガー | 必須 |
| --- | --- |
| `schema/openapi.yaml` 変更 | 必須 |
| contracts 変更 | 必須 |
| 生成スクリプト変更 | 必須 |

### ローカル開発ルール `{@codegen_pipeline:s-h070}`

* 開発者は、schema 変更後に `scripts/generate/all` を実行します。
* 生成差分は、必ずコミットします。

### pre-commit チェック `{@codegen_pipeline:s-pre-commit}`

#### 方針 `{@codegen_pipeline:s-h072}`

* 生成物と schema の差分を検出します。
* 不整合がある場合は、警告を出します。

### CI 検証 `{@codegen_pipeline:s-ci-6}`

#### 方針 `{@codegen_pipeline:s-h074}`

* CI 上で codegen を再実行します。
* 差分が存在する場合は、ビルドを失敗させます。

```plaintext id="ci_rule"
if git diff --exit-code generated/; then
  pass
else
  fail
fi
```

### 禁止事項 `{@codegen_pipeline:s-h075}`

* generated ディレクトリを手動で編集しない。
* schema と生成物の不整合状態でマージしない。

---

## 生成 PHP DTO の品質・整形ポリシー `{@codegen_pipeline:s-php-dto}`

### 設計意図 (ゴール) `{@codegen_pipeline:s-h077}`

OpenAPI を Single Source of Truth として生成される PHP DTO について、生成物の品質保証、整形方針、lint 適用範囲を明確化し、code generation の再現性と保守性を維持します。

本プロジェクトでは、PHP DTO は、手書きドメインコードではなく、OpenAPI 契約から自動生成される生成成果物です。

そのため、通常のアプリケーションコードと同一の品質ルールを機械的に適用するのではなく、下記を優先して取り扱います。

* 再生成の可能性
* 決定論的ビルド
* diff の安定性
* ジェネレータの互換性

### 設計方針 (規約) `{@codegen_pipeline:s-h078}`

* 生成 PHP DTO は、生成された成果物として扱います。
* 生成 PHP DTO の手動編集は、禁止します。
* OpenAPI schema を、唯一の正とします。
* DTO 修正は、ジェネレータ設定またはスキーマ修正で行います。
* 生成 DTO に対する静的解析は、許可します。
* 生成 DTO に対するコーディングスタイル lint は、原則適用しません。
* 生成 DTO に対する後処理のフォーマットは、標準採用しません。
* lint 対象範囲は、手書きコードと生成コードを分離します。

### 設計原則 `{@codegen_pipeline:s-h079}`

* 生成されたコードは成果物であり、作成されたソースコードではない
* 修正すべきはスキーマまたはジェネレータであり、生成された出力ではない
* 見かけの一貫性よりも、決定論的な生成を優先する
* 静的解析は許容されるが、フォーマットの責任はジェネレータにある

### 責務 `{@codegen_pipeline:s-h080}`

* 生成された DTO のガバナンス
* コード生成の再現性を確保すること。
* lint 適用範囲を定義すること。
* 決定論的ビルドを保持すること。
* ジェネレータ所有権を明確化すること。
* CI 誤検知を低減すること。

### 非責務 `{@codegen_pipeline:s-h081}`

* OpenAPI スキーマの設計
* DTO セマンティックな正確性
* PHP ドメインアーキテクチャー
* SDK パッケージ化
* リリースプロセス
* CI ジョブのオーケストレーション

### 非対象 (Out of Scope) `{@codegen_pipeline:s-out-of-scope-2}`

* 手書き PHP コーディング標準
* TypeScript 生成成果物
* runtime 検証
* Zod 生成ポリシー
* フロントエンドのフォーマッターポリシー
* アダプタ用の WordPress コーディング標準

### 品質適用ポリシー: PHPStan `{@codegen_pipeline:s-phpstan}`

対象: `src/Contracts/DTO/Generated/`

適用: YES

理由:

* 型安全性
* ジェネレータ出力の破綻検知
* DTO 契約の一貫性

### 品質適用ポリシー: PHPCS `{@codegen_pipeline:s-phpcs}`

標準: NO

理由: 生成されたコードは、フォーマット所有権をジェネレータが持つため。

PHPCS を適用すると、下記が発生しやすい。

* フォーマットのズレ
* ジェネレータのアップグレードノイズ
* CI の不安定性
* 誤検知

### 品質適用ポリシー: PHPCBF / autofix `{@codegen_pipeline:s-phpcbf-autofix}`

理由: 後処理フォーマットにより、生成物の決定論性が低下するため。

標準: NO

### 品質適用ポリシー: 例外 `{@codegen_pipeline:s-h086}`

PHPCS を生成された DTO に適用する場合は、下記条件を満たすこと。

* ジェネレータの出力が、決定論的である
* フォーマット処理が決定論的である
* CI で再生成との差分検知が成立する
* コード生成パイプラインにフォーマット手順を正式組込みする

たとえば

```mermaid id="03cslr"
flowchart TD
  A["generate"] --> B["phpcbf"]
  B --> C["git diff --exit-code"]
```

この場合、PHPCS 適用範囲、fixer 設定、ジェネレータ互換性を本仕様で明記します。

### lint 対象分離: 手書きコード `{@codegen_pipeline:s-lint}`

対象:

```plaintext
src/Application/
src/Core/
src/Infrastructure/
src/Adapters/
```

適用:

* PHPStan
* PHPCS

### lint 対象分離: 生成コード `{@codegen_pipeline:s-lint-2}`

対象: `src/Contracts/DTO/Generated/`

適用:

* PHPStan
* コード生成の再現性

標準では PHPCS 除外。

### CI との関係 `{@codegen_pipeline:s-ci-7}`

CI 側は、本ポリシーに従います。

たとえば

* phpstan: 生成 DTO を含む
* phpcs: 生成 DTO を除外

`docs/engineering/ci.md` は、lint 実行方針を定義するが、生成成果物に関するポリシーの正は、本仕様とします。

### 将来拡張 `{@codegen_pipeline:s-h090}`

将来的に下記を検討可能です。

* 生成 DTO 専用のフォーマッター
* PSR-12標準化
* ジェネレータテンプレートのカスタマイズ
* 個別の生成 lint プロファイル

ただし、デフォルトポリシーは、変更しません。
