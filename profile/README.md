# project-01:AI マルチエージェントによる AWS 運用支援

AWS の構築・運用・設計の相談を、複数の AI エージェントが分担して支援するシステムを、
設計から構築まで、AI 駆動の開発で作っている個人プロジェクトです。

## 目的
コスト・セキュリティ・可用性を考慮した AWS の設計と運用の判断力を、実際の開発を通じて身につけることを目的としています。

開発では、Claude Code が実装を、別ベンダーの AI である Codex がレビューを担い、人間が最終的に承認します。AI に任せる範囲が広がっても、AWS に反映する内容への責任を人間が持てるよう、承認は運用上の取り決めではなく、GitHub と AWS の仕組みで強制する設計としています。また、2つの開発チームの AI どうしや、実装する AI とレビューする AI は直接やり取りせず、Issue や PR などを通じて連携するため、経緯を後から確認できます。

## 全体像
[![project-01 AWS 全体アーキテクチャ](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/architecture-overview.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/architecture-overview.svg)

基本設計書 v1.2 時点の、設計の全体像です(実際に作ったものを示す現況図ではありません)。

## 進め方
- 要件定義 → 基本設計 → 詳細設計の文書を作り、それに沿って AI(Claude Code)がコードを書く
- AI は PR を作るだけ。承認・マージ・AWS への反映は、人間(運用者)が行う
- AI の作業場所は専用のコンテナに分け、渡す権限は必要な分だけにする
- 公開リポジトリのため、秘密の値やアカウント固有の値は、自動の検査でも見張る

[![project-01 体制図(全体)](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/team-overview.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/team-overview.svg)

上半分は開発時の体制(Claude Code の2つのチーム、社外の Codex、運用者)、下半分は稼働時にアプリの中で動く6つの AI 担当です。チーム2の構成は案のため、決まり次第、図を更新します。
図の詳しい説明は、[aws-infra-01 の README](https://github.com/project-01-tno0lp/aws-infra-01#readme) にあります。

## 変更を AWS に反映するまでの流れ
[![project-01 変更を AWS に反映するまでの流れ](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/approval-flow.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/approval-flow.svg)

AI が作成した変更は、人間によるマージの承認と、環境ごとのデプロイの承認を経なければ AWS に反映されません。デプロイの承認は、AWS 側の認証の条件によっても強制する設計です。

## 設計書
| 文書 | 内容 |
|---|---|
| [要件定義書(運用者向け)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/requirements-standard.md) | 要件定義書 v1.2 を、運用者が読みやすいようにまとめたもの |
| [基本設計書(運用者向け)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/basic-design-standard.md) | 基本設計書 v1.2 を、一般的な企業の粒度に合わせて書き直したもの |

正本(要件定義書・基本設計書の全文)は、aws-infra-01 の `docs/` にあります。

## リポジトリ
| リポジトリ | 役割 |
|---|---|
| [aws-infra-01](https://github.com/project-01-tno0lp/aws-infra-01) | インフラ(Terraform・CI/CD・AWS の土台) |
| [aws-app-01](https://github.com/project-01-tno0lp/aws-app-01) | アプリ(AI エージェント・API・画面) |

## 現在の状況
2026-12-15 時点の状況です。「設計済み」は、要件定義書・基本設計書 v1.2 で内容が確定していることを表します。

| フェーズ | 内容 | 状況 |
|---|---|---|
| 0 | 人間の承認ゲート、ガードレール、予算、CI/CD の土台づくり | 進行中(CI、開発環境、SCP、予算は完了。OIDC の Role などの土台はこれから) |
| 1a | インフラ・アプリ・DB を最小構成で接続する | 設計済み |
| 1b | AI によるレビューと評価の仕組み | 設計済み |
| 2a〜2b | AI エージェント体制の確立と、コア3機能の完成 | 設計済み |
| 3 | 自律監視・分析基盤 | 設計済み |
| 4 | インフラの堅牢化とセキュリティの強化 | 設計済み |
| 5a〜5b | ダッシュボードと、外部サービスとの連携 | 設計済み |
| 6 | 文書・図の仕上げと最終確認 | 設計済み |

設計上の判断とその理由、数値の記録(PR・ADR・テストの件数など)は、[aws-infra-01 の README](https://github.com/project-01-tno0lp/aws-infra-01#readme) にまとめています。
