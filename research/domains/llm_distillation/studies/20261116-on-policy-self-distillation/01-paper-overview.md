# 論文の概要と引用状況

## 書誌情報

| 項目 | 内容 |
|---|---|
| タイトル | A Brief Overview: On-Policy Self-Distillation In Large Language Models |
| 著者 | Fangming Cui, Sunan Li, Jiahong Li |
| arXiv | [2605.18141](https://arxiv.org/abs/2605.18141)（v1: 2026-05-18、v2: 2026-05-21） |
| 分類 | cs.HC |

## 概要（要旨より）

大規模言語モデル（LLM）の **On-Policy Self-Distillation（OPSD）** を、この分野の初学者向けに短くまとめたサーベイです。

- **OPSD の仕組み**：1 つのモデルが教師と生徒を兼ねます。
  - 教師役には、検証済みの推論過程（正解の解法）を見せます。
  - 生徒役には、問題文だけを見せます。
  - 生徒が自分で生成した軌跡の上で、トークンごとに両者の出力分布の差を小さくするよう学習します。
- **利点**：
  - 外部の教師モデルが要りません。
  - 正解の情報を直接学習に使えます。
  - off-policy 蒸留で起きる分布のずれが解消されます。
  - 通常の On-Policy Distillation（OPD）に比べて GPU メモリを約 40〜60% 減らせます（論文の主張）。
- **整理の仕方**：手法の系統ごとに、考え方の基礎、手法上の工夫、設計原則を整理しています。

## 引用数

Semantic Scholar の被引用一覧で **8 件**でした（2026-11-16 時点）。

- 引用数の値そのものを返す API はアクセス制限（HTTP 429）で取得できませんでした。そのため、被引用一覧の件数で数えています。
- 重要な引用（influential citation）と判定されたものは 0 件です。

## どんな論文に引用されているか

### ① OPSD の後続サーベイ・批判的レビュー

本論文を「既存の概説」として挙げ、差別化の対象にしています。

| 論文 | arXiv | 引用のされ方 |
|---|---|---|
| One Symptom, Three Levers: A Critical Review of On-Policy Self-Distillation | 2608.25936 | 本論文は手法の系統で整理しているだけで、失敗のパターンや未解決の問題を扱っていない、と指摘 |
| A Formula-Driven Survey and Research Agenda for On-Policy Distillation | 2606.22793 | 既存のサーベイ・概説の一つとして列挙 |

### ② OPSD を改良・拡張する手法の論文

関連研究や背景として、OPSD の代表的な文献の一つに挙げています。

| 論文 | arXiv | テーマ |
|---|---|---|
| Purified OPSD: On-Policy Self-Distillation Without Losing How to Think | 2607.02234 | 長い思考過程（Long-CoT）を出すモデルへの適用 |
| Every Token Needs Its Own Teacher: Multi-teacher Adaptive On-policy Self-distillation | 2610.40574 | トークンごとに教師を使い分ける |
| Skill-Conditioned Gated Self-Distillation for LLM Reasoning | 2605.28791 | スキルを条件にしたゲート付き自己蒸留 |
| Learning from Your Own Mistakes: Constructing Learnable Micro-Reflective Trajectories for Self-Distillation | 2606.18844 | 自分の誤りから学べる軌跡の構成 |

### ③ 「特権情報を持つ教師」の考え方を他分野に応用した論文

| 論文 | arXiv | 引用のされ方 |
|---|---|---|
| Lens3D: Target-Conditioned Visual Foveation for Fine-Grained 3D Understanding | 2610.06611 | 3D の視覚理解で、「非対称な特権情報蒸留」の参考文献として引用 |
| Beyond Scalar Rewards by Internalizing Reasoning into Score Distributions | 2606.09076 | 報酬モデルの文脈で引用 |

### 引用のされ方の傾向

主に **OPSD の定義や代表的な文献として軽く引用される**ことが多いです。手法の中身に踏み込んで使われている例は、2026-11-16 時点では見当たりません。
