# Application Design Plan
## AWS Resource Auto-Cleanup Service (人をダメにするサービス)

**Version**: 1.0  
**Date**: 2026-05-10  
**Phase**: INCEPTION — Application Design

---

## コンテキストサマリー

- **プロジェクト**: Greenfield / Node.js / TypeScript / Serverless
- **アーキテクチャ**: Lambda × 4 + DynamoDB + EventBridge（requirements-document.md §4.1 で確定済み）
- **デモシナリオ**: US-001〜003, US-005 の4本（ハッカソン特化）
- **拡張設計は不要**: MVP優先・PoC/Hackathon スコープで最小限に絞る

---

## 設計計画チェックリスト

### Step 1: コンテキスト分析
- [x] requirements-document.md 読み込み完了
- [x] stories.md 読み込み完了
- [x] 既存アーキテクチャ設計（§4.1）確認完了

### Step 2: 設計質問ファイル作成
- [x] design-questions.md 作成（本ファイル内に統合）

### Step 3: ユーザー回答収集
- [x] 全 [Answer]: タグへの回答完了（Q1:A / Q2:A / Q3:B / Q4:A）

### Step 4: 回答分析・曖昧性チェック
- [x] 矛盾・曖昧回答の検出（矛盾なし・一貫性あり）

### Step 5: 設計成果物生成
- [x] components.md 生成
- [x] component-methods.md 生成
- [x] services.md 生成
- [x] component-dependency.md 生成
- [x] application-design.md（統合版）生成

### Step 6: 完了メッセージ・承認取得
- [x] 承認プロンプト提示
- [ ] ユーザー承認記録

---

## 設計質問

requirements-document.md §4.1 のアーキテクチャ定義をベースに、コンポーネント設計に影響する4点を確認します。

---

## Question 1
Lambda 関数群のコードをどのプロジェクト構成で管理しますか？

requirements-document.md §4.1 では4つの Lambda（ResourceScanner / NotificationHandler / SlackInteractionHandler / ResourceStopperDeleter）が定義されています。ハッカソンのデプロイ効率と共通コード（AWS SDK ラッパー、型定義など）の再利用方針を教えてください。

A) **単一モノレポ**（`src/lambdas/` 以下に各 Lambda、`src/shared/` で共通コード・型定義を一元管理）
B) **Lambdaごとに独立ディレクトリ**（各 Lambda が自律したパッケージ。共通コードはコピーまたは npm workspace で共有）
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 2
DynamoDB のテーブル構成はどうしますか？

requirements-document.md §4.1 では DynamoDB でリソース状態・ユーザー設定・猶予期間・投票状況を管理します。ハッカソン開発速度とクエリ柔軟性のバランスを教えてください。

A) **エンティティ別複数テーブル**（`ResourceState` / `UserSettings` / `VotingState` / `GracePeriod` など、エンティティごとにテーブルを分離。設計が直感的でデバッグしやすい）
B) **Single Table Design**（1テーブルで PK/SK によりすべてのエンティティを管理。DynamoDB のベストプラクティスだが、ハッカソンでは設計コストが高い）
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 3
Slack Bolt（Slack インタラクションの受信）のエンドポイント方式はどうしますか？

SlackInteractionHandlerLambda が Slack からのボタンクリック・投票リアクションを受信する方式を選んでください。

A) **API Gateway + Lambda**（Slack Bolt for JavaScript の標準 Lambda 構成。設定が多いが実績あり）
B) **Lambda Function URL**（API Gateway 不要でシンプル。Slack Bolt の `AwsLambdaReceiver` またはカスタム実装で対応）
C) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 4
リソースタイプ別スキャナーの設計方針はどうしますか？

ResourceScannerLambda は EC2 / RDS / EBS / Lambda / S3 / ECS / EKS / ElastiCache の8種類をスキャンします（FR-001）。各リソースタイプで AWS API が異なるため、コードの拡張性と実装コストのバランスを教えてください。

A) **Strategy パターン（インターフェース統一）**（各リソースタイプに `ResourceScanner` インターフェースを実装したクラスを作成。新リソース追加時にコアロジック変更不要（FR-001 AC準拠））
B) **リソースタイプ別の関数で条件分岐**（シンプルな関数集合。ハッカソン速度優先だが、拡張時にコアロジック変更が必要）
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## 回答方法

上記の `[Answer]:` タグに A / B / C のいずれかを記入してください。  
いずれの選択肢も当てはまらない場合は `C) Other` を選び、タグの後に説明を追記してください。

記入が完了したら「回答しました」とお知らせください。
