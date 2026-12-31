---
layout: default
title: "二重AIと機能分担アーキテクチャ"
---

# 二重AIと機能分担アーキテクチャ

Version 0.1 — 2026-12-31．来歴：教授との設計対話に基づく新規記録．公開用の構想・検証計画であり，実装済みの成果や論文の確定仕様ではない．

## 1．基本構想

身体圏サンドボックスでは，環境内の主体としてのAI Actorと，人間が環境とインタラクションするためのAI（AI Frontend）を区別する．メインプロセスはサンドボックスの共有環境・状態・時間的関係を扱う．二つのAI処理系をメインプロセスから機能的に分離し，ProtocolとHarnessを通じて連携させる．

これは単なる二つのLLMの並列動作ではなく，主体性と責務の異なる処理系の構想である．AI Frontendは人間の意図・入力を環境に接続し，必要に応じてAgentとして支援する．それ自体を独立したActorとすることを前提にしない．AI Actorは環境内の活動主体として認識・判断・行為を担う．人間の主体性をAI Frontendに移譲するものではない．

既存の9 Modules，Actor／Agent，AIR，Protocol／Harnessの定義は維持する．本構想は新たなModule数や既存論文の改訂を決定するものではない．

## 2．論理的責務と物理的資源の対応

| 論理的責務 | FIAT4500 Turboにおける物理資源割当案 |
|---|---|
| メインプロセス：環境・状態管理，相互作用の調停 | Core i7-14700（CPU） |
| AI Actor：環境認識，自律的判断・行為生成のAI処理 | RTX A4500 20GB |
| AI Frontend：人間の音声・意図理解，環境操作支援のAI処理 | RTX A2000 12GB |

```mermaid
flowchart TD
  H[Human Actor] <-->|発話・意図・フィードバック| F[AI Frontend / Agentとしての支援]
  F <-->|Protocol / Harness| S[Sandbox Engine / 共有環境・AIR]
  S <-->|Protocol / Harness| A[AI Actor]
  F --- G2[RTX A2000 12GB]
  S --- C[CPU Core i7-14700]
  A --- G1[RTX A4500 20GB]
```

図は論理関係と割当案を示す．矢印は固定的なデータ経路を確定するものではない．AI処理の全工程をGPUのみで実行するという意味でもない．各処理系のCPU側処理，描画・XR連携，モデルの選択，プロセス配置，GPUの選択方法は実装時に検討する．32GBは独立したVRAMの総搭載容量であり，単一の共有VRAMではない．

## 3．構造的安定性の実践：記憶資源と演算資源

共通原則：構造は，できる限り維持する．機能は，活動に応じて柔軟に適応させる．

FIAT4500のストレージは役割別に分ける．COCKPIT（C:）は恒常的なシステム，PIT（P:）は活動中に必要な交換可能な高速作業領域，DOCK（D:）はシステム復旧，EMBASSY（E:）は重要研究資産の選択的保全，FIELD（F:）は広い整理・加工・実験領域，GARAGE（G:）は研究資産の蓄積・継承を担う．PITに一時的な高頻度書込みを分担させ，COCKPITへの書込み負荷を低減することを期待する．効果は未測定．

この物理的な責務分離を演算資源にも適用する．AI Frontendのモデル更新とAI Actorの機構更新を独立に行えるようにし，メインプロセス・接続規則の安定性を目指す．物理的なGPU分離だけで独立性・障害隔離が保証されるものではなく，インターフェース・状態管理・再起動・障害処理も検証する．

## 4．検証計画（未実施）

- 主GPU単独構成を基準とし，Turboの装着・認識・電力・冷却・PCIeリンクを検証する．
- 各プロセスのGPU割当とVRAM・CPU・RAM・ストレージI/Oを観測し，両AIの同時動作・応答遅延・相互干渉を比較する．
- 人間の入力をAI Frontendが支援し，メインプロセスが環境操作を調停し，AI Actorが独立して活動する最小E2E試験を設計する．意図・行為の帰属，時間関係，結果を記録する．
- モデル交換・処理系停止・再起動・PIT再構築時に，他の機能と永続資産がどの程度維持されるかを検証する．安全な停止と復帰条件を設計する．
- 取得したExperienceを検証し，必要なHarness・実装の更新に還元する．研究結果と構想を区別する．

## 5．相互参照と管理責務

- 論理的アーキテクチャの記録主体：AI-MR_Bible（本ページ）．
- 物理構成・ストレージ運用・整備状態の記録主体：[Garage — FIAT4500 機能分担アーキテクチャ](https://github.com/ohshimat/Garage/blob/main/FIAT4500/ResourceArchitecture.md)．
- [Garageの設計・運用原則](https://github.com/ohshimat/Garage/blob/main/Documents/DesignPrinciples.md)と[基本設計原則](../../Principles/DesignPrinciples/DesignPrinciples.html)を相互参照する．
- [身体圏サンドボックス基本構想](SandboxOverview.html)／[基本概念](../../Principles/Glossary/CoreConcepts.html)．

同じ構想の論理面と物理面を別々の責務で保全し，実装結果はGarageからBibleの検証・研究知識へ還元する．未公開論文の詳細・図表・非公開情報は転載しない．

## 6．能力と機能の区別（2026-12-31追補）

物理資源が提供する能力と，論理アーキテクチャにおいて担う活動上の機能を区別する．GPUの演算能力だけでは，AI ActorとAI Frontendの責務の違いは定まらない．同様に記憶能力だけではCOCKPITとPITの運用上の違いは定まらない．何をどのように演算・読み書きするのかを，活動に応じて適応させることが設計の要点である．

FIAT4500の割当はこの考え方の具体的な実装構想であり，CPU・GPUへの固定的・排他的な割当をサンドボックスの必須条件としない．論理上の責務と物理資源の対応，処理方法，接続関係を活動と制約に応じて選択し，Experience・Verificationを通じて更新する．既存のActor／Agent，9 Modules，Protocol／Harness，Plasticityの定義は変更しない．独立性・適応の効果は検証対象とする．

詳細：[基本設計原則](../../Principles/DesignPrinciples/DesignPrinciples.html) ／ [Garage設計・運用原則](https://github.com/ohshimat/Garage/blob/main/Documents/DesignPrinciples.md)．

## 2026-12-31｜活動適応型資源割当の比較実験（計画）

[実験計画 Ver.0.1](../../Engineering/Experiments/ActivityAdaptiveResourceAllocation.html) — 同一サンドボックスで演算4構成・記憶4構成を比較する．最大16候補，未実施．[Garage実機試験計画](https://github.com/ohshimat/Garage/blob/main/FIAT4500/ResourceAllocationTestPlan.md)と連携する．
