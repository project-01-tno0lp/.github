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

## 変更を AWS に反映するまでの流れ
[![project-01 変更を AWS に反映するまでの流れ](https://github.com/project-01-tno0lp/aws-infra-01/raw/main/docs/diagrams/approval-flow.svg)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/approval-flow.svg)

AI が作った変更は、自動検査を経て、人間が承認したときだけ AWS に反映されます。AI はマージもデプロイもできず、その制限は GitHub と AWS の両方で強制しています。

- [承認とデプロイの流れ(詳細)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/governance-sequence.svg):手順を1つずつ追った図です
- [想定するリスクと多層防御](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/diagrams/threat-defense.svg):AI の誤操作や秘密情報の漏えいなどのリスクを、どの層で防いでいるかをまとめた表です

## 設計書
| 文書 | 内容 |
|---|---|
| [要件定義書(標準版)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/requirements-standard.md) | 何を作るか、作らないか、いつ何ができあがるかを、人が読みやすい形にまとめたもの |
| [基本設計書(標準版)](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/operator/basic-design-standard.md) | AWS の構成、お金の歯止め、安全の仕組みなどを、図とたとえで説明したもの |

どちらも正本([要件定義書](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/requirements.md)・[基本設計書](https://github.com/project-01-tno0lp/aws-infra-01/blob/main/docs/basic-design.md))を要約した版です。内容に差がある場合は、正本を優先します。

## リポジトリ
| リポジトリ | 役割 |
|---|---|
| [aws-infra-01](https://github.com/project-01-tno0lp/aws-infra-01) | インフラ(Terraform・CI/CD・AWS の土台) |
| [aws-app-01](https://github.com/project-01-tno0lp/aws-app-01) | アプリ(AI エージェント・API・画面) |

## 現在の状況
フェーズ0(土台づくり)を進めています。
