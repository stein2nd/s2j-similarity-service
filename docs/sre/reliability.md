<!-- 
 SLO / self-healing / chaos
 -->

# S2J Similarity Service - 信頼性

## 概要 `{@reliability:s-h001}`

本仕様は、SLO (Service Level Objective)、自動復旧、カオスエンジニアリングによる、信頼性設計を定義します。

## 設計意図、設計方針、非対象 `{@reliability:s-h002}`

### 設計意図 (ゴール) `{@reliability:s-h003}`

* 高可用性を実現します。
* 障害耐性を向上します。
* 継続的に改善します。

### 設計方針 (規約) `{@reliability:s-h004}`

* SLO を定義し測定します。
* 自動復旧を導入します。
* 定期的に障害検証します。

### 責務 `{@reliability:s-h005}`

* SLO を定義することと測定すること。
* 自動復旧 (Self-healing) を設計すること。
* カオスエンジニアリングにより、検証すること。

### 非責務 `{@reliability:s-h006}`

* スケーリング戦略
* コスト最適化
* インフラストラクチャ構成

### 非対象 (Out of Scope) `{@reliability:s-out-of-scope}`

* スケーリング
* インフラストラクチャ設計
* コスト管理

## SLO 設計 (より精密な品質管理) `{@reliability:s-slo}`

本プロジェクトでは、サービス品質を定量的に管理するために SLO (Service Level Objective) を定義し、継続的に測定・改善します。

### 設計意図 (ゴール) `{@reliability:s-h009}`

* SLA を実現するための内部指標を定義します。
* 品質を数値で管理します。
* 改善サイクルを回します。

### 設計方針 (規約) `{@reliability:s-h010}`

* SLI → SLO → Error Budget の構造を採用します。
* SLO は、現実的かつ測定可能な値にします。
* Error Budget を意思決定に利用します。

### 責務 `{@reliability:s-h011}`

* 品質目標を定義すること。
* 継続的に測定すること。

### 非責務 `{@reliability:s-h012}`

* SLA の契約
* ビジネス判断

### 運用 `{@reliability:s-h013}`

* SLO 違反時 → リリース制限
* Error Budget 消費 → 改善優先

### 用語 `{@reliability:s-h014}`

| 用語 | 内容 |
| --- | --- |
| SLI | 指標 (例: 成功率) |
| SLO | 目標 (例: 99.9%) |
| SLA | 外部契約 |

### 主要 SLI `{@reliability:s-sli}`

| 指標 | 内容 |
| --- | --- |
| availability | 可用性 |
| latency | 応答時間 |
| error_rate | エラー率 |

### SLO 例 `{@reliability:s-slo-2}`

```plaintext id="slo_example"
availability ≥ 99.9%
latency p95 ≤ 200ms
error_rate ≤ 1%
```

### Error Budget `{@reliability:s-error-budget}`

```plaintext id="error_budget"
許容エラー = 0.1%
```

### 利点 `{@reliability:s-h018}`

* 品質を可視化できること。
* 客観的に判断できること。
* 継続的に改善できること。

### 注意点 `{@reliability:s-h019}`

* 「測定の難しさ」から、過剰な目標設定に陥る可能性があります。

## 自動復旧 (Self-healing) `{@reliability:s-self-healing}`

本プロジェクトでは、障害発生時に自動的に回復するしくみ (Self-healing) を導入します。

### 設計意図 (ゴール) `{@reliability:s-h021}`

* 障害対応を自動化します。
* ダウンタイムを最小化します。
* 運用負荷を削減します。

### 設計方針 (規約) `{@reliability:s-h022}`

* 「検知→対応→回復」を自動化します。
* 小さな障害は、自動復旧します。
* 重大障害は、人間にエスカレーションします。

### 責務 `{@reliability:s-h023}`

* 自動的な回復処理であること。
* 障害対応を簡素化すること。

### 非責務 `{@reliability:s-h024}`

* 根本原因の解決
* 手動運用の完全排除

### パターン `{@reliability:s-h025}`

| パターン | 内容 |
| --- | --- |
| Retry | 再試行 |
| Circuit Breaker | 障害遮断 |
| Fallback | 代替処理 |
| Restart | プロセス再起動 |

### フロー `{@reliability:s-h026}`

```mermaid id="self_healing_flow"
flowchart TD
  A["障害検知"] --> B["自動対応"]
  B --> C["復旧確認"]
  C --> D["ログ記録"]
```

### 実装例 `{@reliability:s-h027}`

* API retry
* Worker 再起動
* キャッシュ fallback

### 利点 `{@reliability:s-h028}`

* 可用性を高いものにできること。
* MTTR を短縮できること。
* 運用効率を向上できること。

### 注意点 `{@reliability:s-h029}`

* 誤復旧にならない様、注意してください。
* 無限ループに陥らない様、注意してください。

## カオスエンジニアリング `{@reliability:s-h030}`

本プロジェクトでは、意図的に障害を発生させることで、システムの耐障害性を検証・改善します。

### 設計意図 (ゴール) `{@reliability:s-h031}`

* 障害耐性を検証します。
* 未知の問題を発見します。
* 信頼性を向上します。

### 設計方針 (規約) `{@reliability:s-h032}`

* 本番環境に近い条件で、実施します。
* 小さく始めて、徐々に拡大します。
* 影響範囲を制御します。

### 責務 `{@reliability:s-h033}`

* 耐障害性を検証すること。
* 改善サイクル

### 非責務 `{@reliability:s-h034}`

* 障害発生そのもの
* SLA の保証

### 実験例 `{@reliability:s-h035}`

| 内容 | 目的 |
| --- | --- |
| API 停止 | フェイルオーバー確認 |
| レイテンシ増加 | タイムアウト検証 |
| エラー注入 | Retry 確認 |

### フロー `{@reliability:s-h036}`

```mermaid id="chaos_flow"
flowchart TD
  A["仮説"] --> B["実験"]
  B --> C["観測"]
  C --> D["改善"]
```

### ツール例 `{@reliability:s-h037}`

| ツール | 用途 |
| --- | --- |
| Chaos Monkey | 障害注入 |
| Gremlin | 実験管理 |

### 利点 `{@reliability:s-h038}`

* 信頼性を向上できること。
* 障害対応力を強化できること。
* 想定外の検出を期待できること。

### 注意点 `{@reliability:s-h039}`

* 本番に影響しない様、「実施タイミング」に注意してください。
