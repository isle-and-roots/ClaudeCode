# Datadog LLM Observability 徹底ガイド

> 最終更新: 2026-02-23
> 調査時点の情報に基づく。最新の料金・機能は [公式サイト](https://www.datadoghq.com/product/llm-observability/) を参照のこと。

---

## 目次

1. [概要](#概要)
2. [主要機能](#主要機能)
3. [料金体系](#料金体系)
4. [ユースケース・導入事例](#ユースケース導入事例)
5. [メリット](#メリット)
6. [デメリット・注意点](#デメリット注意点)
7. [評判・第三者評価](#評判第三者評価)
8. [競合比較](#競合比較)
9. [導入判断フローチャート](#導入判断フローチャート)
10. [参考リンク](#参考リンク)

---

## 概要

Datadog LLM Observability は、LLM を活用したアプリケーション（チャットボット、AIエージェント、RAG パイプラインなど）の**監視・トラブルシューティング・品質評価・セキュリティ保護**を提供するプラットフォーム。

Datadog の既存 APM/インフラ監視基盤と統合され、LLM 呼び出しの各ステップにおける入出力、レイテンシ、トークン使用量、エラーをエンドツーエンドでトレースする。

- **GA（一般提供）**: 2024年後半
- **対応 SDK**: Python, Node.js（その他はAPI経由）
- **自動計装対応**: OpenAI, LangChain, AWS Bedrock, Anthropic
- **US-FED サイトでは利用不可**

---

## 主要機能

### トレーシング・可視化
| 機能 | 説明 |
|------|------|
| エンドツーエンド トレース | LLM チェーン全体のスパンを自動計装・可視化 |
| APM 統合 | LLM トレースとインフラ/APM メトリクスの横断的な相関分析 |
| クラスタ可視化 | プロンプト・レスポンスのクラスタリングによるドリフト検知 |
| コスト可視化 | プロバイダ公開料金とトークン数に基づくLLM利用コスト自動算出 |

### 品質評価
| 機能 | 説明 |
|------|------|
| 組み込み評価 | Failure to answer, Topic relevancy, Toxicity, Negative sentiment |
| カスタム評価 | 独自の KPI に基づくカスタム評価フレームワーク |
| LLM Experiments | 本番トレースからデータセットを作成し、プロンプト/モデル/パラメータ変更を事前テスト |
| Playground | トレースのデバッグとプロンプト改善の対話的ツール |

### セキュリティ
| 機能 | 説明 |
|------|------|
| プロンプトインジェクション検知 | 自動フラグ機能 |
| Sensitive Data Scanner | LLM 入出力の PII スキャン・リダクション（10K リクエストにつき 1GB 割当） |
| データリーク防止 | 組み込みスキャナによる漏洩防止 |

### エージェント監視（2025年6月追加）
| 機能 | 説明 |
|------|------|
| AI Agent Monitoring | エージェントワークフロー全体の可視化 |
| AI Agents Console | カスタム・サードパーティエージェントの一元管理 |
| Amazon Bedrock Agents 対応 | Bedrock Agents / Strands Agents Framework のモニタリング |

---

## 料金体系

### 基本料金

| 項目 | 金額 |
|------|------|
| 単価（年払い） | **$8 / 月 / 10,000 LLM リクエスト** |
| 1スパンあたり | **$0.0008**（= $0.80 / 1,000 スパン） |
| 最低コミットメント | **100,000 LLM リクエスト / 月** |
| 月額最低料金 | **$80 / 月**（年払い時） |

### 料金シミュレーション

| 月間LLMリクエスト数 | 年払い月額 | 年間合計 |
|---------------------|-----------|----------|
| 100,000（最低） | $80 | $960 |
| 500,000 | $400 | $4,800 |
| 1,000,000 | $800 | $9,600 |
| 5,000,000 | $4,000 | $48,000 |
| 10,000,000 | $8,000 | $96,000 |

### 参考: 標準 APM スパンとの比較

| 種別 | 100万スパンあたりの料金 |
|------|------------------------|
| LLM Observability スパン | **$800** |
| 標準 APM Indexed Span | **$1.70** |
| 倍率 | **約470倍** |

### 料金に関する重要な注意事項

1. **自動アクティベーション問題**: LLM スパン属性が検出されると、LLM Observability が**自動的に有効化**される場合がある。あるケースでは 232 LLM スパンで $120/日（月額 $3,600）が発生
2. **Sensitive Data Scanner 込み**: 別途購入不要。10K LLM リクエストにつき 1GB の SDS 割当が含まれる
3. **単独利用可能**: 他の Datadog 製品を購入せずに LLM Observability だけ利用可能
4. **ハイウォーターマーク課金**: Datadog 全般の課金方式として、月間のピーク使用量に基づく課金モデルが適用される可能性がある
5. **エンタープライズ割引**: 大規模利用の場合は営業への問い合わせで個別見積もりが可能

### データ保持期間

| データ種別 | 保持期間 |
|-----------|---------|
| トレース | 15日間（デフォルト） |
| メトリクス | 15ヶ月間 |
| 実験結果 | 90日間 |
| データセット | 3年間（バージョン管理） |

---

## ユースケース・導入事例

### 主要ユースケース

#### 1. AIエージェント / Agentic AI の監視
- エージェントワークフロー全体のエンドツーエンドトレーシング
- Tool 呼び出し、中間ステップ、最終出力の可視化
- 障害時の切り分け（プロンプト品質 / モデル挙動 / インフラ問題の特定）

#### 2. RAG パイプラインの最適化
- 検索→拡張→生成の各ステップをトレース
- レイテンシボトルネックの特定
- LlamaIndex / RAGAS との統合による評価

#### 3. プロンプトエンジニアリングと実験
- LLM Experiments による A/B テスト的なプロンプト比較
- Playground でのインタラクティブなデバッグ
- 本番デプロイ前のリグレッション検知

#### 4. セキュリティ・コンプライアンス
- プロンプトインジェクション攻撃の検知・防止
- PII（個人情報）の自動検出・マスキング
- コンプライアンス要件への対応

#### 5. コスト管理
- モデル別・プロバイダ別の LLM 利用コスト可視化
- 高コストな呼び出しパターンの特定
- トークン使用量の最適化

### 導入事例

#### Datadog 社内 Graphing AI チーム
- ウィジェット生成エージェントとダッシュボード生成エージェントを LLM Observability で計装
- コードプッシュ毎に自動で評価パイプラインを実行
- デプロイ時のシリアライゼーションバグを **数分以内** に特定・リバート
- プログラマティック評価と LLM-as-a-judge 評価の両方を自動収集

#### WHOOP
> "Datadog's LLM Observability allows our engineering teams to evaluate performance of model changes, monitor production performance and increase quality of Coach interactions."
> — WHOOP Senior Director of Software

#### パートナー: Mistral AI
> "As we equip these agents with more tools, comprehensive observability is essential to confidently transition use cases into production."
> — Timothée Lacroix, Mistral AI Co-founder & CTO

---

## メリット

### 1. 統一プラットフォーム
- APM、インフラ監視、ログ、LLM 監視が **同一 UI** で完結
- LLM の高レイテンシとホストの CPU スパイクを同一画面で相関分析可能
- 監視ツールの分散を回避

### 2. 導入の容易さ
- 自動計装により **コード変更なし** で OpenAI / LangChain / Bedrock / Anthropic をトレース
- 既存の Datadog Agent インフラを活用可能

### 3. エンタープライズ向け機能
- Sensitive Data Scanner によるネイティブ PII 保護
- Forrester Wave AIOps Platforms Q2 2025 でリーダーに選出
- SOC 2, HIPAA 等のコンプライアンス対応

### 4. 積極的な機能拡張
- 2025年6月: AI Agent Monitoring, LLM Experiments, AI Agents Console 追加
- OpenAI Agents SDK, Amazon Bedrock Agents 対応
- 継続的な新機能追加

---

## デメリット・注意点

### 1. 料金の予測困難性（最大の懸念）
- 多次元課金（APM ホスト、インフラ、カスタムメトリクス、インデックススパン、LLM、ログ）
- ハイウォーターマーク課金モデル
- LLM スパンの自動アクティベーションによる意図しない課金リスク
- **標準 APM スパンの約 470 倍** のコスト

### 2. LLM 特化ツールに比べた深度不足
- プロンプト管理やサイドバイサイド LLM 評価は LangSmith や Phoenix に劣る
- 100% データキャプチャは高コスト
- AI/ML 特有のオブザーバビリティニーズへの対応はまだ発展途上

### 3. 設定の複雑さ・学習コスト
- LLM 計装の設定にはワークロードと実装の深い理解が必要
- データエンジニアとオペレーションスタッフの緊密な連携が推奨
- ダッシュボードカスタマイズの制限

### 4. SDK 対応言語の制限
- 公式 SDK は **Python と Node.js のみ**
- その他の言語は API 経由（手動計装が必要）

### 5. 機能の成熟度
- GA 化前の機能がリリースされることがある
- 「製品名の変更やナビゲーション更新が多い」という声
- 「100% のバグ・ユーザビリティ検証前に GA にすることがある」

### 6. データ保持期間の制約
- トレース 15日間はログ分析には短い場合がある
- 長期間の傾向分析には追加コスト・工夫が必要

---

## 評判・第三者評価

### ThoughtWorks Technology Radar
- LLM Observability を **Technology Radar に掲載**
- 各プロンプト、ツール呼び出し、中間ステップをスパン/トレースにマッピングし、レイテンシ・トークン使用量・エラー・品質メトリクスを追跡する点を評価
- **注意書き**: 「enterprises should try this technology on a project that can handle the risk（リスクを許容できるプロジェクトで試すべき）」

### Forrester Wave
- **AIOps Platforms Q2 2025 でリーダーに選出**

### G2 レビュー
- Datadog 全体: **4.4 / 5.0**
- 高評価: 強力な機能と統合性
- 低評価: 急な学習曲線、複雑な課金体系

### Capterra レビューの声
- 肯定: 「1-stop shop for all monitoring needs（監視ニーズの一元化）」
- 否定: 「breadth at expense of depth（広さは深さの犠牲の上に成り立つ）」
- 否定: 「billing can sometimes be difficult to understand（課金が理解しにくい）」

### コミュニティの声（Reddit等）
- r/sysadmin: 「How on earth do people deal with Datadog's billing practices?（Datadog の課金方式にどう対処すればよいのか）」
- コスト増加と予期しない請求（ビルショック）に関する不満が散見

---

## 競合比較

| ツール | 種別 | LLM特化度 | 料金 | 最適な対象 |
|--------|------|-----------|------|-----------|
| **Datadog LLM Obs** | 統合プラットフォーム | 中 | $80〜/月（最低） | 既存Datadogユーザー、エンタープライズ |
| **LangSmith** | LLM 特化 | 高 | フリーティアあり | LangChain ヘビーユーザー |
| **Langfuse** | OSS / LLM 特化 | 高 | 無料（セルフホスト）/ クラウド有料 | コスト重視、OSS 志向 |
| **Arize Phoenix** | OSS / LLM 特化 | 高 | 無料 | RAG デバッグ、ローカル実行 |
| **Helicone** | ゲートウェイ型 | 中〜高 | フリーティアあり | 最速導入、コード変更最小 |
| **Traceloop (OpenLLMetry)** | OTel ネイティブ | 中 | 無料（OSS） | 既存 APM ツールとの統合 |
| **Portkey** | AI ゲートウェイ | 中〜高 | フリーティアあり | マルチプロバイダ管理、キャッシュ |

### 選定ガイドライン

- **既に Datadog を利用中** → LLM Observability を追加（統合メリット大）
- **New Relic を利用中** → New Relic AI Monitoring を検討
- **W&B を利用中** → Weave を検討
- **OSS / コスト重視** → Langfuse（セルフホスト）または Arize Phoenix
- **LangChain 中心** → LangSmith
- **最速導入** → Helicone（URL 変更のみ）
- **既存 OTel 基盤あり** → Traceloop / OpenLLMetry

---

## 導入判断フローチャート

```
既に Datadog を利用している？
├── YES → LLM Observability を追加（統合メリットが最大）
│         ├── 月間 LLM リクエスト 100K 以上？
│         │   ├── YES → コスト見積もりを行い、営業に相談
│         │   └── NO  → 最低 $80/月のコミットメントを許容できるか検討
│         └── SDK 対応言語（Python/Node.js）を使用？
│             ├── YES → 自動計装で即導入可能
│             └── NO  → API 経由の手動計装が必要、工数を考慮
│
└── NO → LLM 監視が主目的？
          ├── YES → LLM 特化ツールを検討
          │         ├── OSS 志向 → Langfuse / Phoenix
          │         ├── LangChain 中心 → LangSmith
          │         └── 最速導入 → Helicone
          └── NO → フルスタック監視 + LLM が必要
                    ├── 予算潤沢 → Datadog を新規導入
                    └── コスト重視 → SigNoz / OpenObserve + Langfuse の組合せ
```

---

## 参考リンク

### 公式
- [Datadog LLM Observability 製品ページ](https://www.datadoghq.com/product/llm-observability/)
- [Datadog LLM Observability ドキュメント](https://docs.datadoghq.com/llm_observability/)
- [Datadog 料金ページ](https://www.datadoghq.com/pricing/)
- [LLM Observability コスト監視](https://docs.datadoghq.com/llm_observability/monitoring/cost/)
- [LLM Observability 用語集](https://docs.datadoghq.com/llm_observability/terms/)
- [GitHub: DataDog/llm-observability（サンプルコード）](https://github.com/DataDog/llm-observability)

### 公式ブログ
- [LLM Observability でLLMアプリを監視・改善・保護](https://www.datadoghq.com/blog/datadog-llm-observability/)
- [LLM チェーンの詳細トレーシング](https://www.datadoghq.com/blog/llm-observability-chain-tracing/)
- [LLM Experiments の作成と監視](https://www.datadoghq.com/blog/llm-experiments/)
- [OpenAI エージェントの監視](https://www.datadoghq.com/blog/openai-agents-llm-observability/)
- [Datadog 社内での LLM Observability 活用](https://www.datadoghq.com/blog/llm-observability-at-datadog-dashboards/)
- [OpenAI コスト管理](https://www.datadoghq.com/blog/monitor-openai-cost-datadog-cloud-cost-management-llm-observability/)

### プレスリリース
- [LLM Observability GA 発表](https://www.datadoghq.com/about/latest-news/press-releases/datadog-llm-observability-is-now-generally-available-to-help-businesses-monitor-improve-and-secure-generative-ai-applications/)
- [Agentic AI 監視機能拡張](https://www.datadoghq.com/about/latest-news/press-releases/datadog-expands-llm-observability-with-new-capabilities-to-monitor-agentic-ai-accelerate-development-and-improve-model-performance/)

### 第三者レビュー・分析
- [ThoughtWorks Technology Radar: Datadog LLM Observability](https://www.thoughtworks.com/en-us/radar/platforms/datadog-llm-observability)
- [Zenn: Datadog LLM Observability で AI エージェントを可視化](https://zenn.dev/nttdata_tech/articles/05ea8f1b8a30af)
- [Capterra: Datadog Reviews](https://www.capterra.com/p/135453/Datadog-Cloud-Monitoring/reviews/)
- [Comet: Best LLM Observability Tools 2025](https://www.comet.com/site/blog/llm-observability-tools/)
- [ZenML: Best LLM Observability Tools](https://www.zenml.io/blog/best-llm-observability-tools)
- [SigNoz: Datadog Pricing Explained](https://signoz.io/blog/datadog-pricing/)
- [Last9: Datadog Pricing Full Breakdown](https://last9.io/blog/datadog-pricing-all-your-questions-answered/)
- [Middleware: Datadog Pricing 2026](https://middleware.io/blog/datadog-pricing/)
