# Unit of Work Story Map
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10  
**Phase**: INCEPTION — Units Generation

---

## ストーリー × ユニット対応マトリクス

| ストーリー | Unit 0: Foundation | Unit 1: Scan & Notify | Unit 2: Interaction & Op | 優先度 |
|---|---|---|---|---|
| US-001: 削除承認 | インフラ・スキャナー・サービス群 | スキャン・削除確認通知 | ボタン受信・停止/削除実行 | Must Demo |
| US-002: タグ追加 | インフラ・スキャナー・サービス群 | スキャン・削除確認通知 | タグ追加ボタン受信・タグ付与 | Must Demo |
| US-003: 投票削除 | バックアップサービス・インフラ | 投票通知・謝罪通知・リマインド | 投票受信・バックアップ・削除 | Must Demo |
| US-005: 強制停止 | EventBridge 21:00 ルール・インフラ | 20:50 警告通知 | 強制停止実行・完了報告 | Must Demo |

> **注記**: US-004（コスト監視・予算アラート）は MVP スコープ外のため対象外。将来拡張として保留。

> **全ストーリーが Unit 0 に依存**。Unit 0 の完成がすべてのデモシナリオの前提条件。

---

## US-001: Slackボタンで削除承認（シナリオ1）

**デモ所要時間**: 約2分

| フロー段階 | 担当ユニット | 実装内容 |
|---|---|---|
| リソーススキャン（定時1時間前） | Unit 0 + Unit 1 | ResourceScanService が EC2 等を検出 → DynamoDB 書き込み |
| 削除確認通知送信 | Unit 1 | NotificationHandlerLambda → NotificationService → Slack（ボタン3種付き） |
| ボタンクリック受信 | Unit 2 | SlackInteractionHandlerLambda → 署名検証 → 「削除しといて」判定 |
| リソース停止・削除 | Unit 0 + Unit 2 | ResourceStopperDeleterLambda → ResourceOperationService |
| 完了通知 | Unit 0 + Unit 2 | NotificationService 経由で完了メッセージを送信 → Slack |

### 受け入れ基準カバレッジ

| シナリオ | カバー Unit | 検証ポイント |
|---|---|---|
| シナリオA: 定時前通知受信 | Unit 1 | ボタン3種付きメッセージが Slack に届く |
| シナリオB: 「削除しといて」選択 | Unit 2 | リソース削除 + 「消しといたで」メッセージ |
| シナリオC: 猶予期間指定 | Unit 2 | GracePeriodTable 登録 + 猶予確認メッセージ |

---

## US-002: Slackボタンでタグ追加（シナリオ2）

**デモ所要時間**: 約1分

| フロー段階 | 担当ユニット | 実装内容 |
|---|---|---|
| リソーススキャン | Unit 0 + Unit 1 | RDS 等を検出 → DynamoDB 書き込み |
| 削除確認通知送信 | Unit 1 | NotificationHandlerLambda → Slack（「タグつけといて」ボタン付き） |
| タグ追加ボタン受信 | Unit 2 | SlackInteractionHandlerLambda → 「タグつけといて」判定 |
| AutoCleanup=skip タグ付与 | Unit 0 + Unit 2 | ResourceStopperDeleterLambda → ResourceOperationService.addTag() |
| 完了通知 | Unit 0 + Unit 2 | NotificationService 経由でタグ追加完了メッセージを送信 → Slack |
| 次回スキャン除外確認 | Unit 0 + Unit 1 | ResourceScanService が AutoCleanup=skip を除外 |

### 受け入れ基準カバレッジ

| シナリオ | カバー Unit | 検証ポイント |
|---|---|---|
| シナリオA: タグ追加実行 | Unit 2 | AutoCleanup=skip タグ付与 + 「タグつけといたで」メッセージ |
| シナリオB: 次回スキャン除外 | Unit 1 | タグ付きリソースが通知対象に含まれない |

---

## US-003: チーム投票による削除（シナリオ3）

**デモ所要時間**: 約3分

| フロー段階 | 担当ユニット | 実装内容 |
|---|---|---|
| 24時間タイムアウト検出 | Unit 1 | NotificationHandlerLambda が未反応リソースを判定 |
| 投票通知送信（@developers） | Unit 0 + Unit 1 | NotificationService.sendVotingRequest() → Slack |
| 絵文字リアクション受信 | Unit 2 | SlackInteractionHandlerLambda → VotingStateTable 更新（vote++ ） |
| 5票達成 → 削除 Invoke | Unit 2 | SlackInteractionHandlerLambda → ResourceStopperDeleterLambda Invoke |
| バックアップ作成 | Unit 0 + Unit 2 | BackupService.createBackup()（AMI/スナップショット） |
| バックアップ失敗 → 削除ブロック | Unit 0 + Unit 2 | BackupService 失敗時に ResourceStopperDeleterLambda が中断 |
| リソース削除 | Unit 0 + Unit 2 | ResourceOperationService.deleteResource() |
| 謝罪メッセージ投稿 | Unit 0 + Unit 2 | NotificationService.sendApologyMessage() → Slack |
| バックアップ情報通知（日次） | Unit 0 + Unit 1 | NotificationHandlerLambda → NotificationService.sendBackupInfo() |

### 受け入れ基準カバレッジ

| シナリオ | カバー Unit | 検証ポイント |
|---|---|---|
| シナリオA: 投票開始通知 | Unit 1 | @developers メンション付き投票メッセージ |
| シナリオB: 5票で削除実行 | Unit 2 | バックアップ作成後にリソース削除 |
| シナリオC: 謝罪メッセージ | Unit 2 | 削除完了後に謝罪メッセージ投稿 |
| シナリオD: バックアップ失敗保護 | Unit 2 | バックアップ失敗時に削除中断 |
| シナリオE: バックアップ情報通知 | Unit 1 | 所有者に日次でバックアップ場所を通知 |

---

## US-005: 21:00 全リソース強制停止（シナリオ4）

**デモ所要時間**: 約1分

| フロー段階 | 担当ユニット | 実装内容 |
|---|---|---|
| 20:50 警告通知 | Unit 0 + Unit 1 | EventBridge 20:50 → NotificationHandlerLambda → NotificationService.sendForceStopWarning() |
| 21:00 強制停止起動 | Unit 0 | EventBridge 21:00 → ResourceStopperDeleterLambda（インフラ定義） |
| 対象リソーススキャン | Unit 0 + Unit 2 | ResourceScanService.scanAndFilter()（AutoCleanup=skip 除外） |
| 全リソース停止 | Unit 0 + Unit 2 | ResourceOperationService.forceStopAll() |
| 完了報告（メンションなし） | Unit 0 + Unit 2 | NotificationService.sendForceStopComplete()（停止一覧付き） |

### 受け入れ基準カバレッジ

| シナリオ | カバー Unit | 検証ポイント |
|---|---|---|
| シナリオA: 20:50 最終確認通知 | Unit 1 | メンションなしの警告メッセージ |
| シナリオB: 21:00 全リソース停止 | Unit 2 | AutoCleanup=skip なし全リソースを停止 |
| シナリオC: 停止完了報告 | Unit 2 | 件数・リスト付きのメンションなしメッセージ |

---

## 全ストーリー要約

| ストーリー | Unit 0 | Unit 1 | Unit 2 | デモ動作確認タイミング |
|---|---|---|---|---|
| US-001 削除承認 | インフラ・スキャナー・サービス | スキャン + 通知 | ボタン受信 + 操作 | Unit 1 + 2 完了後 |
| US-002 タグ追加 | インフラ・スキャナー・サービス | スキャン + 通知 | ボタン受信 + タグ追加 | Unit 1 + 2 完了後 |
| US-003 投票削除 | バックアップサービス・インフラ | 投票通知 + リマインド | 投票 + バックアップ + 削除 | Unit 1 + 2 完了後 |
| US-005 強制停止 | EventBridge 21:00 ルール | 20:50 警告通知 | 強制停止 + 報告 | Unit 1 + 2 完了後 |

**デモ全シナリオ動作確認**: Unit 0 + Unit 1 + Unit 2 の完成後に統合テストで実施
