# Requirements Analysis - Questions

## Question 1: Target AWS Resources
**Question**: どのAWSリソースタイプを監視対象としますか？

**Options**:
A) EC2インスタンスのみ（シンプルに開始）
B) EC2 + RDS + EBS（主要なコンピュートとストレージ）
C) EC2 + RDS + EBS + Lambda + S3バケット（幅広くカバー）
D) 上記すべて + その他（ECS, EKS, ElastiCache等も含む）
E) その他（具体的に指定してください）

[Answer]: D

---

## Question 2: "不要リソース" の判定基準
**Question**: リソースを「不要」と判定する基準は何ですか？

**Options**:
A) 一定期間（例: 7日間）アクセス/使用がない
B) 特定のタグ（例: Environment=test）があり、かつ一定期間使用がない
C) CPU使用率やネットワークトラフィックが閾値以下
D) 上記の組み合わせ（複数条件）
E) その他（具体的に指定してください）

[Answer]: 1日

---

## Question 3: Slack通知と猶予フローの詳細
**Question**: Slack通知と猶予期間の仕組みはどうしますか？

**Options**:
A) 削除予定を通知 → リアクション絵文字で猶予申請 → 自動延長
B) 削除予定を通知 → Slackボタンで猶予申請 → 承認者が判断
C) 削除予定を通知 → スレッドで理由を記入 → 自動延長
D) 削除予定を通知 → 一定時間（例: 24時間）反応なければ自動削除
E) その他（具体的に指定してください）

[Answer]: とりあえず猶予は3日にして、あとでもう少し要件を詰めたい

---

## Question 4: 高額リソースのAIツッコミ
**Question**: 「高額リソース」の検知とAIツッコミの実装方法は？

**Options**:
A) CloudWatch EventsでEC2起動を検知 → インスタンスタイプから推定コストを計算 → 閾値超えでSlack通知
B) AWS Budgets APIと連携 → 予算超過予測時にAIが代替案を提案
C) EventBridge + Lambda → リソース作成イベントをキャッチ → Bedrock/OpenAIでコスト分析とツッコミ生成
D) AWS Cost Explorer APIで定期的にコスト分析 → 急激な増加を検知してアラート
E) その他（具体的に指定してください）

[Answer]: D

---

## Question 5: デプロイメントとアーキテクチャ
**Question**: このサービスのデプロイ方法とアーキテクチャの希望は？

**Options**:
A) サーバーレス（Lambda + EventBridge + DynamoDB）
B) コンテナ（ECS/Fargate + RDS）
C) EC2ベース（シンプルなPython/Node.jsアプリ）
D) まだ決めていない（推奨を提案してほしい）
E) その他（具体的に指定してください）

[Answer]: D

---

## Question 6: 認証・権限管理
**Question**: このサービスがAWSリソースを操作する際の権限管理は？

**Options**:
A) 単一のIAMロールで全リソースにアクセス（ハッカソン向けシンプル構成）
B) リソースタイプごとに最小権限のIAMロールを分離
C) AWS Organizationsと連携して複数アカウント対応
D) まだ決めていない（推奨を提案してほしい）
E) その他（具体的に指定してください）

[Answer]: D

---

## Question 7: ハッカソンのスコープ
**Question**: AWS Summit Japan 2026ハッカソンでのデモスコープは？

**Options**:
A) MVP（最小限の機能: EC2検知 + Slack通知のみ）
B) コア機能すべて（検知 + 通知 + 猶予フロー + AIツッコミ）
C) コア機能 + α（ダッシュボードやレポート機能も追加）
D) まだ決めていない（推奨を提案してほしい）
E) その他（具体的に指定してください）

[Answer]: A

---

## Question 8: 技術スタック
**Question**: 開発に使用する技術スタックの希望は？

**Options**:
A) Python（boto3でAWS操作、慣れている）
B) Node.js/TypeScript（AWS SDK v3、モダンな開発）
C) Go（高速、Lambda最適化）
D) まだ決めていない（推奨を提案してほしい）
E) その他（具体的に指定してください）

[Answer]: D

---

## Instructions
各質問に対して、選択肢（A, B, C, D, E）で回答してください。
複数の質問をまとめて回答いただいても構いません。

例:
```
Q1: B
Q2: D - タグベース + 使用期間 + CPU使用率の組み合わせ
Q3: A
Q4: C
Q5: D
Q6: A
Q7: B
Q8: A
```
