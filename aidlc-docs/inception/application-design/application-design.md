# Application Design（統合版）
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10  
**Phase**: INCEPTION — Application Design

---

## 1. 設計方針サマリー

| 決定事項 | 選択 | 理由 |
|---|---|---|
| コードプロジェクト構成 | 単一モノレポ（`src/lambdas/` + `src/shared/`） | 共通コードの一元管理・ハッカソンのデプロイ効率 |
| DynamoDB テーブル構成 | エンティティ別複数テーブル | 直感的設計・デバッグしやすさ |
| Slack エンドポイント | Lambda Function URL | API Gateway 不要・シンプル構成 |
| リソーススキャナー設計 | Strategy パターン（IResourceScanner） | FR-001 AC「コアロジック変更不要」準拠 |

---

## 2. コンポーネント一覧

### Lambda コンポーネント（4つ）

| コンポーネント | エントリ | トリガー | 主責務 |
|---|---|---|---|
| ResourceScannerLambda | `src/lambdas/resource-scanner/handler.ts` | EventBridge（12:00-18:00 毎時00分） | リソーススキャン・通知タイミング判定・所有者特定・DynamoDB 状態保存 |
| NotificationHandlerLambda | `src/lambdas/notification-handler/handler.ts` | EventBridge（12:00-18:00 毎時10分 + 20:50） | Slack 通知送信（全パターン） |
| SlackInteractionHandlerLambda | `src/lambdas/slack-interaction-handler/handler.ts` | Lambda Function URL | Slack ボタン・投票リアクション受信・振り分け |
| ResourceStopperDeleterLambda | `src/lambdas/resource-stopper-deleter/handler.ts` | Lambda Invoke + EventBridge（21:00） | リソース停止・削除・バックアップ・強制停止 |

### 共有サービス（5つ）

| サービス | ファイル | 主責務 |
|---|---|---|
| ResourceScanService | `src/shared/services/resource-scan-service.ts` | 全スキャナーの並列実行・AutoCleanup=skip 除外 |
| OwnerDetectionService | `src/shared/services/owner-detection-service.ts` | CloudTrail → IAM → Slack ユーザー ID 変換 |
| NotificationService | `src/shared/services/notification-service.ts` | 全 Slack 通知パターンの実装 |
| BackupService | `src/shared/services/backup-service.ts` | リソースタイプ別バックアップ作成（投票削除時のみ） |
| ResourceOperationService | `src/shared/services/resource-operation-service.ts` | リソース停止・削除・タグ追加・全停止 |

### Strategy パターン スキャナー（8つ）

`src/shared/resource-scanners/` に `IResourceScanner` を実装した8クラス：  
Ec2Scanner / RdsScanner / EbsScanner / LambdaScanner / S3Scanner / EcsScanner / EksScanner / ElastiCacheScanner

### DynamoDB テーブル（4つ）

> 主な属性のみ記載。全属性の定義は [components.md](components.md) 参照。

| テーブル | PK | 主な属性 |
|---|---|---|
| ResourceStateTable | resourceId | resourceType, ownerId, status, notificationMessageId, backupId |
| UserSettingsTable | slackUserId | workEndTime, notificationChannel |
| VotingStateTable | resourceId | slackMessageId, voteCount, voters, status |
| GracePeriodTable | resourceId | ownerId, gracePeriodEndsAt, reminderCount |

---

## 3. アーキテクチャ全体像

```
[EventBridge]
  |
  +--[12:00-18:00 毎時00分]--> ResourceScannerLambda
  |                           --> ResourceScanService (8 scanners, Promise.all)
  |                           --> OwnerDetectionService (CloudTrail)
  |                           --> DynamoDB (ResourceStateTable write)
  |
  +--[12:00-18:00 毎時10分]--> NotificationHandlerLambda
  |                           --> DynamoDB (read)
  |                           --> NotificationService --> Slack API
  |
  +--[20:50]-------------> NotificationHandlerLambda
  |                           --> NotificationService.sendForceStopWarning()
  |
  +--[21:00]-------------> ResourceStopperDeleterLambda
                              --> ResourceScanService.scanAndFilter()
                              --> ResourceOperationService.forceStopAll(resources)
                              --> NotificationService.sendForceStopComplete()

[Slack API] --(HTTP POST)--> SlackInteractionHandlerLambda (Function URL)
                                --> [ボタン: 削除/タグ/猶予/バックアップ削除]
                                    --> DynamoDB (write)
                                    --> Lambda.invoke --> ResourceStopperDeleterLambda
                                                          --> BackupService (投票削除のみ)
                                                          --> ResourceOperationService
                                                          --> NotificationService
                                --> [リアクション投票]
                                    --> DynamoDB VotingStateTable (vote count++)
                                    --> [5票] --> Lambda.invoke --> ResourceStopperDeleterLambda
```

---

## 4. ユーザーストーリーとコンポーネントの対応

| ストーリー | フロー | 主要コンポーネント |
|---|---|---|
| US-001: 削除承認 | スキャン → 通知 → ボタン → 停止/削除 | ResourceScannerLambda → NotificationHandlerLambda → SlackInteractionHandlerLambda → ResourceStopperDeleterLambda |
| US-002: タグ追加 | スキャン → 通知 → ボタン → タグ追加 | ResourceScannerLambda → NotificationHandlerLambda → SlackInteractionHandlerLambda → ResourceStopperDeleterLambda |
| US-003: 投票削除 | タイムアウト → 投票通知 → 投票集計 → バックアップ → 削除 → 謝罪（バックアップ削除はFR-008で別途対応） | NotificationHandlerLambda → SlackInteractionHandlerLambda → ResourceStopperDeleterLambda（BackupService含む） |
| US-005: 強制停止 | 20:50 警告 → 21:00 全停止 → 完了報告 | NotificationHandlerLambda → ResourceStopperDeleterLambda |

---

## 5. プロジェクト構造

```
<workspace-root>/
+-- src/
|   +-- lambdas/
|   |   +-- resource-scanner/handler.ts
|   |   +-- notification-handler/handler.ts
|   |   +-- slack-interaction-handler/handler.ts
|   |   +-- resource-stopper-deleter/handler.ts
|   +-- shared/
|       +-- types/index.ts
|       +-- aws-clients/index.ts
|       +-- dynamodb/index.ts
|       +-- slack-client/index.ts
|       +-- resource-scanners/
|       |   +-- interface.ts
|       |   +-- ec2-scanner.ts  (+ rds, ebs, lambda, s3, ecs, eks, elasticache)
|       +-- services/
|           +-- resource-scan-service.ts
|           +-- owner-detection-service.ts
|           +-- notification-service.ts
|           +-- backup-service.ts
|           +-- resource-operation-service.ts
+-- infra/                        (CDK or SAM テンプレート)
+-- package.json
+-- tsconfig.json
```

---

## 6. 参照ドキュメント

| ドキュメント | 内容 |
|---|---|
| [components.md](components.md) | コンポーネント詳細・DynamoDB テーブル設計・プロジェクト構造 |
| [component-methods.md](component-methods.md) | ハンドラーシグネチャ・サービスメソッドシグネチャ・共通型定義 |
| [services.md](services.md) | サービス層の責務・オーケストレーション・リソースタイプ別 API 対応表 |
| [component-dependency.md](component-dependency.md) | 依存関係マトリクス・通信パターン4種・循環依存排除ルール |
