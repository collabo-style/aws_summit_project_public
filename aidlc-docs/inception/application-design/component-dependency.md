# Component Dependency
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10

---

## 依存関係マトリクス

| 依存元 \ 依存先 | ResourceScanService | OwnerDetectionService | NotificationService | BackupService | ResourceOperationService | DynamoDB | Slack API | AWS SDK |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| ResourceScannerLambda | O | O | - | - | - | O | - | - |
| NotificationHandlerLambda | - | - | O | - | - | O | - | - |
| SlackInteractionHandlerLambda | - | - | - | - | - | O | O | - |
| ResourceStopperDeleterLambda | O | - | O | O | O | O | - | - |
| ResourceScanService | - | - | - | - | - | O | - | O |
| OwnerDetectionService | - | - | - | - | - | O | - | O |
| NotificationService | - | - | - | - | - | - | O | - |
| BackupService | - | - | - | - | - | - | - | O |
| ResourceOperationService | - | - | - | - | - | O | - | O |

凡例: O = 直接依存、- = 依存なし

---

## コンポーネント間通信パターン

### パターン1: スケジュール起動フロー（定時チェック）

```
EventBridge Scheduler
  |
  +--[毎時 12:00-18:00 00分]--> ResourceScannerLambda
  |                           |
  |                           +--> ResourceScanService
  |                           |       +--> Ec2Scanner / RdsScanner / ... (並列)
  |                           |       +--> AWS SDK (各リソース API)
  |                           |
  |                           +--> OwnerDetectionService
  |                           |       +--> DynamoDB ResourceStateTable (read / キャッシュ確認)
  |                           |       +--> CloudTrail API (未キャッシュ時のみ)
  |                           |       +--> DynamoDB UserSettingsTable (read)
  |                           |
  |                           +--> DynamoDB ResourceStateTable (write)
  |
  +--[毎時 12:00-18:00 10分]--> NotificationHandlerLambda
                              |
                              +--> DynamoDB ResourceStateTable (read)
                              +--> NotificationService
                                      +--> Slack API (chat.postMessage)
```

### パターン2: Slack インタラクションフロー（ボタンクリック）

```
Slack API
  |
  +--(HTTP POST)--> SlackInteractionHandlerLambda (Lambda Function URL)
                      |
                      +--> 署名検証
                      |
                      +--> DynamoDB ResourceStateTable / GracePeriodTable (write)
                      |
                      +--> Lambda.invoke --> ResourceStopperDeleterLambda
                                              |
                                              +--> BackupService (投票削除のみ)
                                              |       +--> AWS SDK (AMI/Snapshot等)
                                              |
                                              +--> ResourceOperationService
                                              |       +--> AWS SDK (stop/delete/tag)
                                              |       +--> DynamoDB ResourceStateTable (write)
                                              |
                                              +--> NotificationService
                                                      +--> Slack API (完了通知)
```

### パターン3: 投票フロー（リアクション集計）

```
Slack API (reaction_added イベント)
  |
  +--(HTTP POST)--> SlackInteractionHandlerLambda (Lambda Function URL)
                      |
                      +--> DynamoDB VotingStateTable (read/write)
                      |
                      +--> [5票達成?]
                              |
                              +-[Yes]--> Lambda.invoke --> ResourceStopperDeleterLambda
                              |                             (投票削除フロー: バックアップ → 削除 → 謝罪メッセージ)
                              |
                              +-[No] --> (待機、次リアクション到着まで)
```

### パターン4: 強制停止フロー（21:00）

```
EventBridge Scheduler
  |
  +--(20:50)--> NotificationHandlerLambda
  |               |
  |               +--> NotificationService.sendForceStopWarning()
  |                       +--> Slack API (メンションなし最終確認)
  |
  +--(21:00)--> ResourceStopperDeleterLambda
                  |
                  +--> ResourceScanService.scanAndFilter()
                  |       +--> AutoCleanup=skip 除外済みリスト取得
                  |
                  +--> ResourceOperationService.forceStopAll(resources)
                  |       +--> AWS SDK (全リソース停止)
                  |       +--> DynamoDB ResourceStateTable (status=STOPPED)
                  |
                  +--> NotificationService.sendForceStopComplete()
                          +--> Slack API (メンションなし停止完了報告)
```

---

## 外部サービス依存

| 外部サービス | 利用目的 | 利用コンポーネント |
|---|---|---|
| **Slack API** (chat.postMessage) | 通知・ボタン送信 | NotificationService |
| **Slack API** (Function URL 受信) | インタラクション受信 | SlackInteractionHandlerLambda |
| **AWS CloudTrail** | リソース所有者特定 | OwnerDetectionService |
| **AWS EC2 API** | スキャン・停止・削除・タグ・AMI作成 | Ec2Scanner, ResourceOperationService, BackupService |
| **AWS RDS API** | スキャン・停止・削除・スナップショット | RdsScanner, ResourceOperationService, BackupService |
| **AWS EBS API** | スキャン・削除・スナップショット | EbsScanner, ResourceOperationService, BackupService |
| **AWS Lambda API** | スキャン・削除 | LambdaScanner, ResourceOperationService |
| **AWS S3 API** | スキャン・削除・バックアップ | S3Scanner, ResourceOperationService, BackupService |
| **AWS ECS API** | スキャン・停止・削除 | EcsScanner, ResourceOperationService |
| **AWS EKS API** | スキャン・削除 | EksScanner, ResourceOperationService |
| **AWS ElastiCache API** | スキャン・削除 | ElastiCacheScanner, ResourceOperationService |
| **AWS DynamoDB** | 状態管理・設定管理 | 全 Lambda / 全 Service |
| **AWS EventBridge** | スケジュール起動 | ResourceScannerLambda, NotificationHandlerLambda, ResourceStopperDeleterLambda |

---

## 循環依存の排除

以下のルールで循環依存を防止する：

1. Lambda ハンドラーはサービスを呼び出すが、サービスは Lambda を直接呼び出さない
2. Lambda 間通信は `Lambda.invoke` （SlackInteractionHandler → ResourceStopperDeleter のみ）
3. サービス間の依存は禁止（各サービスは独立して機能する）
4. DynamoDB / Slack API / AWS SDK への依存は一方向のみ（サービス → 外部）
