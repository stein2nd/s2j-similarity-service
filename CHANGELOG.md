# S2J Similarity Service - CHANGELOG

## unreleased

## 2.0.20 - 2026-12-21

### Added

* `.cursor/rules/japanese-locale.mdc`: Cursor エージェント向け日本語ロケールルール (中国語・簡体字語彙の混入防止。README、`docs/**`、CHANGELOG 等)
* `scripts/sync-package-lock-version.mjs` と npm `version:sync:lock` / `version:check:lock`: `package.json` の `version` を `package-lock.json` のルートバージョンに同期 (`--check` で差分のみ検証)
* `scripts/apply-heading-tags.py` と npm `docs:heading-tags`: `docs_mod/**`・`docs/**` の ATX 見出しに `{@<doc>:s…}` 形式のタグを付与 (`CHANGELOG.md` は対象外。コードブロック内、各ファイル先頭見出しも対象外)

### Changed

* **repo**: `.gitignore`: ローカル向け `*.code-workspace` を除外し、共有 `.cursor/rules/**` を追跡対象に含める
* **dev**: `@s2j/docs-linter` ^1.0.41、`package-lock.json`、`@openapitools/openapi-generator-cli` ^2.44.1、`openapi-typescript-codegen` ^0.32.0更新 (公開 API、`src/` 変更なし)
* **dev**: 開発用 Composer ロックを更新 (`phpunit/phpunit` 12.5.50、`phpstan/phpstan` 2.4.0、`justinrainbow/json-schema` 6.16.0、`symfony/yaml` v6.4.51、等)

## 2.0.19 - 2026-11-20

### Changed

* 開発用 npm 依存を更新 (`@openapitools/openapi-generator-cli` ^2.42.2、`@s2j/docs-linter` ^1.0.34)
* 開発用 Composer ロックを更新 (`phpunit/phpunit` 12.5.45、`phpstan/phpstan` 2.3.7、`johnpbloch/wordpress` 6.9.12、等)

## 2.0.18 - 2026-11-07

### Changed

* GitHub Actions の Runner を `ubuntu-24.04` に固定
* `actions/checkout` v5、`actions/setup-node` v5、`dorny/paths-filter` v4に更新 (Node v24ランタイム action 向け非推奨 Annotation 対策)

* CI の PHP 品質ゲート、WordPress 統合テストを PHP v8.3に統一 (matrix v8.3 / v8.4を廃止)
* GitHub Actions の Node 実行環境を v24に統一 (`ci.yml`、`docs-lint.yml`)

## 2.0.17 - 2026-11-05

### Changed

* 開発用 npm 依存を更新 (`@s2j/docs-linter` ^1.0.32)
* 開発用 Composer ロックを更新 (`phpunit/phpunit` 12.5.43、`phpstan/phpstan` 2.3.5、`symfony/yaml` v6.4.50、等)

## 2.0.16 - 2026-10-29

### Changed

* 開発用 npm 依存を更新 (`@openapitools/openapi-generator-cli` ^2.42.0、`@s2j/docs-linter` ^1.0.31)
* 開発用 Composer ロックを更新 (`phpunit/phpunit` 12.5.42、`phpstan/phpstan` 2.3.4、`johnpbloch/wordpress` 6.9.11、`symfony/yaml` v6.4.49、等)

## 2.0.15 - 2026-10-24

### Breaking Changes

* 対応 PHP の下限を v8.3に更新 (`composer.json`、`README.md`)。[WordPress 必須要件](https://ja.wordpress.org/about/requirements/) の推奨に合わせた。

### Changed

* 開発用 `phpunit/phpunit` を ^12.0に変更 (PHPUnit v13系は PHP v8.4以上必須のため、対応 PHP v8.3下限と CI matrix v8.3で `composer install` できるようにする)

* `phpstan.neon` の `phpVersion` を `80300` に更新
* CI の PHP 品質ゲート、WordPress 統合テストを PHP v8.3 / v8.4の matrix で実行
* `package-lock.json` の package version を v2.0.15にそろえる

## 2.0.14 - 2026-10-16

### Changed

* 対応 PHP の下限を v8.1に更新 (`composer.json`、`README.md`)。`readonly` 利用と PHPStan v2.3系の解析前提に合わせる
* `phpstan.neon` に `phpVersion: 80100` を明示
* バージョン表記を `package.json` のみに集約 (`composer.json` の `version` を削除、`scripts/package/php-archive.zsh` は `package.json` を参照)
* `package-lock.json` の package version を v2.0.14にそろえる

## 2.0.13 - 2026-10-15

### Changed

* 開発用 npm 依存を更新 (`@s2j/docs-linter` ^1.0.29)
* 開発用 Composer ロックを更新 (`phpunit/phpunit` 13.4.2、`phpstan/phpstan` 2.3.1、`johnpbloch/wordpress` 6.9.10、`symfony/yaml` v6.4.48、等)
* `.textlintrc.json` の allowlist に GitHub issue アンカー (`#status-...`) を追加
* `package-lock.json` の package version を v2.0.13にそろえる
* `composer.json` の `version` を `package.json` に合わせて v2.0.13に更新

## 2.0.12 - 2026-10-10

### Changed

* 仕様ドキュメント (`docs/engineering/ci.md`、`docs/interfaces/rest_api_spec.md`、`docs_old/embedding_api_spec.md`) の表記を整備 (`ステータスコード` → `ステータス・コード`)
* 仕様ドキュメント (`docs/**`) の表記を整備 (助詞 `へ` → `に`、`sdk_spec.md` の plaintext ブロックを箇条書きへ、など)
* `package-lock.json` の package version を v2.0.12にそろえる
* `composer.json` の `version` を `package.json` に合わせて v2.0.12に更新

## 2.0.11 - 2026-10-08

### Changed

* 仕様ドキュメント (`README.md`、`docs/**`、`docs_old/**`) の文体を整備 (箇条書き文末の「します」を「する」へ、`runtime` → `ランタイム`、`validation` → `検証`、`integration test` → `結合テスト`、`次` → `下記`、など)
* `package-lock.json` の package version を v2.0.11にそろえる
* `composer.json` の `version` を `package.json` に合わせて v2.0.11に更新

## 2.0.10 - 2026-10-05

### Changed

* 仕様ドキュメント (`README.md`、`docs/**`、`docs_old/**`) の表記を整備 (`以下` → `下記`、テーブル区切りの統一、`プロバイダー` → `プロバイダ`、`位置づけ` → `位置付け`、など)
* `package-lock.json` の package version を v2.0.10にそろえる
* `composer.json` の `version` を `package.json` に合わせて v2.0.10に更新

## 2.0.9 - 2026-10-04

### Changed

* 開発用 npm 依存を更新 (`@s2j/docs-linter` ^1.0.27)
* `package-lock.json` の package version を v2.0.9にそろえる
* VS Code の workspace 設定で JSON schema のダウンロードを有効化 (`json.schemaDownload.enable`)
* 推移的依存 `basic-ftp` の脆弱性 (GHSA-c475-qrg2-pj4r) は上流対応待ち。`get-uri` が修正版 `basic-ftp@6.2.1` を取り込むまで、`@openapitools/openapi-generator-cli` 経由で残る
* `composer.json` の `version` を `package.json` に合わせて v2.0.9に更新

## 2.0.8 - 2026-10-02

### Changed

* 開発用 npm 依存を更新 (`@s2j/docs-linter` ^1.0.26)
* 開発用 Composer ロックを更新 (`phpunit/phpunit` 13.4.0、`phpunit/php-code-coverage` 14.4.0、`symfony/yaml` v6.4.47、等)
* `composer.json` の `version` を `package.json` に合わせて v2.0.8に更新

## 2.0.7 - 2026-09-26

### Changed

* 開発用 npm 依存を更新 (`@s2j/docs-linter` ^1.0.25)
* 開発用 Composer ロックを更新 (`phpunit/phpunit` 13.3.5、`phpstan/phpstan` 2.2.16、`johnpbloch/wordpress` 6.9.9、等)
* `composer.json` の `version` を `package.json` に合わせて v2.0.7に更新

## 2.0.6 - 2026-09-09

### Changed

* 開発用 npm 依存を更新 (`@s2j/docs-linter` ^1.0.24)
* 推移的依存 `js-yaml` の脆弱性 (CVE-2026-84375) を `npm audit fix` で解消

## 2.0.5 - 2026-08-31

### Changed

* 開発用 npm 依存を更新 (`@openapitools/openapi-generator-cli` ^2.41.0、`@s2j/docs-linter` ^1.0.23)

## 2.0.4 - 2026-08-12

### Changed

* 仕様ドキュメント (`docs/**`) の Markdown 表記を整備 (テーブル区切りの統一、リスト表記の整理、英語の設計原則ブロックの日本語化)
* 文言の微修正 (`drift` → `逸脱`、重複表現の解消、`docs_old` の誤字修正など)

## 2.0.3 - 2026-08-11

### Changed

* `@s2j/similarity-client` で TypeScript v7 (`tsc` via `@typescript/native`) と `@typescript/typescript6` を公式 side-by-side 構成で併用 (`typescript-eslint` 等の API 互換用)
* `@s2j/similarity-client` の `vitest` を ^4.1.10に更新
* ルート `allowScripts` をパッケージ名指定に整理し、`@openapitools/openapi-generator-cli` を追加 (`esbuild` / `@s2j/docs-linter` のバージョン固定を解除)

## 2.0.2 - 2026-08-08

### Added

* npm v12以降で `esbuild` と `@s2j/docs-linter` の postinstall が実行できるよう、ルート `package.json` に `allowScripts` を追加

### Changed

* 開発用 npm 依存を更新 (`@openapitools/openapi-generator-cli` ^2.40.1、`@s2j/docs-linter` ^1.0.22)
* 推移的依存 `js-yaml` の脆弱性 (CVE-2026-59870) を `npm audit fix` で解消

## 2.0.1 - 2026-07-23

### Added

* npm v12以降で `@s2j/docs-linter` の推移的 Git 依存を取得できるよう、ルート `.npmrc` に `allow-git=all` を追加 (`EALLOWGIT` 回避)

### Changed

* 開発用 npm 依存を更新 (`@openapitools/openapi-generator-cli` ^2.40.0、`@s2j/docs-linter` ^1.0.21、`openapi-typescript-codegen` ^0.31.0)

## 2.0.0 - 2026-06-11

### Breaking Changes

* ライセンスを GPL-2.0-or-later から GPL-3.0-or-later に変更 (`LICENSE`、`package.json`、`composer.json`、OpenAPI 定義、README 等)

### Added

* TypeScript SDK `@s2j/similarity-client` (ApiClient、HttpClient、Timeout、Retry、エラー union)
* OpenAPI を Single Source of Truth とした codegen パイプライン (TypeScript types、Zod、PHP DTO)
* OpenAPI レスポンスの JSON Schema 機械検証を CI に追加
* Markdown 品質ゲート (S2J Docs Linter) と `docs-lint.yml` ワークフロー
* Composer 配布 tarball 生成 (`composer run dist:php` → `artifacts/s2j-similarity-service-{version}.tar.gz`)

### Changed

* CI 品質ゲートの段階的拡張 (PHPCS を生成 DTO へ適用等)
* S2J Docs Linter の運用を npm モジュール経由に切り替え
* 開発用 npm 依存 (`@openapitools/openapi-generator-cli`、`@s2j/docs-linter` 等) を更新
* README、使用方法ドキュメントの命名、例コードを整合
* `.gitattributes` の `export-ignore` と `composer.json` の `archive.exclude` で PHP 配布物から開発専用ファイルを除外
* `composer.json` に `version` を追加 (Packagist、artifact リポジトリ向け)

## 1.0.1

* 初回リリース相当の安定版
