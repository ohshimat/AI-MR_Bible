---
layout: default
title: "基本設計原則"
---

# 基本設計原則

Version 0.1 — 2026-12-28．Phase 2承認済み公開用再構成．来歴：Reconstructed．旧原本との逐語照合は未了．概念整理であり，技術的実証を意味しない．

構造は，できる限り維持する．機能は，活動に応じて柔軟に適応させる．

## 能力と機能の区別：活動に応じた適応（2026-12-31）

**能力は物理資源に備わり，機能は活動との関係の中で具体化される．**

ハードウェアには元来の機能がある．CPUやGPUは演算を行い，ストレージはデータを保存する．しかし，それだけでは，システムが活動において担う機能は厳密には定まらない．何をどのように演算するのか，何をどのように読み書きするのかを，活動に応じて適応させることが重要である．

| 概念 | 意味 |
|---|---|
| Capability（能力） | 物理資源が提供できる処理・記憶等の能力と制約 |
| Function（機能） | 活動目的に即して具体化される責務，処理対象，処理方法および運用方法 |
| Activity（活動） | 機能を構成・適応させる目的と文脈 |

元来の機能を否定するのではなく，それを利用して実現する活動上の機能と区別する．能力は機能の実現可能性を制約するが，機能を一意には決定しない．活動の目的から必要な機能を定め，物理資源の能力・制約に照らして割当，接続，処理方法，運用規則を構成する．活動を通じた経験・検証からこれらを見直す．

既存構造を可能な限り維持しながら，機能の割当と運用を変えることで活動能力の適応を目指す．これは Structural Stability，Functional Evolvability，Configurational Flexibility，Continuous Adaptation の意味を具体化する補足であり，新たな設計原則の追加ではない．

身体圏サンドボックスでは，論理的な責務とその実行資源を区別し，ProtocolとHarnessを通じた相互作用の構成・更新を考える．物理資源の変更だけでなく，処理の割当や接続方法の変更も適応の対象となる．詳細は[二重AIと機能分担アーキテクチャ](../../Sandbox/Architecture/DualAIArchitecture.html)を参照する．

相互参照：[Garageの設計原則](https://github.com/ohshimat/Garage/blob/main/Documents/DesignPrinciples.md)．

| 原則 | 内容 |
|---|---|
| Structural Stability | 基本構造を維持し，無秩序な構成変更を抑制する |
| Functional Evolvability | 既存構造の内部で機能を深化させる |
| Configurational Flexibility | 目的や資源に応じて実装構成を変更可能にする |
| Continuous Adaptation | 活動・環境・経験に応じて機能を更新する |
| Asset Ownership | 研究成果・データ・原本を主体的に保全する |
| Presentation Flexibility | 情報資産の原本と閲覧・提示機構を分離する |
| Portability | 特定の機体や実行環境への依存を抑制する |
| Verifiability | 機能・動作・成果を独立して検証可能にする |

八原則への統合はPhase 2の整理である．

## 2026-12-31｜実践例：機能分担と構造的安定性

[二重AIと機能分担アーキテクチャ](../../Sandbox/Architecture/DualAIArchitecture.html)と[Garageの実装構想](https://github.com/ohshimat/Garage/blob/main/FIAT4500/ResourceArchitecture.md)を相互参照する．記憶資源の役割分け，COCKPITと交換可能なPIT，メインプロセス・AI Actor・AI Frontendの責務分離に基本原則を適用する．八原則の追加・変更ではない．物理構成の一部は実装済み，二重AI・PIT運用は検証予定．
