<!-- 
observability
 -->

# S2J Similarity Service - システム可視化

## 概要 `{@observability:s-h001}`

本仕様は、メトリクス・ログ・トレースによるシステム可視化を定義します。

## 設計意図、設計方針、非対象 `{@observability:s-h002}`

### 設計意図 (ゴール) `{@observability:s-h003}`

* システム状態の可視化します。
* 問題を早期検知します。
* コスト最適化の基盤を構築します。

### 設計方針 (規約) `{@observability:s-h004}`

* Metrics、Logs、Traces を統合します。
* tenant 単位で可視化します。
* correlation_id により追跡します。

### 責務 `{@observability:s-h005}`

* Metrics、Logs、Traces を定義すること。
* システム可視化を設計すること。
* コスト計測基盤を提供すること。

### 非責務 `{@observability:s-h006}`

* 障害復旧
* スケーリング
* SLA 定義

### 非対象 (Out of Scope) `{@observability:s-out-of-scope}`

* 自動復旧
* スケーリング
* ビジネス分析

## メトリクス (Observability) `{@observability:s-observability}`

本プロジェクトでは、システムの状態を可視化するために、メトリクス、ログ、トレースを統合した Observability を実装します。

### 設計意図 (ゴール) `{@observability:s-h009}`

* システムの健全性を把握します。
* 問題を早期検知し、原因特定します。
* SLA 達成状況を可視化します。

### 設計方針 (規約) `{@observability:s-h010}`

* Metrics、Logs、Traces の「トリニティ」で収集します。
* tenant 単位で可視化を可能にします。
* すべての主要処理に計測を埋め込みます。

### 責務 `{@observability:s-h011}`

* システム状態を可視化すること。
* 計測データを提供すること。

### 非責務 `{@observability:s-h012}`

* 分析結果の判断
* ビジネス意思決定

### 技術例 `{@observability:s-h013}`

| ツール | 用途 |
| --- | --- |
| Prometheus | メトリクス |
| Grafana | 可視化 |
| OpenTelemetry | トレース |

### メトリクス分類 `{@observability:s-h014}`

| 種別 | 内容 |
| --- | --- |
| RED | Rate / Errors / Duration |
| USE | Utilization / Saturation / Errors |

### ログ `{@observability:s-h015}`

* 構造化ログ (JSON)
* correlation_id による追跡

### トレース `{@observability:s-h016}`

* 分散トレーシング (OpenTelemetry)
* API → 外部 API → DB の流れを追跡

### 主な指標 `{@observability:s-h017}`

| 指標 | 内容 |
| --- | --- |
| request_count | リクエスト数 |
| error_rate | エラー率 |
| latency | 応答時間 |
| throughput | スループット |

### 利点 `{@observability:s-h018}`

* 可視化による安心感に接続できること。
* 障害対応を高速化できること。
* パフォーマンスを改善できること。

### 注意点 `{@observability:s-h019}`

* 計測コストに注意してください。
* データ量の増加に注意してください。

## アラート設計 (Alerting) `{@observability:s-alerting}`

本プロジェクトでは、異常状態を自動検知し通知するアラート機構を設計します。

### 設計意図 (ゴール) `{@observability:s-h021}`

* 障害を即時検知します。
* SLA 違反を防止します。
* 運用負荷を軽減します。

### 設計方針 (規約) `{@observability:s-h022}`

* メトリクスベースで、アラートを発火します。
* ノイズを最小化します (過剰通知の防止)。
* 優先度 (Severity) を定義します。

### 責務 `{@observability:s-h023}`

* 異常を検知すること。
* 通知すること。

### 非責務 `{@observability:s-h024}`

* 問題解決
* 自動復旧 (別設計)

### アラート分類 `{@observability:s-h025}`

| レベル | 内容 |
| --- | --- |
| Critical | 即時対応が必要 |
| Warning | 注意 |
| Info | 参考 |

### 例 `{@observability:s-h026}`

```plaintext id="alert_example"
error_rate > 5% → Critical
latency > 500ms → Warning
```

### 抑制戦略 `{@observability:s-h027}`

* デバウンス (一定時間の継続)
* グルーピング

### 通知手段 `{@observability:s-h028}`

* Slack
* Email
* PagerDuty

### フロー `{@observability:s-h029}`

```mermaid id="alert_flow"
flowchart TD
  A["メトリクス収集"] --> B["閾値判定"]
  B --> C["アラート発火"]
  C --> D["通知"]
```

### 利点 `{@observability:s-h030}`

* 迅速な対応が期待できること。
* SLA を維持できること。
* 運用効率を向上できること。

### 注意点 `{@observability:s-h031}`

* 「アラート疲れ」を招かない様、閾値を調整してください。

## ログ / トレースの注入ポイント `{@observability:s-h032}`

### 設計意図 (ゴール) `{@observability:s-h033}`

システム全体の挙動を追跡可能にし、障害解析および性能分析を容易にします。

### 設計方針 (規約) `{@observability:s-h034}`

* 主要な処理境界で、ログおよびトレースを発行します。
* `correlation_id` により、一連の処理を追跡可能とします。
* ログとトレースの責務を分離します。

### 責務 `{@observability:s-h035}`

* ログ / トレースの発火ポイントを定義すること。
* 可観測性を標準化すること。

### 非責務 `{@observability:s-h036}`

* ログ基盤 (Datadog / CloudWatch 等)
* UI 表示
* ビジネス分析

### 注入ポイント `{@observability:s-h037}`

#### 1. ApiClient 入口 `{@observability:s1}`

```plaintext id="obs_apiclient"
* リクエスト開始
* リクエストパラメータ (安全な範囲)
* request_id 発行
```

#### 2. Embedding 呼び出し `{@observability:s2}`

```plaintext id="obs_embedding"
* provider 名
* モデル名
* レイテンシ
* 成功 / 失敗
```

#### 3. 類似度計算 `{@observability:s3}`

```plaintext id="obs_similarity"
* 入力サイズ (N)
* 処理時間
* エラー有無
```

### トレース構造 `{@observability:s-h041}`

```plaintext id="obs_trace"
ApiClient span
  ├── Embedding span
  └── Similarity span
```

### ログ項目 `{@observability:s-h042}`

| 項目 | 説明 |
| --- | --- |
| request_id | トレース識別子 |
| operation | 実行処理 |
| duration_ms | 処理時間 |
| status | success / error |

### セキュリティ制約 `{@observability:s-h043}`

* 入力テキストは、ログ出力しません。
* API キーは、記録しません。

## ログレベル `{@observability:s-h044}`

### 設計方針 (規約) `{@observability:s-h045}`

| レベル | 内容 |
| --- | --- |
| info | 正常処理 |
| warn | リトライ |
| error | 失敗 |

### 注意 `{@observability:s-h046}`

debug ログは、デフォルト無効とします。

## キャッシュとコスト最適化 `{@observability:s-h047}`

### 設計意図 (ゴール) `{@observability:s-h048}`

外部 API コストを削減します。

### 設計方針 (規約) `{@observability:s-h049}`

* 高頻度入力は、キャッシュします。
* キャッシュ効果を、メトリクスで監視します。

### 指標 `{@observability:s-h050}`

* cache hit rate
* API call 削減率
* コスト削減額

## コスト最適化 (FinOps) `{@observability:s-finops}`

本プロジェクトでは、クラウドおよび外部 API コストを最適化するための FinOps 戦略を導入します。

### 設計意図 (ゴール) `{@observability:s-h052}`

* コストを可視化します。
* 無駄な支出を削減します。
* 利益率を最大化します。

### 設計方針 (規約) `{@observability:s-h053}`

* 使用量を常に計測します。
* tenant 単位でコストを追跡します。
* 自動最適化を導入します。

### 責務 `{@observability:s-h054}`

* コストを管理すること。
* 最適化施策

### 非責務 `{@observability:s-h055}`

* 価格戦略
* ビジネス判断

### 可視化 `{@observability:s-h056}`

* コストダッシュボード
* tenant 別利用量

### コスト対象 `{@observability:s-h057}`

| 対象 | 内容 |
| --- | --- |
| 外部 API | Embedding API |
| インフラストラクチャ | DB / compute |
| ストレージ | ログ / データ |

### 最適化手法 `{@observability:s-h058}`

* キャッシュ (embedding 結果)
* バッチ処理
* レート制御
* モデル選択 (コスト差)

### フロー `{@observability:s-h059}`

```mermaid id="finops_flow"
flowchart TD
  A["利用計測"] --> B["コスト算出"]
  B --> C["分析"]
  C --> D["最適化"]
```

### 利点 `{@observability:s-h060}`

* コストを削減できること。
* 収益を最大化できること。
* 運用を持続可能にできること。

### 注意点 `{@observability:s-h061}`

* 過度な最適化による、品質低下に注意してください。
* 可視化不足に注意してください。
