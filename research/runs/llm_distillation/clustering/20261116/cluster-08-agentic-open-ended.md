# クラスタ 8: エージェント・非検証領域のタスクと評価（`agentic_open_ended`）

## 概要

RL の対象は 2025年後半から、数学・コードの単発問題から **複数ターンのエージェントタスク** と **正解が一意に決まらない領域** へ広がりました。エージェントでは **SWE-bench Verified**（実リポジトリの Issue 修正）、**τ-bench / τ²-bench**（ポリシー付きの顧客対応）、**Terminal-Bench**（端末操作）などが、評価ベンチマークであると同時に **RL の学習環境** にもなっています。正解のない領域では、医師が作った問題ごとの採点基準で測る **HealthBench** の方式を報酬に転用した **Rubrics as Rewards** が出ました。また RLHF の副作用として、**迎合（sycophancy）** や安全性の評価も後学習の評価に含まれます。評価指標では、k 回すべて成功する確率 **pass^k**（信頼性）が導入されています。

## タスクと評価の分類

```mermaid
graph TD
    AO["エージェント・非検証領域"]
    AO --> AG["エージェントタスク"]
    AO --> OE["非検証領域"]
    AO --> AL["整合性・安全性"]
    AG --> AG1["ソフトウェア開発<br/>SWE-bench Verified"]
    AG --> AG2["ツール利用と対話<br/>τ-bench・τ²-bench"]
    AG --> AG3["端末操作<br/>Terminal-Bench"]
    AG --> AG4["Web・検索<br/>WebArena・BrowseComp"]
    OE --> OE1["ルーブリック評価<br/>HealthBench"]
    OE --> OE2["ルーブリック報酬<br/>Rubrics as Rewards"]
    AL --> AL1["迎合"]
    AL --> AL2["有害性・拒否"]
    AG1 -.評価と学習環境の兼用.-> ENV["RL 環境"]
    AG2 -.-> ENV
    AG3 -.-> ENV
```

| ベンチマーク | 領域 | 規模 | 採点 | 備考 |
|------------|------|------|------|------|
| SWE-bench Verified | Issue 修正 | 500 | テスト実行 | 人手で問題を検証した部分集合 |
| τ-bench / τ²-bench | 顧客対応 | 数百 | 最終状態の一致 | pass^k で信頼性を測る。τ² は利用者も操作する |
| Terminal-Bench 2.0 | 端末操作 | 89 | テスト実行 | 人手で検証したタスク |
| HealthBench | 医療対話 | 5,000 | 医師作成のルーブリック | 問題ごとに採点基準が異なる |
| 迎合の評価 | 対話 | — | 利用者の主張を変えたときの一貫性 | 選好最適化で悪化しうる |

## 主な指標

τ-bench の pass^k（$n$ 回試行して $c$ 回成功したとき、$k$ 回すべて成功する確率）:

$$
\mathrm{pass}^{k} = \mathbb{E}\left[\frac{\binom{c}{k}}{\binom{n}{k}}\right]
$$

pass@k（C6）が「k 回中 1 回でも成功」なのに対し、pass^k は「k 回すべて成功」で、本番運用での安定性を表します。

ルーブリック採点（問題 $x$ の基準 $j$ の重み $w_j$、満たしたかどうか $c_j \in \{0,1\}$）:

$$
\mathrm{Score}(x, y) = \frac{\sum_j w_j\, c_j(x, y)}{\sum_{j: w_j > 0} w_j}
$$

## キーワード

- `SWE-bench Verified`
- `τ-bench` / `τ²-bench`
- `Terminal-Bench`
- `WebArena` / `BrowseComp`
- `pass^k`
- `RL environments`
- `agentic RL evaluation`
- `rubric-based evaluation`
- `HealthBench`
- `Rubrics as Rewards`
- `non-verifiable domains`
- `sycophancy`
- `safety evaluation`
- `multi-turn evaluation`

## 調査方針

- **検索クエリ**: `agentic RL environment benchmark evaluation`、`rubric-based reward reinforcement learning evaluation`、`sycophancy evaluation RLHF`、`pass^k reliability agent`
- **情報源**: Princeton（SWE-bench）、Sierra（τ-bench）、Terminal-Bench、OpenAI（HealthBench）、Scale AI（Rubrics as Rewards）、Anthropic（迎合）、エージェント後学習のサーベイ
- **見るべき点**:
  - ベンチマークを学習環境にも使うときの、学習用と評価用の分離
  - 審判 LLM がルーブリックを採点する場合の信頼性（C2・C3）
  - エージェント評価の分散と試行回数（C7）
- **読む順番**: SWE-bench (2310.06770) → τ-bench (2406.12045) → τ²-bench (2506.07982) → HealthBench (2505.08775) → Rubrics as Rewards (2507.17746) → エージェント後学習サーベイ (2512.16301)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [SWE-bench](https://arxiv.org/abs/2310.06770) | 論文 | 2023 | 実 GitHub Issue の修正。Verified は人手検証済みの 500 問 |
| [τ-bench](https://arxiv.org/abs/2406.12045) | 論文 | 2024 | ツール・利用者・ポリシーを含む対話。pass^k を導入 |
| [τ²-bench](https://arxiv.org/abs/2506.07982) | 論文 | 2025 | 利用者も環境を操作する二者制御 |
| [Terminal-Bench](https://www.tbench.ai/) | ベンチマーク | 2025 | 端末操作タスク。2.0 は人手検証済みの 89 タスク |
| [HealthBench](https://arxiv.org/abs/2505.08775) | 論文 | 2025 | 医師作成のルーブリックによる医療対話評価 |
| [Rubrics as Rewards](https://arxiv.org/abs/2507.17746) | 論文 | 2025 | ルーブリックを RL の報酬に使う。HealthBench で最大 31% 改善。ICLR 2026 |
| [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548) | 論文 | 2023 | RLHF モデルの迎合を測定し、選好データとの関係を分析 |
| [Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills](https://arxiv.org/abs/2512.16301) | サーベイ | 2025 | エージェントの後学習と評価ベンチマークの整理 |
| [The Hierarchy of Agentic Capabilities](https://arxiv.org/abs/2601.09032) | 論文 | 2026 | 実環境に近い RL 環境でフロンティアモデルを評価 |
