# AWS Resource Auto-Cleanup Service
## 「お母さん代わりにdeleteしておくからね！？」
**Theme**: 人をダメにするサービス

**AWS Summit Japan 2026 AI-DLC ハッカソン 応募作品**

---

## サービス概要

開発環境に放置された AWS リソースを自動検知・削除し、やらかした開発者に代わって社内へ謝罪まで代行する、開発者を甘やかすことに特化したサービス。

「脳死でインスタンスを立てても勝手に片付けてくれる」という究極の開発体験を提供し、コスト最適化と運用負荷削減を両立する。**開発環境専用**。

---

## テーマ：人をダメにするサービス

リソース管理の心配から開発者を完全に解放し、創造的な作業に集中できる環境を提供する。  
各開発者には心配性な「おかん」キャラクターが声をかけてくれ、リソース管理から社内人間関係の維持まで代行してくれる。

---

## 開発手法

[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) が提供する **AI-DLC（AI-Driven Lifecycle）** ワークフローを用いて Inception フェーズを実施した。

- ワークフロー設定: [CLAUDE.md](CLAUDE.md)（AI-DLC の設定ファイル）
- 現在のフェーズ: **Inception 完了**（書類審査提出時点）

---

## ドキュメント構成（審査対象成果物）

| ドキュメント | 内容 |
|---|---|
| [要件定義](aidlc-docs/inception/requirements/requirements-document.md) | 機能要件・非機能要件・スコープ定義 |
| [ペルソナ](aidlc-docs/inception/user-stories/personas.md) | ターゲットユーザー像 |
| [おかんキャラクター設計ガイド](aidlc-docs/inception/user-stories/okan-character-guide.md) | おかんキャラのトーン・口調・呼びかけのルール |
| [ユーザーストーリー](aidlc-docs/inception/user-stories/stories.md) | ユースケースと受入基準 |
| [アプリケーション設計（統合版）](aidlc-docs/inception/application-design/application-design.md) | アーキテクチャ全体像 |
| [コンポーネント詳細](aidlc-docs/inception/application-design/components.md) | 各コンポーネントの責務 |
| [メソッド定義](aidlc-docs/inception/application-design/component-methods.md) | コンポーネントのメソッド一覧 |
| [サービス層詳細](aidlc-docs/inception/application-design/services.md) | サービス層の設計 |
| [依存関係](aidlc-docs/inception/application-design/component-dependency.md) | コンポーネント間の依存関係 |
| [Unit of Work 計画](aidlc-docs/inception/application-design/unit-of-work.md) | 実装単位の分解計画 |
| [Unit 依存関係](aidlc-docs/inception/application-design/unit-of-work-dependency.md) | Unit 間の依存関係 |
| [Unit ストーリー対応](aidlc-docs/inception/application-design/unit-of-work-story-map.md) | Unit とユーザーストーリーの対応表 |

> **注記**: `aidlc-docs/inception/plans/` は AI-DLC ワークフローの作業計画ファイルであり、審査対象外です。

---

## 審査員の方へ

以下の順序で読み進めることを推奨します。

1. **[要件定義](aidlc-docs/inception/requirements/requirements-document.md)** — サービスの目的・スコープ・機能要件を把握する
2. **[ペルソナ](aidlc-docs/inception/user-stories/personas.md)** — 誰のためのサービスかを理解する
3. **[ユーザーストーリー](aidlc-docs/inception/user-stories/stories.md)** — 具体的なユースケースと価値を確認する
4. **[アプリケーション設計（統合版）](aidlc-docs/inception/application-design/application-design.md)** — アーキテクチャ全体像を把握する
5. **[Unit of Work 計画](aidlc-docs/inception/application-design/unit-of-work.md)** — 実装単位への分解と優先順位を確認する

※ おかんキャラクターのトーン設計は okan-character-guide.md にまとめています（補足資料）

---

## 技術スタック

- **ランタイム**: Node.js / TypeScript
- **対象クラウド**: AWS
- **監視対象リソース**: EC2, RDS, EBS, Lambda, S3, ECS, EKS, ElastiCache など
