# Unit of Work Definitions
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10  
**Phase**: INCEPTION — Units Generation

---

## 分解方針

**選択**: 候補C（基盤 + 機能グループ）× Unit 0 先行独立

| 質問 | 回答 | 意図 |
|---|---|---|
| Q1: 分解方針 | C — 基盤 + 機能グループ（3ユニット） | Shared を先に固めてから 2 機能グループで仕上げる |
| Q2: Shared & インフラの扱い | A — 独立した先行ユニット（Unit 0） | 後続ユニットが共通コード・インフラ前提で開発できる |

結果として **Unit 0〜2 の計3ユニット** に分解する。

---

## ユニット一覧

| Unit | 名称 | 主コンポーネント | 優先度 |
|---|---|---|---|
| Unit 0 | Foundation（基盤） | src/shared/ + infra/ | 最優先（先行実装） |
| Unit 1 | Scan & Notification Flow | ResourceScannerLambda + NotificationHandlerLambda | Unit 0 完了後 |
| Unit 2 | Interaction & Operation Flow | SlackInteractionHandlerLambda + ResourceStopperDeleterLambda | Unit 0 完了後（Unit 1 並行可） |

---

## Unit 0: Foundation（基盤）

**目的**: 後続 Unit 1・2 が前提とする共通コード・インフラ基盤を先行確立する

### スコープ

#### プロジェクト設定ファイル
```
package.json
tsconfig.json
.eslintrc.json (any)
esbuild.config.ts / webpack.config.ts (any bundler config)
```

#### 共通型定義
```
src/shared/types/index.ts
  - ResourceInfo
  - UserSettings
  - VotingState
  - GracePeriod
  - ResourceStatus (PENDING / NOTIFIED / GRACE / VOTING / STOPPED / DELETED)
  - ResourceType (EC2 / RDS / EBS / Lambda / S3 / ECS / EKS / ElastiCache)
  - ResourceOperationEvent
  - NotificationPattern
```

#### AWS クライアント管理
```
src/shared/aws-clients/index.ts
  - EC2Client, RDSClient, EBSClient 等 SDK v3 クライアント初期化
  - DynamoDBDocumentClient 設定
  - CloudTrailClient
```

#### DynamoDB ラッパー
```
src/shared/dynamodb/index.ts
  - getItem / putItem / updateItem / deleteItem / query ラッパー
  - テーブル名定数
```

#### Slack クライアント
```
src/shared/slack-client/index.ts
  - WebClient 初期化
  - 署名検証ユーティリティ
```

#### リソーススキャナー（Strategy パターン）
```
src/shared/resource-scanners/interface.ts   (IResourceScanner インターフェース)
src/shared/resource-scanners/ec2-scanner.ts
src/shared/resource-scanners/rds-scanner.ts
src/shared/resource-scanners/ebs-scanner.ts
src/shared/resource-scanners/lambda-scanner.ts
src/shared/resource-scanners/s3-scanner.ts
src/shared/resource-scanners/ecs-scanner.ts
src/shared/resource-scanners/eks-scanner.ts
src/shared/resource-scanners/elasticache-scanner.ts
```

#### 共有サービス
```
src/shared/services/resource-scan-service.ts    (全スキャナー並列実行・フィルタリング)
src/shared/services/owner-detection-service.ts  (CloudTrail → IAM → Slack ユーザー ID)
src/shared/services/notification-service.ts     (全 Slack 通知パターン)
src/shared/services/backup-service.ts           (リソースタイプ別バックアップ作成)
src/shared/services/resource-operation-service.ts (停止・削除・タグ操作)
```

#### インフラ（CDK or SAM）
```
infra/
  - DynamoDB テーブル × 4（ResourceStateTable / UserSettingsTable / VotingStateTable / GracePeriodTable）
  - EventBridge Scheduler ルール
    - 12:00–18:00 毎時00分 → ResourceScannerLambda
  - 12:00–18:00 毎時10分 → NotificationHandlerLambda（DynamoDB 書き込み競合防止のため10分ずらし）
    - 20:50 → NotificationHandlerLambda（強制停止警告）
    - 21:00 → ResourceStopperDeleterLambda（強制停止）
  - Lambda Function URL（SlackInteractionHandlerLambda 用）
  - IAM Role / Policy（各 Lambda 用）
  - SSM Parameter Store or Secrets Manager（Slack Token 等）
```

### 完了条件
- 全共有型定義がコンパイルエラーなし
- 全スキャナーが `IResourceScanner` インターフェースを満たす
- 全共有サービスが単体テスト可能な状態（外部依存モック可）
- DynamoDB テーブルが `infra/` でデプロイ可能
- EventBridge ルールと Lambda Function URL の設定が `infra/` に定義済み

---

## Unit 1: Scan & Notification Flow（スキャン・通知フロー）

**目的**: EventBridge トリガーによるリソーススキャンと Slack 通知を実装する

**前提**: Unit 0 完了済み

### スコープ

```
src/lambdas/resource-scanner/handler.ts
  - EventBridge イベント受信
  - UserSettingsTable から各ユーザーの定時を取得し、通知タイミング（1時間前・10分前）を判定
  - ResourceScanService 呼び出し（並列スキャン）
  - OwnerDetectionService 呼び出し（所有者特定）
  - DynamoDB ResourceStateTable への状態保存（通知フラグ含む）

src/lambdas/notification-handler/handler.ts
  - EventBridge イベント受信（定時前 / 20:50 トリガー判定）
  - DynamoDB から通知対象リソース読み込み
  - NotificationService 呼び出し（全通知パターン）
    - 削除確認通知（ボタン3種）
    - 強制停止前警告通知（20:50）
    - リマインド通知（未反応者）
    - バックアップ情報通知（所有者へ日次）
```

### 完了条件
- ResourceScannerLambda がスキャン結果を DynamoDB に書き込める
- NotificationHandlerLambda が全通知パターンを Slack に送信できる
- 強制停止前警告（20:50）が正しくトリガーされる
- US-001 / US-002 の「通知受信まで」と US-005 シナリオA が動作する

---

## Unit 2: Interaction & Operation Flow（インタラクション・操作フロー）

**目的**: Slack からのボタン・投票受信と実際のリソース操作を実装する

**前提**: Unit 0 完了済み（Unit 1 と並行可だが統合テストは Unit 1 必要）

### スコープ

```
src/lambdas/slack-interaction-handler/handler.ts
  - Slack 署名検証（X-Slack-Signature）
  - ボタンクリックイベント処理
    - 「削除しといて」 → ResourceStopperDeleterLambda Invoke
    - 「タグつけといて」 → ResourceStopperDeleterLambda Invoke（タグ追加）
    - 「後で消すって」 → GracePeriodTable 登録
    - 「バックアップを消しといて」 → ResourceStopperDeleterLambda Invoke（バックアップ削除）
  - 絵文字リアクション投票処理（VotingStateTable 更新、5票で Invoke）
  - DynamoDB ResourceStateTable / GracePeriodTable 状態更新

src/lambdas/resource-stopper-deleter/handler.ts
  - SlackInteractionHandlerLambda からの Invoke イベント受信
  - EventBridge Invoke（21:00 強制停止）受信
  - リソース停止（EC2 stop / ECS scale-to-zero 等）
  - AutoCleanup=skip タグ追加
  - BackupService 呼び出し（投票削除時のみ）
  - バックアップ完了後のリソース削除
  - バックアップ削除（FR-008 対応）
  - AutoCleanup=skip なし全リソースの強制停止（21:00）
  - NotificationService 呼び出し（完了通知・謝罪メッセージ）
  - DynamoDB ResourceStateTable 状態更新
```

### 完了条件
- SlackInteractionHandlerLambda が署名検証・ボタン/リアクション処理を実行できる
- ResourceStopperDeleterLambda が全リソースタイプの停止・削除を実行できる
- 投票削除時に BackupService が呼ばれ、バックアップ失敗で削除がブロックされる
- US-001 / US-002 のエンドツーエンドフロー完成
- US-003 の投票→バックアップ→削除→謝罪フロー完成
- US-005 の 21:00 強制停止フロー完成

---

## コード組織戦略（Greenfield）

```
<workspace-root>/
+-- src/
|   +-- lambdas/               Unit 1: resource-scanner/, notification-handler/
|   |                          Unit 2: slack-interaction-handler/, resource-stopper-deleter/
|   +-- shared/                Unit 0: 全共通コード
+-- infra/                     Unit 0: CDK or SAM テンプレート
+-- package.json               Unit 0
+-- tsconfig.json              Unit 0
```

**実装順序**: Unit 0 → Unit 1 と Unit 2（並行可） → 統合テスト
