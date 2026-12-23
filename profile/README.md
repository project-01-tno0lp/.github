# project-01 | AWS AI駆動開発・運用ガバナンス基盤

**― 品質管理・安全性検証・変更分析・監査証跡 ―**

> 掲載する設計・機能はv1.5の設計に基づきます。設計方針は確定していますが、実装・検証は未完了です。構成図は目標構成を示します。

AWSを活用したAI駆動開発・運用ガバナンス基盤の設計・構築を通じて、要件定義から設計、実装、テスト、デプロイ、運用までの一連の工程を対象とした、企業環境にも応用可能な開発・運用モデルの実現を目指しています。

AIによる開発・運用の自動化を積極的に推進しながら、品質管理、安全性検証、変更影響分析、監査証跡、権限管理、費用管理の仕組みを整備し、安全性と保守性を備えた半自律的な開発・運用を目指します。

人間は重要な設計判断と最終承認を担い、システムは定型処理と安全制御を実行し、AIは分析・提案・実装・検証を支援するという方針で開発を進めています。

**このページは、プロジェクト全体の案内です。** 主な資料は、下の [設計書と運用者向け資料](#設計書と運用者向け資料) から開けます。詳細な設計と進捗の記録は [aws-infra-01](https://github.com/project-01-tno0lp/aws-infra-01#readme) に掲載しています。

## 現在の状況

**現在はフェーズ0（基盤の整備）の途中です。**

| 区分 | 状況 |
|---|---|
| 要件定義・基本設計 | 確定（v1.5）。v1.4の設計に、AI開発ハーネス、公開前の検査、RAGなどの方針を加えた |
| 詳細設計 | 一部を作成。残りは、各フェーズの開始後に作成する |
| 実装 | CI、開発用コンテナ、組織の設定（`org/`）、永続リソース（`bootstrap/`）の一部にコードがある。v1.4とv1.5で追加した内容は未実装 |
| アプリケーション | 未実装 |
| 実環境での検証 | 必須検証は未実施。合格するまで、該当する機能を有効にしない |

## エンタープライズ構成と個人の予算

本プロジェクトは、企業環境を想定したアーキテクチャを設計していますが、開発・検証にかかる費用はすべて個人負担です。

そのため、永続リソース層と一時リソース層の分離、Terraformによる検証環境の構築・撤去、多層的な費用管理、リソースの撤去忘れを検知する仕組みを設計に組み込んでいます。

企業向けシステムとしての設計品質を追求しながら、個人でも無理なく継続できる開発・検証環境を目指しています。

**エンタープライズ級の設計。個人のお財布。その圧倒的なミスマッチをTerraformで解決する。**

## 全体アーキテクチャ

[![全体アーキテクチャ構成図（v1.5目標構成案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/architecture-overview.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/architecture-overview.svg)

管理、ワークロード、ログ保管専用、セキュリティ専用の4アカウントに分離する構成です。時間単位で課金される実行環境は、必要な時だけ構築し、確認後に撤去します。図の実装状況は、枠に付けたラベルで示しています。

## AIエージェントの役割と障害対応

[![AIエージェントの役割と障害対応の全体図（v1.5目標構成案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/FIG-041_AI%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E5%BD%B9%E5%89%B2%E3%81%A8%E9%9A%9C%E5%AE%B3%E5%AF%BE%E5%BF%9C%E3%81%AE%E5%85%A8%E4%BD%93%E5%9B%B3.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/FIG-041_AI%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E5%BD%B9%E5%89%B2%E3%81%A8%E9%9A%9C%E5%AE%B3%E5%AF%BE%E5%BF%9C%E3%81%AE%E5%85%A8%E4%BD%93%E5%9B%B3.svg)

運用ダッシュボードを起点に、AIが障害の分析と修正案の作成を支援する設計です。状況に応じて、半自律型の修復、AIによる手動対応の支援、人間による復旧を使い分けます。

コードを変更する修復では、作業の開始、書き込み、マージ、デプロイの4段階で、運用者が個別に承認します。AIには、承認、マージ、AWSへの反映を行う権限を付与しません。

## AI駆動開発の体制

[![開発体制図（v1.5）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/team-overview.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/team-overview.svg)

| 担当 | 役割 |
|---|---|
| 運用者 | 目的・要件・予算の決定、設計の判断、マージとデプロイの承認 |
| ChatGPT | 設計方針の検討、技術選定、レビュー、日本語の校正、技術教育 |
| Claude | 要件定義書、基本設計書、標準版、ADRの作成 |
| Claude Code | チーム単位での詳細設計、実装、テスト |
| Codex | 独立したレビュー。CIでの自動レビューは未実装 |
| GitHub Actions | 自動検査。承認後のデプロイは未実装 |

インフラを担当するチーム1の構成は確定しています。アプリケーションを担当するチーム2の構成は候補であり、作業の開始時に運用者が決定します。開発を担当するAIと、アプリケーションの中で動くAIは、別の体制です。

## セキュリティ

[![セキュリティ構成図（v1.5目標構成案）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/project-01-SRA.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/project-01-SRA.svg)

AWSの[Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/architecture.html)を参考に、19項目のセキュリティ対策を整理した独自の図です。AWSの公式構成図や、実装済みの環境を示すものではありません。各項目の脅威、対策、検証方法は [セキュリティ構成対応表](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/security/SEC-002_%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E6%A7%8B%E6%88%90%E5%AF%BE%E5%BF%9C%E8%A1%A8.md) に記載しています。

## 技術学習とナレッジ蓄積

本プロジェクトでは、AIによる開発の効率化だけでなく、運用者自身が技術の仕組みや設計意図を理解し、根拠を持って判断できることを重視しています。

そのため、設計書とは別に、技術解説ガイド、ナレッジ事例集、詳細な学習資料を体系的に整備しています。

承認済みの資料は、公開リポジトリ（knowledge-base。未作成）に集約し、フェーズ7aでAIエージェントによる検索と活用に使用する計画です。

設計・学習・実装・検証・改善のサイクルを通じて得られた知識を蓄積し、技術理解の深化、設計品質の向上、同様の問題の再発防止につなげます。

学習資料は段階的に整備しており、一部は運用者の学習用としてローカル環境で管理しています。

[![継続的改善サイクル図（v1.4）](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/improvement-cycle.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/improvement-cycle.svg)

| 資料 | 目的と概要 | 整備の状況 |
|---|---|---|
| 技術解説ガイド | 使用する技術の仕組みと、採用した理由・採用しなかった方式を、設定例や異常時の動作とともに解説する | 整備中（29テーマを予定）。未公開 |
| ナレッジ事例集 | 設計とレビューで発見した問題、原因、判断を、事例ごとに簡潔に記録する | 運用中。事例を継続して追加。ローカルで管理 |
| 人間向け詳細ナレッジ | 当初の設計から、問題の発見、調査、原因、改善までの経緯を、順を追って解説する | 整備中。ローカルで管理 |
| 演習・理解度確認 | AWSに接続せずに実行できる演習と、技術・設計判断を説明するための問題で、理解を確認する | 整備中。技術解説ガイドと詳細ナレッジに付属 |

教材の完成は、実装を開始する条件にはしていません。

## 設計書と運用者向け資料

### 設計書（正本）

| 文書 | 内容 | 状況 |
|---|---|---|
| [要件定義書（索引）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/requirements/DOC-004_%E8%A6%81%E4%BB%B6%E5%AE%9A%E7%BE%A9%E6%9B%B8%E7%B4%A2%E5%BC%95.md) | 機能、非機能、セキュリティ、運用、制約事項など9冊 | v1.5 |
| [基本設計書（索引）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/basic-design/DOC-005_%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88%E6%9B%B8%E7%B4%A2%E5%BC%95.md) | インフラ、アプリケーション、AI基盤、CI/CD、セキュリティ、運用など9冊 | v1.5 |
| [詳細設計書](https://github.com/project-01-tno0lp/aws-infra-01/tree/main/docs/detailed-design) | CI/CD、セキュリティ、開発用コンテナ | 一部を作成。残りは作成予定 |
| [ADR（アーキテクチャ決定記録）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/adr/README.md) | 技術選定と設計判断の理由 | 継続して追加 |
| [開発体制・役割分担](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/development-team.md) | AIと運用者の役割、レビューの条件 | v1.5に対応 |
| [構成図の一覧](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/README.md) | 全体、ネットワーク、開発体制、CI/CD、セキュリティなど20点 | v1.5（変更のない図はv1.4） |

### 運用者向け資料

正本を読みやすく整理した資料です。**現在公開している標準版と詳細設計資料はv1.3に基づきます。** v1.4以降と異なる箇所は、正本を参照してください。v1.5に対応した版は整備中です。

| 文書 | 内容 | 状況 |
|---|---|---|
| [要件定義書（標準版）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/requirements-standard.md) | 目的、要件、フェーズ計画 | v1.3版を公開 |
| [基本設計書（標準版）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/basic-design-standard.md) | 構成、技術、費用、安全条件 | v1.3版を公開 |
| [分野別の詳細設計資料（索引）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/detailed-design/00_%E7%B4%A2%E5%BC%95%E3%83%BB%E4%BD%9C%E6%88%90%E7%AF%84%E5%9B%B2.md) | 開発基盤、CI/CD、インフラ、セキュリティ、運用、テストなど13冊 | 学習版5冊、準備版8冊 |

### 分野別の案内

| 分野 | 資料 |
|---|---|
| AI開発ハーネス・Skills | [AI開発ハーネスの基本設計](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/basic-design/BD-005_%E9%96%8B%E7%99%BA%E5%9F%BA%E7%9B%A4%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88%E6%9B%B8.md#79-ai%E9%96%8B%E7%99%BA%E3%83%8F%E3%83%BC%E3%83%8D%E3%82%B9v15)、[評価の設計](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/basic-design/BD-006_CICD%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88%E6%9B%B8.md#810-ai%E9%96%8B%E7%99%BA%E3%83%8F%E3%83%BC%E3%83%8D%E3%82%B9%E3%81%A8-rag-%E3%81%AE%E8%A9%95%E4%BE%A1v15)、[AI駆動開発の全体構成図](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/FIG-042_AI%E9%A7%86%E5%8B%95%E9%96%8B%E7%99%BA_%E9%81%8B%E7%94%A8_%E5%AD%A6%E7%BF%92%E5%9F%BA%E7%9B%A4_%E5%85%A8%E4%BD%93%E6%A7%8B%E6%88%90%E5%9B%B3.svg)、[技術体系図](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/FIG-043_AI%E9%A7%86%E5%8B%95%E9%96%8B%E7%99%BA_%E6%8A%80%E8%A1%93%E4%BD%93%E7%B3%BB%E5%9B%B3.svg)。Skillsは試作中で、部品と計画書は未公開。承認した部品は、ai-development-harness（未作成）で公開する計画 |
| セキュリティ | [セキュリティ要件](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/requirements/REQ-004_%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E8%A6%81%E4%BB%B6%E5%AE%9A%E7%BE%A9%E6%9B%B8.md)、[セキュリティ基本設計](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/basic-design/BD-007_%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88%E6%9B%B8.md)、[AIエージェントの共通安全ルール](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/agent-safety-rules.md) |
| 運用 | [運用要件](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/requirements/REQ-007_%E9%81%8B%E7%94%A8%E8%A6%81%E4%BB%B6%E5%AE%9A%E7%BE%A9%E6%9B%B8.md)、[運用基本設計](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/basic-design/BD-009_%E9%81%8B%E7%94%A8%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88%E6%9B%B8.md)、[フェーズの記録](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/phase-log.md) |
| 運用手順書 | [組織の設定（org/）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/org/README.md)、[永続リソース（bootstrap/）](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/bootstrap/README.md)。アプリケーションの運用と障害対応の手順書は作成予定 |
| テスト・検証 | [要件トレーサビリティ管理表](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/requirements/REQ-009_%E8%A6%81%E4%BB%B6%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B5%E3%83%93%E3%83%AA%E3%83%86%E3%82%A3%E7%AE%A1%E7%90%86%E8%A1%A8.md)、[CI/CD基本設計](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/basic-design/BD-006_CICD%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88%E6%9B%B8.md)。テスト結果と実環境での検証記録は、各フェーズで作成予定 |

## 技術スタック（採用済み・導入計画を含む）

| 分野 | 技術 |
|---|---|
| IaC・開発 | Terraform、GitHub、GitHub Actions、Docker、DevContainer |
| AWS基盤 | Organizations、IAM、VPC、ALB、ECS、ECR、S3、RDS、DynamoDB |
| AI・アプリ | Python、FastAPI、Amazon Bedrock、Strands Agents SDK、Step Functions、Lambda |
| セキュリティ・運用 | SCP、RCP、CloudTrail、CloudWatch、AWS Config、Security Hub、Budgets |
| 将来拡張 | EKS、Kubernetes、MCP、AIゲートウェイ、vLLM、GPU推論 |

## ロードマップ

| フェーズ | 内容 | 状況 |
|---|---|---|
| 0 | 組織・権限・予算・CI/CD・開発環境 | 途中。一部にコードあり |
| 1a〜1b | 最小構成のアプリ、CIでの品質検査と評価 | 基本設計まで確定、未実装 |
| 2a〜2b | AIの役割、中核となる3機能 | 基本設計まで確定、未実装 |
| 3 | 自律監視・分析・改善提案 | 基本設計まで確定、未実装 |
| 4a〜4b | 組織の保護、検知と対応、復旧の確認 | 基本設計まで確定、未実装 |
| 5a〜5b | 運用ダッシュボード、半自律型の修復、外部連携 | 基本設計まで確定、未実装 |
| 6 | 本番相当の構成の最終確認 | 基本設計まで確定、未実装 |
| 7a | 承認済みナレッジの検索と活用（RAG） | 採用確定、未実装 |
| 7b | EKS・GPU・vLLMによる自前LLMの推論専用基盤（アプリケーションはECSのまま） | 将来拡張 |
| 7c | Amazon Bedrockと自前LLMの比較検証 | 将来拡張 |
| 7の後 | AIレッドチーミング | 将来拡張 |

## リポジトリ

| リポジトリ | 内容 | 状況 |
|---|---|---|
| [aws-infra-01](https://github.com/project-01-tno0lp/aws-infra-01) | AWS基盤、Terraform、CI/CD、設計書の正本、ADR、構成図 | 一部にコードあり |
| [aws-app-01](https://github.com/project-01-tno0lp/aws-app-01) | アプリケーション、AIエージェント、API、画面 | 準備中。アプリケーションは未実装 |
| ai-development-harness | 再利用できるAI開発ハーネス（Skills、検査、評価、開発環境のひな形） | 計画。未作成 |
| knowledge-base | 公開できる技術ナレッジと教材の正本 | 計画。未作成 |

構成図の素材と出典は [素材に関する注記](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/ASSET-NOTICE.md) に記載しています。
