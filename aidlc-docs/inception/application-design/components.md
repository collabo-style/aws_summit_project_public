# Components
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10

---

## アーキテクチャ概要

```
EventBridge (12:00-18:00 毎時00分・10分 / 20:50 / 21:00)
  |
  +---> ResourceScannerLambda
  |       |
  |       +---> [shared] ResourceScanService
  |       +---> [shared] OwnerDetectionService
  |       +---> DynamoDB (ResourceStateTable)
  |
  +---> NotificationHandlerLambda
  |       |
  |       +---> [shared] NotificationService
  |       +---> Slack API
  |       +---> DynamoDB (read)
  |
  +---> ResourceStopperDeleterLambda (21:00 強制停止)
          |
          +---> [shared] ResourceOperationService
          +---> [shared] BackupService
          +---> [shared] NotificationService
          +---> DynamoDB (ResourceStateTable)

Slack API
  |
  +---> SlackInteractionHandlerLambda (Lambda Function URL)
          |
          +---> [shared] NotificationService
          +---> DynamoDB (VotingStateTable, ResourceStateTable, GracePeriodTable)
          +---> ResourceStopperDeleterLambda (Lambda Invoke)
```

---

## Lambda コンポーネント

### Component 1: ResourceScannerLambda

**エントリ**: `src/lambdas/resource-scanner/handler.ts`  
**トリガー**: EventBridge Scheduler（12:00-18:00 毎時00分）

**責務**:
- 全リソースタイプのスキャン実行（Strategy パターン経由）
- `AutoCleanup=skip` タグ付きリソースの除外
- CloudTrail による所有者特定（OwnerDetectionService 経由）
- 通知が必要なリソースの判定（定時1時間前・10分前）
- DynamoDB ResourceStateTable への状態保存・更新

**スコープ外**:
- Slack 通知の送信（NotificationHandlerLambda の責務）
- リソースの停止・削除（ResourceStopperDeleterLambda の責務）

---

### Component 2: NotificationHandlerLambda

**エントリ**: `src/lambdas/notification-handler/handler.ts`  
**トリガー**: EventBridge Scheduler（12:00-18:00 毎時10分 / 20:50 強制停止前）

**責務**:
- 削除確認通知の送信（本人にメンション付き、ボタン3種）
- 強制停止前最終確認通知の送信（20:50、メンションなし）
- リマインド通知の送信（未反応ユーザーへ日次）
- バックアップ情報の通知（投票削除後、所有者へ日次）
- 謝罪メッセージの代理投稿（おかんキャラ）

**スコープ外**:
- ボタンクリックの受信（SlackInteractionHandlerLambda の責務）
- リソース操作（ResourceStopperDeleterLambda の責務）

---

### Component 3: SlackInteractionHandlerLambda

**エントリ**: `src/lambdas/slack-interaction-handler/handler.ts`  
**トリガー**: Lambda Function URL（Slack からの HTTP POST）

**責務**:
- Slack署名検証（`X-Slack-Signature` ヘッダー）
- ボタンクリックイベントの処理
  - 「削除しといて」→ ResourceStopperDeleterLambda を Invoke
  - 「タグつけといて」→ ResourceStopperDeleterLambda を Invoke（タグ追加操作）
  - 「後で消すって」→ GracePeriodTable に猶予期間を登録
  - 「バックアップを消しといて」→ ResourceStopperDeleterLambda を Invoke（バックアップ削除操作）
- 絵文字リアクション投票イベントの処理（VotingStateTable 更新、5票で削除 Invoke）
- DynamoDB 状態更新

**スコープ外**:
- Slack メッセージの送信（NotificationHandlerLambda の責務）
- 実際のリソース操作（ResourceStopperDeleterLambda の責務）

---

### Component 4: ResourceStopperDeleterLambda

**エントリ**: `src/lambdas/resource-stopper-deleter/handler.ts`  
**トリガー**:
- SlackInteractionHandlerLambda からの直接 Invoke
- EventBridge Scheduler（21:00 強制停止）

**責務**:
- リソースの停止（EC2 stop / ECS service scale-to-zero 等）
- `AutoCleanup=skip` タグの追加
- 投票削除時のバックアップ作成（BackupService 経由）
- バックアップ完了後のリソース削除
- バックアップの削除（FR-008 AC「バックアップ削除ボタンで完全削除できる」対応）
- `AutoCleanup=skip` タグのない全リソースの強制停止（21:00）
- 停止完了後の Slack 通知（NotificationService 経由）
- DynamoDB ResourceStateTable の状態更新

---

## 共有モジュール（`src/shared/`）

### resource-scanners（Strategy パターン）

**ファイル**: `src/shared/resource-scanners/`

| モジュール | 対象リソース |
|---|---|
| `IResourceScanner` インターフェース | 共通インターフェース定義 |
| `Ec2Scanner` | EC2 インスタンス |
| `RdsScanner` | RDS インスタンス |
| `EbsScanner` | EBS ボリューム |
| `LambdaScanner` | Lambda 関数 |
| `S3Scanner` | S3 バケット |
| `EcsScanner` | ECS タスク・サービス |
| `EksScanner` | EKS クラスター |
| `ElastiCacheScanner` | ElastiCache クラスター |

**設計原則**: 新リソースタイプ追加時は新クラスを追加するだけでコアロジック変更不要（FR-001 AC準拠）

### サービス（`src/shared/services/`）

| サービス | 役割 |
|---|---|
| `ResourceScanService` | スキャナー群を統合し全リソースを並列スキャン |
| `OwnerDetectionService` | ResourceStateTable キャッシュ優先、未キャッシュ時のみ CloudTrail から作成者を特定 |
| `NotificationService` | Slack WebClient ラッパー（全通知パターン） |
| `BackupService` | リソースタイプ別バックアップ作成 |
| `ResourceOperationService` | リソース停止・削除・タグ操作 |

### その他共有モジュール

| モジュール | 役割 |
|---|---|
| `src/shared/types/` | 共通型定義（ResourceInfo, UserSettings 等） |
| `src/shared/aws-clients/` | AWS SDK v3 クライアント管理 |
| `src/shared/dynamodb/` | DynamoDB Document Client ラッパー |
| `src/shared/slack-client/` | Slack WebClient 初期化・ラッパー |

---

## DynamoDB テーブル（エンティティ別複数テーブル）

### ResourceStateTable

| 属性 | 型 | 説明 |
|---|---|---|
| `resourceId` (PK) | String | AWS リソース ID |
| `resourceType` | String | EC2 / RDS / EBS 等 |
| `ownerId` | String | Slack ユーザー ID |
| `status` | String | PENDING / NOTIFIED / GRACE / VOTING / STOPPED / DELETED |
| `notificationMessageId` | String | Slack メッセージ TS |
| `notificationSentAt` | String | ISO 8601 |
| `gracePeriodEndsAt` | String | ISO 8601（猶予期間終了時刻） |
| `backupId` | String | バックアップID（投票削除時） |
| `createdAt` | String | ISO 8601 |
| `updatedAt` | String | ISO 8601 |

### UserSettingsTable

| 属性 | 型 | 説明 |
|---|---|---|
| `slackUserId` (PK) | String | Slack ユーザー ID |
| `workEndTime` | String | 定時（デフォルト: "18:00"） |
| `notificationChannel` | String | 通知先チャンネル ID |

### VotingStateTable

| 属性 | 型 | 説明 |
|---|---|---|
| `resourceId` (PK) | String | 対象リソース ID |
| `slackMessageId` | String | 投票メッセージ TS |
| `voteCount` | Number | 現在の票数 |
| `voters` | StringSet | 投票者の Slack ユーザー ID セット |
| `startedAt` | String | ISO 8601 |
| `status` | String | OPEN / COMPLETED |

### GracePeriodTable

| 属性 | 型 | 説明 |
|---|---|---|
| `resourceId` (PK) | String | 対象リソース ID |
| `ownerId` | String | Slack ユーザー ID |
| `gracePeriodEndsAt` | String | ISO 8601 |
| `reminderCount` | Number | リマインド送信回数 |

---

## プロジェクト構造（モノレポ）

```
<workspace-root>/
+-- src/
|   +-- lambdas/
|   |   +-- resource-scanner/
|   |   |   +-- handler.ts
|   |   +-- notification-handler/
|   |   |   +-- handler.ts
|   |   +-- slack-interaction-handler/
|   |   |   +-- handler.ts
|   |   +-- resource-stopper-deleter/
|   |       +-- handler.ts
|   +-- shared/
|       +-- types/
|       |   +-- index.ts
|       +-- aws-clients/
|       |   +-- index.ts
|       +-- dynamodb/
|       |   +-- index.ts
|       +-- slack-client/
|       |   +-- index.ts
|       +-- resource-scanners/
|       |   +-- interface.ts
|       |   +-- ec2-scanner.ts
|       |   +-- rds-scanner.ts
|       |   +-- ebs-scanner.ts
|       |   +-- lambda-scanner.ts
|       |   +-- s3-scanner.ts
|       |   +-- ecs-scanner.ts
|       |   +-- eks-scanner.ts
|       |   +-- elasticache-scanner.ts
|       +-- services/
|           +-- resource-scan-service.ts
|           +-- owner-detection-service.ts
|           +-- notification-service.ts
|           +-- backup-service.ts
|           +-- resource-operation-service.ts
+-- infra/                        (CDK or SAM)
+-- package.json
+-- tsconfig.json
```
