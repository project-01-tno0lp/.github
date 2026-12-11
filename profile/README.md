# project-01:AI マルチエージェントによる AWS 運用支援

AWS の構築・運用・設計の相談を、複数の AI エージェントが分担して支援するシステムを、
設計から構築まで、AI 駆動の開発で作っている個人プロジェクトです。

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

## リポジトリ
| リポジトリ | 役割 |
|---|---|
| [aws-infra-01](https://github.com/project-01-tno0lp/aws-infra-01) | インフラ(Terraform・CI/CD・AWS の土台) |
| [aws-app-01](https://github.com/project-01-tno0lp/aws-app-01) | アプリ(AI エージェント・API・画面) |

## 現在の状況
フェーズ0(土台づくり)を進めています。
