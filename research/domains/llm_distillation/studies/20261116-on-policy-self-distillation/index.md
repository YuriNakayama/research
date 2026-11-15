# On-Policy Self-Distillation（OPSD）と on / off-policy 事後学習の整理

- **Type**: memo
- **作成日**: 2026-11-16
- **起点**: [arXiv:2605.18141](https://arxiv.org/abs/2605.18141) *A Brief Overview: On-Policy Self-Distillation In Large Language Models*（Cui, Li, Li, 2026）

arXiv:2605.18141 を読むところから始めて、OPSD がどんな課題を解く手法か、その前提となる on-policy / off-policy の違いを、LLM の事後学習全般の loss を並べて整理したメモです。

## 構成

| # | ファイル | 内容 |
|---|---|---|
| 1 | [01-paper-overview.md](01-paper-overview.md) | 論文の概要、引用数、どんな論文に引用されているか |
| 2 | [02-opsd-problem-and-fit.md](02-opsd-problem-and-fit.md) | OPSD が解く課題と、使える状況・使えない状況 |
| 3 | [03-trajectory-and-exposure-bias.md](03-trajectory-and-exposure-bias.md) | 「自分の生成した軌跡」と exposure bias の直観的な説明 |
| 4 | [04-on-off-policy-losses.md](04-on-off-policy-losses.md) | 共通形の loss から、事後学習の各手法を on / off で並べて比較 |

読む順番は 1 → 4 を想定しています。式で確認したい場合は 4 だけ読んでも通じるように書いています。

## 要点

- OPSD は、**1 つのモデルを「解法を見た教師」と「問題だけを見る生徒」に分け、生徒が自分で生成した軌跡の上で両者の分布を近づける**手法です。
- 解決したいのは次の 3 つです。
  - SFT や off-policy 蒸留の **exposure bias**
  - RL（GRPO など）の **報酬が疎**であること
  - On-Policy Distillation（OPD）が **外部の教師モデルを必要とする**こと
- 事後学習の loss は $\mathcal{L}(\theta) = \mathbb{E}_x \mathbb{E}_{y \sim q}[\ell]$ の形で書けます。on と off の違いは **軌跡の生成元 $q$ が学習中のモデル $\pi_\theta$ かどうか**だけです。
- reverse KL による蒸留（OPD / OPSD）は、**トークンごとの密な報酬を持つ on-policy の RL** と見なせます。GRPO との違いは報酬の密度です。

## 情報源と確認範囲

| 内容 | 情報源 | 確認状況 |
|---|---|---|
| 論文の書誌情報と要旨 | arXiv API（2026-11-16 取得） | 確認済み |
| 引用数と引用元 8 件のタイトル・引用箇所 | Semantic Scholar Graph API の citations（2026-11-16 取得） | 確認済み |
| on / off-policy、exposure bias、各手法の loss の定式化 | 一般的な知識をもとに再構成 | **各文献の本文とは照合していない** |
| 共通形 $\mathbb{E}_x \mathbb{E}_{y \sim q}[\ell]$ による整理 | このメモのための説明上の構成 | 特定の文献の書き方を写したものではない |

本論文の本文（PDF）は読んでいません。要旨にある GPU メモリ 40〜60% 削減などの数値は、論文の主張をそのまま載せています。

## 関連

- 同じドメインの skill による調査（LLM 蒸留のビジネス活用）は [/research/domains/llm_distillation](/research/domains/llm_distillation) にあります。
