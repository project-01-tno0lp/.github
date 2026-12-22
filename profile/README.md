<!--
12/22反映用のローカル草案（2026-12-20作成）。公開未承認。
Organizationプロフィール用READMEの配置先・現在のリポジトリの実在と公開範囲を確認する。
公開前に、最新設計の承認条件・公開可否・進捗、図の意味と機密情報を再確認し、表示日付を更新する。
画像URLと運用者用詳細設計へのリンクは反映後の予定パス。infra側の図・文書を先に配置し、派生資料に残るローカル向け参照とアーカイブへのリンクを公開用に見直し、全リンクの表示を確認する。
実装済みと設計段階、将来構想の表記を維持する。SRAは目標構成案として掲載。未解決事項・独立レビューの扱いは承認前に確認。
-->

# project-01 | AWS AI駆動開発・運用ガバナンス基盤

**― 品質管理・安全性検証・変更分析・監査証跡 ―**

> 新名称・副題は今後の改訂方針を含みます。掲載する設計・機能は現行v1.3案に基づき、ECSアプリの機能追加・設計変更は別途予定しています。

AWSを活用したAI駆動開発・運用ガバナンス基盤の設計・構築を通じて、要件定義から設計、実装、テスト、デプロイ、運用までの一連の工程を対象とした、企業環境にも応用可能な開発・運用モデルの実現を目指しています。

AIによる開発・運用の自動化を積極的に推進しながら、品質管理、安全性検証、変更影響分析、監査証跡、権限管理、費用管理の仕組みを整備し、安全性と保守性を備えた半自律的な開発・運用を目指します。

人間は重要な設計判断と最終承認を担い、システムは定型処理と安全制御を実行し、AIは分析・提案・実装・検証を支援するという方針で開発を進めています。

現在は要件定義・設計フェーズにあり、段階的な実装と検証を予定しています。

**現在はフェーズ0（基盤の整備）の途中です。v1.3の設計案を確認しながら学習を進めています。掲載している図は今後の構成を示したもので、すべての機能が実装済みというわけではありません。**

## 全体アーキテクチャ

[![AWS全体構成（v1.3目標構成案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/architecture-overview.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/architecture-overview.svg)

AWS Organizationsを活用し、管理・ワークロード・ログ保管専用・セキュリティ専用の4アカウント構成を目指します。コストを抑えるため、時間課金の実行環境は必要なときだけ構築し、検証後に撤去する方針です。

フェーズ0〜6ではECSとAmazon Bedrockを中心とした実行環境を構築し、フェーズ7ではEKSと自前GPU推論へ発展させる計画です。

## AI駆動開発の体制

[![AI駆動開発体制と稼働時のアプリAI（v1.3構成案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/team-overview.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/team-overview.svg)

| 担当 | 役割 |
|---|---|
| 運用者 | 目的・要件・予算の決定、承認、検証、改善 |
| Claude / ChatGPT | 要件・設計の検討、規約に従った設計レビュー、運用者向け資料 |
| Claude Code | チーム単位で詳細設計・実装・テストを担当 |
| Codex | 別ベンダーによる独立レビュー（規約に従う） |
| GitHub Actions | 決定論的な検査、承認条件と変更の反映 |

開発を担当するAIと、アプリの中で動くAIは別々に管理します。インフラとアプリの開発チームは直接やり取りせず、GitHub IssueやPRなどを通じて連携します。依頼や判断の経緯を後から確認できるようにするためです。アプリ側の開発チームの詳細は、着手時に決める予定です。

## 人間の承認を組み込んだCI/CD

[![AWSへの変更反映・承認フロー（設計案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/approval-flow.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/approval-flow.svg)

- AIが変更案とPRを作成し、自動検査や別の担当者によるレビューを受けます。
- マージとAWSへの反映は、それぞれ運用者が承認します。
- 承認なしに変更を反映できないよう、GitHubのRulesets・EnvironmentsとAWSのOIDC認証・IAMを組み合わせる設計です。
- 開発環境はDevContainerで分け、必要な権限だけを付与します。秘密情報の検査や外部への投稿制限も設けます。

## セキュリティ・費用・運用

[![多層防御（v1.3設計案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/threat-defense.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/threat-defense.svg)

| 領域 | 設計の重点 |
|---|---|
| セキュリティ | IAM、SCP、RCP（導入計画）、権限分離、監査ログ、脆弱性検査 |
| FinOps | 予算・費用予約と精算・利用上限・緊急停止・削除忘れ検知 |
| AI品質 | 入出力の検査、ツール権限の制約、構造化出力、評価と証跡 |
| 運用 | 監視、インシデント対応、バックアップ・復元、復旧訓練 |

一部のセキュリティサービスは採用を検討中です。予算内に収まるか、権限制限や緊急停止・復旧が意図どおりに動くかについても、今後検証する予定です。

### セキュリティ参照アーキテクチャ（SRA）

[![project-01 セキュリティ参照アーキテクチャ（SRA・目標構成案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/project-01-SRA.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/project-01-SRA.svg)

AWSの[Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/architecture.html)を参考に、project-01の4アカウント構成と、主要な10のセキュリティ対策・要件・検証方法を整理した独自の図です。v1.3の目標構成案であり、AWSの公式構成図や実装済みの環境を示すものではありません。GuardDutyの採否、費用、実環境での有効性は今後確認します。図の素材・出典は [素材に関する注記](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/ASSET-NOTICE.md) にまとめています。


## アプリケーションと将来拡張

[![ECS上のアプリケーション構成案](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/ecs-app-runtime.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/ecs-app-runtime.svg)

アプリの主な機能は、Terraformの変更レビュー、AWS設計のレビュー、障害対応手順書（Runbook）の生成です。AIは分析・説明・修正案などを担当し、ツールの実行や処理の振り分けはコードで制御します。AIが提案した修正をそのままAWSへ適用することはありません。

### フェーズ7：EKS・自前GPU推論

[![EKSとGPU推論（将来構成案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/eks-app-runtime.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/eks-app-runtime.svg)

将来はEKS上で、アプリやMCPサーバーをCPUノードに、vLLMなどの推論サーバーをGPUノードに配置する計画です。AIゲートウェイを通じてBedrockと自前の推論環境を切り替え、品質・速度・費用・運用負担を比較します。モデルはS3に保管し、読み込み方は詳細設計時に検証します。EKSの権限分離、通信制限、監視、費用管理も強化する予定です。

フェーズ7完了後にはAIレッドチーミングと継続的セキュリティ検証を検討します。検証専用環境、権限・費用・時間の制御、人間の承認を条件とします。

## 反復型の開発と学習

[![設計・実装・検証からの改善サイクル](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/improvement-cycle.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/improvement-cycle.svg)

設計 → 学習 → 実装 → 検証 → 問題・改善点の発見 → 原因の確認 → 設計改善を繰り返します。AIの出力をそのまま採用せず、公式仕様の確認、テスト、レビュー、判断根拠を記録します。

## 技術スタック（採用済み・導入計画を含む）

| 分野 | 技術 |
|---|---|
| IaC・開発 | Terraform、GitHub、GitHub Actions、Docker、DevContainer |
| AWS基盤 | Organizations、IAM、VPC、ALB、ECS、ECR、S3、RDS、DynamoDB |
| AI・アプリ | Python、FastAPI、Amazon Bedrock、Strands Agents SDK、Step Functions、Lambda |
| セキュリティ・運用 | SCP、RCP、CloudTrail、CloudWatch、AWS Config、Security Hub、Budgets |
| 将来拡張 | EKS、Kubernetes、MCP、AIゲートウェイ、vLLM、GPU推論 |

## 設計書とリポジトリ

| 資料 | 内容 |
|---|---|
| [要件定義書（運用者用）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/requirements-standard.md) | 機能・非機能・制約・フェーズ計画 |
| [基本設計書（運用者用）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/basic-design-standard.md) | システム構成・技術・安全条件・運用 |
| [運用者用詳細設計資料（索引）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/detailed-design/00_%E7%B4%A2%E5%BC%95%E3%83%BB%E4%BD%9C%E6%88%90%E7%AF%84%E5%9B%B2.md) | 既存コードの学習版・未実装範囲の準備版 |
| [aws-infra-01](https://github.com/project-01-tno0lp/aws-infra-01) | AWS基盤・Terraform・CI/CD・設計の正本・ADR |
| [aws-app-01](https://github.com/project-01-tno0lp/aws-app-01) | アプリケーション・AIエージェント・API・画面（予定を含む） |

運用者向けの資料は、正式な設計書を読みやすく整理したものです。正式な詳細設計が進むたびに内容を照らし合わせ、資料も更新していきます。

## ロードマップ

| フェーズ | 内容 | 状況 |
|---|---|---|
| 0 | 組織・権限・予算・CI/CD・開発環境 | 整備途中。一部Terraform・CI等のコードあり |
| 1a | ECS・アプリ・DBの最小構成 | 設計案 |
| 1b | CI品質検査・AIレビュー・評価 | 設計案 |
| 2a〜2b | AIの役割・コア3機能 | 設計案 |
| 3 | 自律監視・改善提案 | 設計案 |
| 4a | 組織の守り・検知・インシデント対応 | 設計案 |
| 4b | 本番相当の対策・復元検証 | 設計案 |
| 5a〜5b | ダッシュボード・外部連携 | 設計案 |
| 6 | リリース・本番相当構成の確認 | 設計案 |
| 7 | EKS・MCP・AIゲートウェイ・GPU推論 | 将来拡張 |
| 7完了後 | AIレッドチーミング・継続的セキュリティ検証 | 将来拡張 |

2026-12-20時点の計画と手元の作業状況です。実際のAWS上での動作確認や設計の最終承認は、別途行います。最新の実装状況、判断の経緯、証跡は [aws-infra-01 README](https://github.com/project-01-tno0lp/aws-infra-01#readme) を参照してください。
