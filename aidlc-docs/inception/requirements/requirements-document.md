# Requirements Document
## AWS Resource Auto-Cleanup Service (人をダメにするサービス)

**Version**: 2.1  
**Date**: 2026-05-10  
**Target Event**: AWS Summit Japan 2026 Hackathon  
**Project Type**: Greenfield  
**Tech Stack**: Node.js/TypeScript

---

## 1. Executive Summary

### 1.1 Project Vision
開発環境限定で、開発者がAWSリソース管理を一切気にしなくてよい世界を実現する。「脳死でインスタンスを立てても勝手に片付けてくれ、消し忘れた際には社内へ代わりにおかんが謝罪し人間関係のケアまで完了しておいてくれる」という究極の楽さを提供し、開発環境のコスト最適化と運用負荷削減を両立する。

**重要**: このサービスは開発環境専用です。本番環境では使用しません。

### 1.2 Core Concept
**"人をダメにするサービス"**

リソース管理の心配から開発者を完全に解放し、創造的な作業に集中できる環境を提供する。やらかしても社内への謝罪まで代行してくれるため、無責任な開発が可能となる世界を実現する。

**実装アプローチ**: 
各開発者に心配性な「おかん」キャラクターが声をかけてくれ、リソース管理と人間関係維持サポートまで行ってくれる。

※ おかんキャラクターのトーン設計は aidlc-docs/inception/user-stories/okan-character-guide.md 参照

### 1.3 Target Users
- テスト環境でリソースを立てたまま忘れてしまう開発者
- 開発環境のコスト管理に悩むチームリーダー
- リソース放置問題を抱える開発組織

---

## 2. Functional Requirements

### 2.1 リソース検知と管理

#### FR-001: 監視対象リソース
**Priority**: MUST  
**Description**: 以下のAWSリソースタイプを監視対象とする

**対象リソース**:
- EC2インスタンス
- RDS（データベースインスタンス）
- EBS（ボリューム）
- Lambda関数
- S3バケット
- ECS（タスク、サービス）
- EKS（クラスター）
- ElastiCache

**拡張性**: 
設定ファイルで監視対象リソースタイプを追加可能な設計とする。

**Acceptance Criteria**:
- すべてのリソースタイプについて、AWS APIから情報を取得できる
- リソースの作成日時、タグ情報を取得できる
- 新しいリソースタイプを追加する際、コアロジックの変更が不要

---

#### FR-002: リソース検知とタグ管理
**Priority**: MUST  
**Description**: リソースが存在している時点で検知対象とし、タグで例外管理を行う

**タグ管理**:
- `AutoCleanup=skip`: 監視対象外（通知も停止も行わない）
- タグなし: 通常フロー（通知 → 停止 → 削除）

**検知対象**:
- タグが設定されていないすべてのリソース（起動中・停止中を問わず）
- 定時前に起動していたリソースには削除確認通知を送信

**Acceptance Criteria**:
- すべての対象リソースを検知できる
- タグベースの例外処理が正しく動作する
- 停止中のリソースも検知対象に含まれる
- 定時前起動リソースへの通知が送信される

---

#### FR-003: チェックスケジュール
**Priority**: MUST  
**Description**: ユーザーごとに定時を設定可能とし、定時に基づいてチェックを実行

**設定項目**:
- 定時時刻: ユーザーごとに設定（デフォルト: 18:00）
- 通知タイミング: 定時の1時間前、10分前（毎時00分のスキャン時に判定）
- 強制停止時刻: 21:00（すべてのリソースを強制停止）

**スケジューリング設計**:
- EventBridgeで12:00-18:00の毎時00分にResourceScannerLambdaを起動
- EventBridgeで12:00-18:00の毎時10分にNotificationHandlerLambdaを起動（DynamoDB書き込み競合防止）
- DynamoDBから該当時刻のユーザーを抽出
- 該当ユーザーのリソースのみチェック
- これにより、ユーザーの定時外に通知が送られることを防ぐ

**Acceptance Criteria**:
- ユーザーごとに定時を設定できる
- EventBridgeで1時間ごとにスケジュール実行される
- ユーザーの定時外に通知が送られない

---

### 2.2 Slack通知と削除フロー

#### FR-004: 削除確認通知
**Priority**: MUST  
**Description**: リソースの所有者にパブリックチャンネルで削除確認通知を送信

**通知内容**:
- リソースタイプ・リソースID・リソース名（Name タグ）
- リージョン
- 作成日時・最終状態変更時刻（リソースタイプにより異なる: EC2=LaunchTime, Lambda=LastModified 等）
- 削除確認メッセージ
- アクションボタン:
  - 「削除しといて」
  - 「タグつけといて」
  - 「後で消すって〈猶予期間指定〉」（2時間後、1日後、3日後等）

**通知方法**:
- パブリックチャンネルで本人にメンション

**所有者特定**:
- CloudTrailからCreateEventの実行ユーザーを取得
- 3ヶ月以上前のリソースで所有者不明の場合、@developersにエスカレーション

**Acceptance Criteria**:
- リソースの所有者をCloudTrailから特定できる
- パブリックチャンネルで本人にメンション付きメッセージを送信できる
- ボタンクリックでインタラクションを受け取れる
- タグ追加ボタンで`AutoCleanup=skip`タグを設定できる

---

#### FR-005: 削除承認と猶予申請
**Priority**: MUST  
**Description**: 所有者が削除を承認、または猶予期間を指定できる

**アクション**:
1. 「削除しといて」ボタン: 停止と削除を実行
2. 「タグつけといて」ボタン: `AutoCleanup=skip`タグを追加
3. 猶予期間指定: 指定期間後にリソースが残っていたら再リマインド

**Acceptance Criteria**:
- ボタンクリックで停止と削除が実行される
- 猶予期間を任意指定できる（時間単位、日単位）
- 猶予期間終了後にリソースが残っていたら再リマインドされる
- タグ追加ボタンでリソースにタグを設定できる
- 停止・削除履歴を記録できる

---

#### FR-006: 投票システム
**Priority**: MUST  
**Description**: 本人が不在の場合、チーム投票で削除可否を決定

**投票フロー**:
1. 本人が24時間反応しない
2. パブリックチャンネルで@developersにメンションして投票を呼びかけ
3. チームメンバーが絵文字リアクションで投票
4. 5票で削除実行
5. 削除後、本人の母として謝罪メッセージを代理投稿

**Acceptance Criteria**:
- 本人の反応有無を判定できる
- パブリックチャンネルで@developersにメンション付き投票メッセージを投稿できる
- リアクション数をカウントできる
- 5票に達したら自動的に削除プロセスに移行
- 本人の母として謝罪メッセージを代理投稿できる

---

#### FR-007: バックアップ機能
**Priority**: MUST  
**Description**: 投票による削除の場合、必ずバックアップを取得

**バックアップ対象**:
- EC2: AMI作成
- RDS: スナップショット作成
- EBS: スナップショット作成
- S3: バージョニング有効化またはバックアップバケットにコピー
- その他: 設定情報をJSON/YAMLで保存

**Acceptance Criteria**:
- 削除前に必ずバックアップが完了する
- バックアップ失敗時は削除を中止する
- バックアップの保存場所と期間を設定できる（デフォルト30日）

---

#### FR-008: リマインド通知
**Priority**: MUST  
**Description**: 本人が反応するまで、パブリックチャンネルで状況に応じたリマインドを送信

**リマインドパターン**:
1. 削除予定リマインド: 本人が反応するまで日次で送信
2. バックアップ確認リマインド: 投票削除後、バックアップ情報を日次で通知
3. 強制停止リマインド: 21:00の強制停止前に最終確認

**Acceptance Criteria**:
- 本人が反応するまで毎日通知を送信
- リマインド回数を記録
- 本人が反応したらリマインド停止
- 「バックアップを消しといて」ボタンで完全削除できる

---

> **注記**: FR-009・FR-010 はコスト監視・通知機能として設計されたが、MVP スコープ外に変更。将来拡張として保留。

#### FR-011: 強制停止
**Priority**: MUST  
**Description**: 21:00にすべてのリソースを強制停止

**フロー**:
1. 20:50にパブリックチャンネルで最終確認通知（メンションなし）
2. 21:00に`AutoCleanup=skip`タグのないすべてのリソースを強制停止
3. パブリックチャンネルに停止完了メッセージを投稿

**Acceptance Criteria**:
- 21:00に確実に停止が実行される
- 停止前にパブリックチャンネルで通知が送信される
- 停止後にパブリックチャンネルにメッセージが投稿される
- 停止完了メッセージはメンションなしで投稿される

---

## 3. Non-Functional Requirements

### 3.1 Performance

#### NFR-001: スケーラビリティ
**Priority**: SHOULD  
**Description**: 1,000リソースまで監視可能

**Acceptance Criteria**:
- 1,000リソースのチェックを10分以内に完了
- API Rate Limitに抵触しない

---

#### NFR-002: 可用性
**Priority**: SHOULD  
**Description**: 99%以上の稼働率

**Acceptance Criteria**:
- チェック失敗時の自動リトライ
- エラー時のアラート通知

---

### 3.2 Security

#### NFR-003: 最小権限の原則
**Priority**: MUST  
**Description**: IAMロールは必要最小限の権限のみを付与

**IAM構成**:
- 単一のIAMロール: `ResourceCleanupServiceRole`
- 権限: 開発環境のリソース読み取り・停止・削除・バックアップ
- CloudTrail読み取り権限
- スコープ: 開発環境のみ（タグ `Environment=dev` で制限）

**Acceptance Criteria**:
- IAMポリシーが定義されている
- 開発環境のみにアクセスできる
- 本番環境へのアクセスは完全にブロック

---

#### NFR-004: 監査ログ
**Priority**: MUST  
**Description**: すべての削除操作を記録

**Acceptance Criteria**:
- 削除実行日時、リソースID、実行理由を記録
- CloudWatch LogsまたはS3に保存
- 最低90日間保持

---

### 3.3 Usability

#### NFR-005: Slack通知の可読性
**Priority**: MUST  
**Description**: 通知メッセージは分かりやすく、アクションが明確

**Acceptance Criteria**:
- リソース情報が一目で分かる
- ボタンのラベルが明確
- 絵文字やフォーマットで視認性向上

---

### 3.4 Maintainability

#### NFR-006: 設定の柔軟性
**Priority**: MUST  
**Description**: ユーザーごとに設定をカスタマイズ可能

**カスタマイズ可能な設定**:
- 定時時刻（デフォルト: 18:00）
- 通知タイミング
- 猶予期間のデフォルト値
- 通知チャンネル
- 強制停止時刻（デフォルト: 21:00）

**設定方法**:
- 環境変数またはSSM Parameter Store
- ユーザーごとの設定はDynamoDB

**Acceptance Criteria**:
- コード変更なしで設定変更可能
- ユーザーごとに異なる設定を適用できる
- 設定変更が即座に反映される

---

## 4. Technical Architecture

### 4.1 アーキテクチャ: サーバーレス

**構成**:
```
【フロー①: スケジュール起動による通知送信】

EventBridge (Scheduler - 12:00-18:00 毎時00分)
  ↓
Lambda (Resource Scanner)    ← スキャン・通知タイミング判定・DynamoDB 書き込み
  ↓
DynamoDB (Resource State, User Settings)

EventBridge (Scheduler - 12:00-18:00 毎時10分)
  ↓
Lambda (Notification Handler)  ← DynamoDB から通知フラグを読み取り Slack 通知送信
  ↓
Slack API

【フロー②: Slack ユーザーインタラクションからの操作実行】

Slack (ボタン押下 / 絵文字リアクション)
  ↓ (HTTP POST to Lambda Function URL)
Lambda (Slack Interaction Handler)  ← 署名検証・ボタン/投票の振り分け
  ↓
Lambda (Resource Stopper/Deleter)  ← リソース停止・削除・バックアップ

※ 詳細なアーキテクチャは application-design.md §3 を参照
```

**主要コンポーネント**:
1. Resource Scanner Lambda: リソースをスキャンして検知、通知タイミング判定、CloudTrailから所有者特定
2. Notification Handler Lambda: Slack通知を送信
3. Slack Interaction Handler Lambda: ボタンクリック、投票、タグ追加を処理
4. Resource Stopper/Deleter Lambda: リソース停止・削除とバックアップ
5. DynamoDB: リソース状態、ユーザー設定、猶予期間、投票状況を管理
6. EventBridge: スケジュール実行（ResourceScanner: 毎時00分 / NotificationHandler: 毎時10分）

---

### 4.2 技術スタック: Node.js/TypeScript

**主要ライブラリ**:
- `@aws-sdk/client-*`: AWS SDK v3
- `@slack/bolt`: Slack Bolt Framework
- `@aws-lambda-powertools/typescript`: Lambda開発支援
- `vitest`: テストフレームワーク

**詳細比較**: `tech-stack-comparison.md` を参照

---

### 4.3 IAM構成

**MVP構成**:
- 単一のIAMロール: `ResourceCleanupServiceRole`
- 権限: 開発環境のEC2, RDS, EBS, Lambda, S3, ECS, EKS, ElastiCacheの読み取り・停止・削除・バックアップ
- CloudTrail読み取り権限
- スコープ: 開発環境のみ（タグ `Environment=dev` で制限）

---

## 5. MVP Scope

### 5.1 MVP機能

**含まれる機能**:
- 全リソースタイプの検知
- CloudTrailから所有者特定
- タグ管理（`AutoCleanup=skip`）
- パブリックチャンネルでのSlack通知
- 削除承認と猶予申請
- タグ追加ボタン
- 投票システム
- 謝罪メッセージ代理投稿
- 投票による削除時のバックアップ機能
- リマインド通知
- 定時の個人設定
- 21:00強制停止
- 動的スケジューリング（12:00-18:00）

---

### 5.2 デモシナリオ

**シナリオ1: 削除承認**
1. 開発者がEC2インスタンスを起動
2. 定時前にパブリックチャンネルで削除確認通知
3. 「削除しといて」ボタンをクリック
4. 停止と削除を実行

**シナリオ2: タグ追加**
1. 開発者がRDSインスタンスを起動
2. パブリックチャンネルで削除確認通知
3. 「タグつけといて」ボタンをクリック
4. `AutoCleanup=skip`タグが追加され、以降通知されない

**シナリオ3: 投票削除**
1. 開発者がEC2インスタンスを起動して長期休暇
2. パブリックチャンネルで削除確認通知に反応なし
3. パブリックチャンネルで@developersにメンションして投票開始
4. 5票で削除実行
5. 本人の母として謝罪メッセージを代理投稿
6. バックアップ情報を本人に通知

**シナリオ4: 強制停止**
1. 20:50にパブリックチャンネルで最終確認通知
2. 21:00にすべてのリソースを強制停止
3. パブリックチャンネルに停止完了メッセージ

---

## 6. Out of Scope

以下は将来的な拡張として検討:
- Webダッシュボード
- 週次/月次レポート機能
- 複数AWSアカウント対応
- カスタム判定ルール
- AIによる自動判定
- 復元ワークフロー
- 自動復元機能
- コスト監視・通知


**明示的に対象外**:
- Slack以外の通知チャネル

---

## 7. Assumptions and Constraints

### 7.1 Assumptions
- Slackワークスペースが利用可能
- AWS開発環境へのアクセス権限がある
- CloudTrailが有効化されている
- リソース作成イベントが3ヶ月以内

### 7.2 Constraints
- ハッカソン期間: 限られた開発時間
- MVP優先: 完璧よりも動くプロトタイプ
- コスト制約: 無料枠内での実装を推奨
- 開発環境専用: 本番環境では使用しない

---

## 8. Success Criteria

### 8.1 ハッカソン成功基準
- デモで4つのシナリオを実演できる
- 「人をダメにする」コンセプトが伝わる
- 実用性とユーモアのバランスが取れている
- 技術的に実装可能であることを証明

### 8.2 技術的成功基準
- 全リソースタイプの検知が動作する
- CloudTrailから所有者特定できる
- Slack通知が正しく送信される
- 投票システムが動作する
- タグ追加機能が動作する
- バックアップが正しく作成される
- 動的スケジューリングが動作する
- エラーハンドリングが適切

---

## 9. Risks and Mitigations

### 9.1 リスク: API Rate Limit
**Impact**: High  
**Probability**: Medium  
**Mitigation**: 
- CloudTrail LookupEvents: ResourceStateTable による ownerId キャッシュで既存リソースの CloudTrail 呼び出しを回避（新規リソースのみ CloudTrail を叩く）
- バッチ処理でAPI呼び出しを最適化
- Exponential Backoffでリトライ（詳細は Functional Design で定義）
- 必要に応じてAPI呼び出し頻度を調整

### 9.2 リスク: 誤削除
**Impact**: High  
**Probability**: Low  
**Mitigation**: 
- 投票削除時は必ずバックアップ
- 削除前に複数回確認
- 削除履歴を記録
- 復元手順をドキュメント化
- 自動復元機能も検討（MVP外・将来拡張）

### 9.3 リスク: Slack API制限
**Impact**: Medium  
**Probability**: Low  
**Mitigation**: 
- メッセージ送信頻度を制限
- バッチ通知を検討
- エラー時のリトライ機能

### 9.4 リスク: CloudTrail所有者特定の失敗
**Impact**: Medium  
**Probability**: Medium  
**Mitigation**: 
- 3ヶ月以上前のリソースは所有者不明として扱う
- @developersにエスカレーション
- フォールバック: タグベースの所有者特定も検討

---

## 10. Approval

このRequirements Documentは、以下の内容を含みます:
- 開発環境専用サービス
- 人をダメにするコンセプト
- 全リソースタイプの監視
- タグ管理（`AutoCleanup=skip`）
- CloudTrailから所有者特定
- ユーザーごとの定時設定
- 動的スケジューリング（12:00-18:00）
- 21:00強制停止
- パブリックチャンネルでのSlack通知と削除フロー
- タグ追加ボタン
- 投票システムと謝罪メッセージ代理投稿
- バックアップ機能
- リマインド通知
- TypeScript技術スタック
- サーバーレスアーキテクチャ
- 開発環境専用IAM構成
- 気が利くおかん
- 気にかけてくれるおかん
- 代わりに謝ってくれるおかん
- ありがとうおかん

---

**Document Status**: Draft  
**Requires Approval**: Yes
