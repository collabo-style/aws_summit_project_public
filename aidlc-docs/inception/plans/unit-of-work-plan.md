# Unit of Work Plan
## AWS Resource Auto-Cleanup Service「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**Version**: 1.0  
**Date**: 2026-05-10  
**Phase**: INCEPTION — Units Generation

---

## コンテキストサマリー

- **プロジェクト**: Greenfield / Node.js TypeScript / Serverless / モノレポ
- **Lambda**: 4本（ResourceScanner / NotificationHandler / SlackInteractionHandler / ResourceStopperDeleter）
- **Shared**: 5サービス + 8スキャナー + 共通モジュール群
- **デモストーリー**: US-001 / US-002 / US-003 / US-005（4本、ハッカソン特化）
- **制約**: ハッカソン期間・MVP優先・デモ4シナリオを確実に動かす

---

## 計画チェックリスト

### Part 1: Planning
- [x] コンテキスト分析完了（Application Design 参照）
- [x] ユニット分解計画の質問作成（本ファイル）
- [x] ユーザー回答収集完了
- [x] 回答分析・曖昧性チェック
- [x] ユーザー承認取得

### Part 2: Generation
- [x] unit-of-work.md 生成
- [x] unit-of-work-dependency.md 生成
- [x] unit-of-work-story-map.md 生成
- [x] aidlc-state.md 完了マーク更新

---

## 分解候補の整理

Application Design で確定した構成をもとに、以下の分解候補が考えられます。

### 候補A: Lambda 1本ずつ（4ユニット）
```
Unit 1: ResourceScannerLambda     (US-001〜005 の前提スキャン)
Unit 2: NotificationHandlerLambda (全通知パターン)
Unit 3: SlackInteractionHandlerLambda (ボタン・投票受信)
Unit 4: ResourceStopperDeleterLambda (停止・削除・バックアップ・強制停止)
```
- 長所: コンポーネント境界と1:1。責務が明確。
- 短所: Shared modules がどのユニットに属するか曖昧。Lambda間の統合テストが各ユニット完了後にしかできない。

### 候補B: デモシナリオ1本ずつ（4ユニット）
```
Unit 1: 削除承認フロー (US-001: スキャン→通知→ボタン→停止削除)
Unit 2: タグ追加フロー (US-002: スキャン→通知→タグボタン)
Unit 3: 投票削除フロー (US-003: タイムアウト→投票→バックアップ→削除→謝罪)
Unit 4: 強制停止フロー (US-005: 20:50警告→21:00全停止→完了報告)
```
- 長所: デモシナリオと1:1なので「動くデモ」単位で進捗確認できる。ハッカソン向き。
- 短所: 各ユニットが複数 Lambda をまたぐ。共通コード（shared/）の重複実装リスク。

### 候補C: 基盤 + 機能グループ（3ユニット）
```
Unit 1: 基盤（shared/ + infra + DynamoDB + EventBridge設定）
Unit 2: スキャン・通知フロー（ResourceScannerLambda + NotificationHandlerLambda）
Unit 3: インタラクション・操作フロー（SlackInteractionHandlerLambda + ResourceStopperDeleterLambda）
```
- 長所: Shared を先行実装して後続ユニットの基盤を固められる。ユニット数が少なくハッカソンに現実的。
- 短所: Unit 2・3 がそれぞれ複数 Lambda をまたぐ。

---

## 設計質問

---

## Question 1
ユニット分解の方針をどうしますか？

ハッカソンの開発進め方と「動くデモ」の優先順位を踏まえて選んでください。

A) **Lambda ベース（候補A: 4ユニット）** — コンポーネント境界で分解。Shared modules は最初のユニットに含める
B) **デモシナリオベース（候補B: 4ユニット）** — US-001〜005 を1本ずつ縦割りで実装。デモ単位で「動く」を確認できる
C) **基盤 + 機能グループ（候補C: 3ユニット）** — Shared を先に固めてから 2つの機能グループで仕上げる
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 2
Shared modules（`src/shared/`）と Infrastructure（DynamoDB テーブル・EventBridge・Lambda Function URL 等）の扱いはどうしますか？

A) **独立した先行ユニット（Unit 0）として最初に実装** — 後続ユニットが共通コード・インフラ前提で開発できる。依存関係が明確になる
B) **最初の機能ユニットに含める** — ユニット数を増やさず、最初のユニット実装時に共通コードも合わせて作る
C) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## 回答方法

上記の `[Answer]:` タグに A / B / C / D のいずれかを記入してください。  
記入が完了したら「回答しました」とお知らせください。
