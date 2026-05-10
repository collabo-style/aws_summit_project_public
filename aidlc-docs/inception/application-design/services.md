# Services
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10

---

## サービス層の役割

Lambda ハンドラーはイベント受信と振り分けのみを担い、ビジネスロジックはすべて `src/shared/services/` に集約する。これにより：

- 複数 Lambda から同一ロジックを再利用できる
- Lambda ハンドラーのテストとサービスのテストを分離できる
- Functional Design（CONSTRUCTION フェーズ）でのロジック追記が局所化される

---

## ResourceScanService

**ファイル**: `src/shared/services/resource-scan-service.ts`  
**利用元**: ResourceScannerLambda

### 責務
- 8種類すべてのリソーススキャナーを `Promise.all` で並列実行
- `AutoCleanup=skip` タグ付きリソースを除外
- スキャン結果を DynamoDB ResourceStateTable に保存

### オーケストレーション
```
ResourceScannerLambda (handler)
  |
  +-- ResourceScanService.scanAndFilter()
  |     |
  |     +-- Promise.all([
  |     |     Ec2Scanner.scan(),
  |     |     RdsScanner.scan(),
  |     |     EbsScanner.scan(),
  |     |     LambdaScanner.scan(),
  |     |     S3Scanner.scan(),
  |     |     EcsScanner.scan(),
  |     |     EksScanner.scan(),
  |     |     ElastiCacheScanner.scan()
  |     |   ])
  |     |
  |     +-- filter(resource => resource.tags['AutoCleanup'] !== 'skip')
  |     |
  |     +-- return ResourceInfo[]
  |
  +-- ResourceScanService.persistResourceStates(resources)
        |
        +-- DynamoDB ResourceStateTable (put/update)
```

### 依存
- `IResourceScanner` 実装クラス（8種類）
- `src/shared/dynamodb/` （ResourceStateTable への書き込み）

---

## OwnerDetectionService

**ファイル**: `src/shared/services/owner-detection-service.ts`  
**利用元**: ResourceScannerLambda

### 責務
- ResourceStateTable に ownerId が記録済みの場合はキャッシュとして利用し、CloudTrail を叩かない
- 未キャッシュ（新規リソース）のみ AWS CloudTrail LookupEvents API でリソース作成イベントを検索
- IAM ユーザー名 → Slack ユーザー ID の変換（UserSettingsTable 参照）
- 3ヶ月以上前のリソースは所有者不明として `null` を返す

### オーケストレーション
```
OwnerDetectionService.detectOwner(resourceId, resourceType, createdAt)
  |
  +-- DynamoDB ResourceStateTable.getItem(resourceId)  ← キャッシュ確認
  |     |
  |     +-- [ownerId が記録済み] → return cached ownerId  ← CloudTrail を叩かない
  |
  +-- [3ヶ月以上前?] → return null
  |
  +-- CloudTrail.lookupEvents(resourceId)  ← 新規リソースのみ
  |     |
  |     +-- [イベント見つからない] → return null
  |
  +-- iamUsername = event.userIdentity.userName
  |
  +-- resolveSlackUserId(iamUsername)
        |
        +-- DynamoDB UserSettingsTable.query(iamUsername)
        |     |
        |     +-- [見つからない] → return null
        |
        +-- return slackUserId
```

### 所有者不明時のエスカレーション
- `null` を受け取った ResourceScannerLambda が `@developers` へのエスカレーション対象としてフラグを立てる
- NotificationHandlerLambda が `@developers` メンション付きで通知（詳細は Functional Design で定義）

### 依存
- `@aws-sdk/client-cloudtrail`
- `src/shared/dynamodb/` （ResourceStateTable への読み取り＋キャッシュ確認、UserSettingsTable への読み取り）

---

## NotificationService

**ファイル**: `src/shared/services/notification-service.ts`  
**利用元**: NotificationHandlerLambda, ResourceStopperDeleterLambda

### 責務
- Slack WebClient を使った全通知パターンの送受信
- おかんキャラクターのメッセージ文言管理
- Block Kit レイアウト（ボタン付きメッセージ）の構築

### 通知パターン一覧

| メソッド | 送信タイミング | メンション | 備考 |
|---|---|---|---|
| `sendDeletionConfirmation` | 定時1時間前・10分前 | 本人 | ボタン3種付き |
| `sendReminder` | 未反応時・日次 | 本人 | |
| `sendVotingRequest` | 24時間未反応後 | @developers | |
| `sendApologyMessage` | 投票削除完了後 | なし | おかんキャラ |
| `sendBackupInfo` | 投票削除完了後 | 本人 | 日次リマインドあり、「バックアップを消しといて」ボタン付き |
| `sendForceStopWarning` | 20:50 | なし | |
| `sendForceStopComplete` | 21:00 停止完了後 | なし | 停止件数・一覧付き |

### 依存
- `@slack/web-api` （WebClient）
- `src/shared/slack-client/` （トークン管理）

---

## BackupService

**ファイル**: `src/shared/services/backup-service.ts`  
**利用元**: ResourceStopperDeleterLambda（投票削除フローのみ）

### 責務
- リソースタイプに応じたバックアップ API の呼び出し
- バックアップ完了の待機
- バックアップ ID の返却（DynamoDB への記録は呼び出し元が担う）
- バックアップ失敗時の例外スロー（削除は中止される、FR-007 AC準拠）

### リソースタイプ別バックアップ戦略

| ResourceType | AWS API | 成果物 |
|---|---|---|
| EC2 | `ec2.createImage()` | AMI ID |
| RDS | `rds.createDBSnapshot()` | Snapshot ARN |
| EBS | `ec2.createSnapshot()` | Snapshot ID |
| S3 | `s3.copyObject()` to backup bucket | Backup bucket key |
| Lambda / ECS / EKS / ElastiCache | 設定情報を JSON で S3 に `putObject()` | S3 key |

### 依存
- `@aws-sdk/client-ec2`
- `@aws-sdk/client-rds`
- `@aws-sdk/client-s3`

---

## ResourceOperationService

**ファイル**: `src/shared/services/resource-operation-service.ts`  
**利用元**: ResourceStopperDeleterLambda

### 責務
- リソースタイプ別の停止・削除 API の呼び出し
- `AutoCleanup=skip` タグの追加
- 強制停止時の指定リソース一括停止（AutoCleanup=skip 除外は呼び出し元の責務）

### リソースタイプ別操作 API

| ResourceType | 停止 API | 削除 API |
|---|---|---|
| EC2 | `ec2.stopInstances()` | `ec2.terminateInstances()` |
| RDS | `rds.stopDBInstance()` | `rds.deleteDBInstance()` |
| EBS | N/A（デタッチのみ） | `ec2.deleteVolume()` |
| Lambda | N/A（ステートレス） | `lambda.deleteFunction()` |
| S3 | N/A | `s3.deleteBucket()` |
| ECS | `ecs.updateService(desiredCount=0)` | `ecs.deleteService()` |
| EKS | N/A | `eks.deleteCluster()` |
| ElastiCache | N/A | `elasticache.deleteCacheCluster()` |

### 依存
- `@aws-sdk/client-ec2`
- `@aws-sdk/client-rds`
- `@aws-sdk/client-lambda`
- `@aws-sdk/client-s3`
- `@aws-sdk/client-ecs`
- `@aws-sdk/client-eks`
- `@aws-sdk/client-elasticache`
- `src/shared/dynamodb/` （ResourceStateTable の状態更新）
