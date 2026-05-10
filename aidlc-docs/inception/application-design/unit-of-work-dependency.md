# Unit of Work Dependency Matrix
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10  
**Phase**: INCEPTION — Units Generation

---

## 依存関係マトリクス

| 依存元 ↓ / 依存先 → | Unit 0: Foundation | Unit 1: Scan & Notify | Unit 2: Interaction & Op |
|---|---|---|---|
| **Unit 0: Foundation** | — | なし | なし |
| **Unit 1: Scan & Notify** | **必須** | — | なし |
| **Unit 2: Interaction & Op** | **必須** | 統合テストのみ | — |

- **必須**: このユニットが完了しないと開発開始できない
- **統合テストのみ**: コード実装は並行可能。エンドツーエンドの統合テストは Unit 1 完了後に実施

---

## 依存関係詳細

### Unit 1 → Unit 0（必須）

| 依存項目 | 利用元（Unit 1） | 提供元（Unit 0） |
|---|---|---|
| ResourceScanService | ResourceScannerLambda | src/shared/services/resource-scan-service.ts |
| OwnerDetectionService | ResourceScannerLambda | src/shared/services/owner-detection-service.ts |
| NotificationService | NotificationHandlerLambda | src/shared/services/notification-service.ts |
| DynamoDB ラッパー | ResourceScannerLambda / NotificationHandlerLambda | src/shared/dynamodb/index.ts |
| ResourceStateTable | ResourceScannerLambda（write） / NotificationHandlerLambda（read） | infra/ (DynamoDB) |
| 共通型定義 | 両 Lambda ハンドラー | src/shared/types/index.ts |
| EventBridge ルール | ResourceScannerLambda / NotificationHandlerLambda のトリガー | infra/ (EventBridge) |

### Unit 2 → Unit 0（必須）

| 依存項目 | 利用元（Unit 2） | 提供元（Unit 0） |
|---|---|---|
| NotificationService | SlackInteractionHandlerLambda / ResourceStopperDeleterLambda | src/shared/services/notification-service.ts |
| BackupService | ResourceStopperDeleterLambda | src/shared/services/backup-service.ts |
| ResourceOperationService | ResourceStopperDeleterLambda | src/shared/services/resource-operation-service.ts |
| ResourceScanService | ResourceStopperDeleterLambda（強制停止時スキャン） | src/shared/services/resource-scan-service.ts |
| DynamoDB ラッパー | 両 Lambda | src/shared/dynamodb/index.ts |
| ResourceStateTable / VotingStateTable / GracePeriodTable | 両 Lambda | infra/ (DynamoDB) |
| Slack クライアント / 署名検証 | SlackInteractionHandlerLambda | src/shared/slack-client/index.ts |
| Lambda Function URL | SlackInteractionHandlerLambda のトリガー | infra/ (Function URL) |
| EventBridge ルール（21:00） | ResourceStopperDeleterLambda のトリガー | infra/ (EventBridge) |
| 共通型定義 | 両 Lambda ハンドラー | src/shared/types/index.ts |

### Unit 2 → Unit 1（統合テストのみ）

| 依存項目 | 理由 |
|---|---|
| ResourceScannerLambda の DynamoDB 書き込み | SlackInteractionHandlerLambda が処理するリソースは ResourceScannerLambda がスキャンして DynamoDB に登録したデータ |
| NotificationHandlerLambda の Slack メッセージ | SlackInteractionHandlerLambda が受信するボタンクリックは NotificationHandlerLambda が送信したメッセージへのインタラクション |

**並行開発可能**: Unit 1 と Unit 2 のコード実装は独立して進められる。統合テスト（エンドツーエンド）は Unit 1 完了後に実施。

---

## Lambda 間通信パターン

```
[EventBridge]
  |
  +--[12:00-18:00 毎時00分]--> ResourceScannerLambda (Unit 1)
  |                           --> ResourceScanService (Unit 0)
  |                           --> DynamoDB write (Unit 0)
  |
  +--[12:00-18:00 毎時10分]--> NotificationHandlerLambda (Unit 1)
  |                           --> DynamoDB read (Unit 0)
  |                           --> NotificationService (Unit 0) --> Slack
  |
  +--[20:50]-------------> NotificationHandlerLambda (Unit 1)
  |                           --> NotificationService.sendForceStopWarning() (Unit 0)
  |
  +--[21:00]-------------> ResourceStopperDeleterLambda (Unit 2)
                              --> ResourceScanService (Unit 0)
                              --> ResourceOperationService (Unit 0)
                              --> NotificationService (Unit 0)

[Slack] --(HTTP POST)--> SlackInteractionHandlerLambda (Unit 2)
                            --> DynamoDB write (Unit 0)
                            --> Lambda.invoke --> ResourceStopperDeleterLambda (Unit 2)
                                                  --> BackupService (Unit 0)
                                                  --> ResourceOperationService (Unit 0)
                                                  --> NotificationService (Unit 0)
```

---

## 実装スケジュール（推奨）

```
Week 1    [Unit 0] Foundation
          src/shared/ 全ファイル + infra/ 全テーブル・ルール
          ↓ 完了後

Week 2    [Unit 1] ResourceScannerLambda + NotificationHandlerLambda  ←─並行─→  [Unit 2] SlackInteractionHandlerLambda + ResourceStopperDeleterLambda

          ↓ Unit 1 & 2 完了後

Week 3    統合テスト（US-001 / US-002 / US-003 / US-005 エンドツーエンド）
```

---

## 循環依存の排除

本プロジェクトには循環依存はない。

| ルール | 遵守状況 |
|---|---|
| Unit 0 は他ユニットを参照しない | OK — shared/ と infra/ は Lambda を参照しない |
| Unit 1 は Unit 2 を参照しない | OK — ResourceScannerLambda / NotificationHandlerLambda は他 Lambda を Invoke しない |
| Unit 2 は Unit 1 を直接 Invoke しない | OK — ResourceStopperDeleterLambda は Unit 0 の shared/ を呼ぶだけ |
