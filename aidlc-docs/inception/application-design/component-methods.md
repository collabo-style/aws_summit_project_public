# Component Methods
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10

> 詳細なビジネスロジック（分岐条件・エラーハンドリング等）は CONSTRUCTION フェーズの Functional Design で定義する。

---

## Lambda ハンドラー

### ResourceScannerLambda

```typescript
// src/lambdas/resource-scanner/handler.ts

export async function handler(
  event: ScheduledEvent
): Promise<void>
```

- EventBridge からのスケジュールイベントを受け取る
- 対象ユーザーの定時をDynamoDBから取得し、通知タイミングを判定
- ResourceScanService / OwnerDetectionService を呼び出す

---

### NotificationHandlerLambda

```typescript
// src/lambdas/notification-handler/handler.ts

export async function handler(
  event: ScheduledEvent
): Promise<void>
```

- EventBridge からのスケジュールイベントを受け取る
- DynamoDB から通知対象リソースを取得
- NotificationService 経由で Slack 通知を送信

---

### SlackInteractionHandlerLambda

```typescript
// src/lambdas/slack-interaction-handler/handler.ts

export async function handler(
  event: LambdaFunctionUrlRequestEvent
): Promise<LambdaFunctionUrlResponseEvent>
```

- Lambda Function URL 経由で Slack からの HTTP POST を受け取る
- 署名検証 → イベント種別の振り分け → 各ハンドラー呼び出し
- Slack の 3 秒タイムアウトに対応するため即時 200 を返す設計（詳細は Functional Design で定義）

```typescript
async function handleBlockAction(
  payload: SlackBlockActionPayload
): Promise<void>
```

- ボタンクリックイベントを処理
- `action_id` に応じて「削除」「タグ追加」「猶予」を振り分け

```typescript
async function handleReactionAdded(
  event: SlackReactionAddedEvent
): Promise<void>
```

- 絵文字リアクション追加イベントを処理
- VotingStateTable の票数を更新し、5票達成で削除を起動

---

### ResourceStopperDeleterLambda

```typescript
// src/lambdas/resource-stopper-deleter/handler.ts

export async function handler(
  event: ResourceOperationEvent | ScheduledEvent
): Promise<void>
```

```typescript
// 内部イベント型
type ResourceOperationEvent = {
  operation: 'STOP' | 'DELETE' | 'ADD_TAG' | 'FORCE_STOP_ALL' | 'DELETE_BACKUP';
  resourceId?: string;
  resourceType?: ResourceType;
  tagKey?: string;
  tagValue?: string;
  backupId?: string;  // DELETE_BACKUP 操作時に使用
}
```

- SlackInteractionHandlerLambda からの Invoke と EventBridge（21:00）の両方に対応
- `operation` フィールドで処理を振り分け

---

## 共有サービス メソッド

### ResourceScanService
`src/shared/services/resource-scan-service.ts`

```typescript
class ResourceScanService {
  // 全リソースタイプを並列スキャンし、AutoCleanup=skip を除外して返す
  async scanAndFilter(): Promise<ResourceInfo[]>

  // スキャン結果を DynamoDB ResourceStateTable に保存・更新する
  async persistResourceStates(resources: ResourceInfo[]): Promise<void>
}
```

---

### OwnerDetectionService
`src/shared/services/owner-detection-service.ts`

```typescript
class OwnerDetectionService {
  // ResourceStateTable キャッシュを確認し、ownerId が記録済みならそれを返す（CloudTrail 呼び出しなし）
  // 未キャッシュ（新規リソース）のみ CloudTrail の CreateEvent を叩き IAM ユーザー名を取得する
  // 3ヶ月以上前のイベントは null を返す
  async detectOwner(
    resourceId: string,
    resourceType: ResourceType,
    createdAt: Date
  ): Promise<string | null>

  // IAM ユーザー名から Slack ユーザー ID に変換する（UserSettingsTable 経由）
  async resolveSlackUserId(iamUsername: string): Promise<string | null>
}
```

---

### NotificationService
`src/shared/services/notification-service.ts`

```typescript
class NotificationService {
  // 削除確認通知（本人メンション付き、3ボタン）を送信しメッセージ TS を返す
  async sendDeletionConfirmation(
    resource: ResourceInfo,
    slackUserId: string,
    channel: string
  ): Promise<string>

  // 定時前リマインド（本人メンション付き）を送信する
  async sendReminder(
    resource: ResourceInfo,
    slackUserId: string,
    channel: string
  ): Promise<void>

  // 投票開始メッセージ（@developers メンション付き）を送信しメッセージ TS を返す
  async sendVotingRequest(
    resource: ResourceInfo,
    channel: string
  ): Promise<string>

  // 謝罪メッセージ（おかんキャラ）を代理投稿する
  async sendApologyMessage(
    resource: ResourceInfo,
    ownerSlackUserId: string,
    channel: string
  ): Promise<void>

  // バックアップ情報を所有者に通知する
  async sendBackupInfo(
    resource: ResourceInfo,
    ownerSlackUserId: string,
    backupId: string,
    channel: string
  ): Promise<void>

  // 強制停止前最終確認通知（メンションなし）を送信する
  async sendForceStopWarning(channel: string): Promise<void>

  // 強制停止完了報告（メンションなし）を送信する
  async sendForceStopComplete(
    stoppedResources: ResourceInfo[],
    channel: string
  ): Promise<void>
}
```

---

### BackupService
`src/shared/services/backup-service.ts`

```typescript
class BackupService {
  // リソースタイプに応じたバックアップを作成し、バックアップ ID を返す
  // 失敗時は例外をスローし、呼び出し元（ResourceStopperDeleterLambda）が削除を中止する
  async createBackup(
    resourceId: string,
    resourceType: ResourceType
  ): Promise<string>
}
```

| ResourceType | バックアップ方式 |
|---|---|
| EC2 | AMI 作成 |
| RDS | DB スナップショット作成 |
| EBS | EBS スナップショット作成 |
| S3 | バックアップバケットへコピー |
| その他 | 設定情報を JSON/YAML で S3 に保存 |

---

### ResourceOperationService
`src/shared/services/resource-operation-service.ts`

```typescript
class ResourceOperationService {
  // リソースを停止する（リソースタイプに応じた API を呼び出す）
  async stopResource(
    resourceId: string,
    resourceType: ResourceType
  ): Promise<void>

  // リソースを削除する（リソースタイプに応じた API を呼び出す）
  async deleteResource(
    resourceId: string,
    resourceType: ResourceType
  ): Promise<void>

  // 指定タグをリソースに追加する
  async addTag(
    resourceId: string,
    resourceType: ResourceType,
    tagKey: string,
    tagValue: string
  ): Promise<void>

  // 引数で受け取ったリソースを停止する（呼び出し元が AutoCleanup=skip 除外済みリストを渡す）
  async forceStopAll(resources: ResourceInfo[]): Promise<void>
}
```

---

## IResourceScanner インターフェース
`src/shared/resource-scanners/interface.ts`

```typescript
interface IResourceScanner {
  // リソースタイプ識別子を返す
  getResourceType(): ResourceType

  // AWS API からリソース一覧を取得し、タグ情報・作成日時を含む ResourceInfo[] を返す
  scan(): Promise<ResourceInfo[]>
}
```

---

## 共通型定義（抜粋）
`src/shared/types/index.ts`

```typescript
type ResourceType =
  | 'EC2' | 'RDS' | 'EBS' | 'LAMBDA'
  | 'S3' | 'ECS' | 'EKS' | 'ELASTICACHE';

type ResourceStatus =
  | 'PENDING'    // スキャン済み・未通知
  | 'NOTIFIED'   // 削除確認通知済み
  | 'GRACE'      // 猶予期間中
  | 'VOTING'     // 投票中
  | 'STOPPED'    // 停止済み
  | 'DELETED';   // 削除済み

interface ResourceInfo {
  resourceId: string;
  resourceType: ResourceType;
  resourceName: string;        // Name タグ値
  region: string;
  createdAt: Date;
  lastStateChangedAt: Date;    // EC2=LaunchTime, Lambda=LastModified 等
  tags: Record<string, string>;
  ownerId: string | null;      // Slack ユーザー ID
  status: ResourceStatus;
}
```
