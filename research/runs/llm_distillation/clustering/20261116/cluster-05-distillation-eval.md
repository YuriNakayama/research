# クラスタ 5: 蒸留モデルの評価（`distillation_eval`）

## 概要

知識蒸留（KD）に固有の評価を扱います。蒸留の評価には 2 つの系統があります。1 つは **MiniLLM・DistiLLM 系の白箱蒸留の標準プロトコル** で、databricks-dolly-15k で学習し、Dolly Eval・Self-Instruct・Vicuna Eval・S-NI・UnNI の 5 つで **ROUGE-L と GPT-4 採点** を測ります。もう 1 つは **DeepSeek-R1-Distill 以降の推論蒸留** で、C1 の推論ベンチマーク（AIME・MATH-500・GPQA・LiveCodeBench）で測ります。近年は「教師にどれだけ近づいたか」に加えて、**生徒の規模による学習のしやすさの差**（小型モデルは長い CoT から学びにくい）、**教師ハッキング**（生徒が教師の誤りまで真似る）、**根拠の忠実さ**、**分布外への汎化** を測る研究が増えています。

## 評価の系統

```mermaid
graph TD
    KE["蒸留モデルの評価"]
    KE --> P1["白箱蒸留の標準プロトコル"]
    KE --> P2["推論蒸留の評価"]
    KE --> P3["蒸留特有の分析"]
    P1 --> P1a["学習: Dolly 15k"]
    P1 --> P1b["評価: Dolly・SelfInst・Vicuna・S-NI・UnNI"]
    P1 --> P1c["指標: ROUGE-L と GPT-4 採点"]
    P2 --> P2a["AIME・MATH-500・GPQA・LiveCodeBench"]
    P2 --> P2b["推論長・トークン効率"]
    P3 --> A1["学習可能性の差<br/>生徒の規模と教師の規模"]
    P3 --> A2["教師ハッキング<br/>代理指標と真の指標の乖離"]
    P3 --> A3["根拠の忠実さ"]
    P3 --> A4["分布外への汎化"]
    P3 --> A5["蒸留と RL の比較<br/>能力境界の拡大"]
```

## 標準プロトコル（MiniLLM 系）

| 項目 | 内容 |
|------|------|
| 学習データ | databricks-dolly-15k（約 14k 学習 / 500 検証 / 500 テスト） |
| 評価データ | Dolly Eval（500）、Self-Instruct、Vicuna Eval、S-NI、UnNI |
| 指標 | ROUGE-L（参照解答との最長共通部分列）、GPT-4 による採点 |
| 試行 | 各プロンプト 5 回生成（シード 10–50）の平均 |
| モデル | GPT-2・OPT・LLaMA / OpenLLaMA 系、120M〜13B |
| 注意点 | 再実装では元論文と数値が異なることが多く、論文をまたいだ比較は危険 |

## 蒸留特有の評価観点

| 観点 | 何を測るか | 代表研究 |
|------|----------|---------|
| 教師との差の縮小率 | 生徒が教師の性能のどれだけを回復したか | 各手法論文 |
| 学習可能性の差 | 3B 以下の生徒は長い CoT・大きな教師から学びにくい | Small Models Struggle (2502.12143) |
| 教師ハッキング | 教師への近さ（代理指標）は改善するが、真の品質は悪化 | On Teacher Hacking (2502.02671) |
| 根拠の忠実さ | 生徒の CoT と答えの因果関係 | CasCoD・CoPeD |
| 分布外への汎化 | 学習分布外のタスクでの性能 | CasCoD (2405.19842) |
| 能力境界 | 蒸留は新しい推論パターンを持ち込めるか | pass@k 分析 (2504.13837) |

教師との差の縮小率は、たとえば次のように定義できます。

$$
\mathrm{Recovery} = \frac{S_{\mathrm{student}} - S_{\mathrm{base}}}{S_{\mathrm{teacher}} - S_{\mathrm{base}}}
$$

## キーワード

- `knowledge distillation evaluation`
- `MiniLLM` / `DistiLLM`
- `Dolly` / `Self-Instruct` / `Vicuna Eval` / `S-NI` / `UnNI`
- `ROUGE-L`
- `GPT-4 feedback score`
- `reasoning distillation`
- `DeepSeek-R1-Distill`
- `learnability gap`
- `mix distillation`
- `teacher hacking`
- `on-policy distillation`
- `CoT faithfulness`
- `out-of-distribution generalization`
- `teacher-student gap`

## 調査方針

- **検索クエリ**: `knowledge distillation LLM evaluation protocol ROUGE-L GPT-4`、`reasoning distillation small model evaluation`、`teacher hacking distillation`、`on-policy distillation evaluation reasoning`
- **情報源**: MiniLLM / DistiLLM / GKD 系の論文と後続論文の実験節、DeepSeek-R1・Qwen3・Nemotron の技術報告、Thinking Machines などの on-policy 蒸留の解説
- **見るべき点**:
  - 標準プロトコルの数値が再実装でどれだけ変わるか（C7）
  - 推論蒸留の評価で、教師のトレースの出所（R1・QwQ 等）と評価ベンチマークの汚染の関係（C4）
  - 蒸留と RL を同じ予算・同じベンチマークで比べた研究（C6）
- **読む順番**: KD サーベイ (2407.01885) → MiniLLM (2306.08543) → DistiLLM (2402.03898) → GKD (2306.13649) → Small Models Struggle (2502.12143) → On Teacher Hacking (2502.02671)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [Survey on Knowledge Distillation for LLMs: Methods, Evaluation, and Application](https://arxiv.org/abs/2407.01885) | サーベイ | 2024 | 蒸留の評価観点を章立てで整理 |
| [A Survey on Knowledge Distillation of Large Language Models](https://arxiv.org/abs/2402.13116) | サーベイ | 2024 | スキル別蒸留と評価データの整理 |
| [MiniLLM](https://arxiv.org/abs/2306.08543) | 論文 | 2023 | 逆 KL による蒸留と、Dolly 系 5 データセットの評価プロトコル |
| [DistiLLM](https://arxiv.org/abs/2402.03898) | 論文 | 2024 | 同じプロトコルを踏襲した後続研究 |
| [On-Policy Distillation of Language Models (GKD)](https://arxiv.org/abs/2306.13649) | 論文 | 2023 | 生徒自身の出力で蒸留する on-policy 蒸留 |
| [Small Models Struggle to Learn from Strong Reasoners](https://arxiv.org/abs/2502.12143) | 論文 | 2025 | 3B 以下の生徒の学習可能性の差。短長 CoT の混合で改善 |
| [On Teacher Hacking in Language Model Distillation](https://arxiv.org/abs/2502.02671) | 論文 | 2025 | 神託・教師・生徒の設定で教師ハッキングを測定。ICML 2025 |
| [Improve Student's Reasoning Generalizability (CasCoD)](https://arxiv.org/abs/2405.19842) | 論文 | 2024 | CoT 蒸留は分布内で効くが分布外で弱いことを示す |
| [CoPeD](https://arxiv.org/abs/2509.05602) | 論文 | 2025 | 誤った根拠を区別して蒸留。分布内外の両方で評価 |
| [DeepSeek-R1](https://arxiv.org/abs/2501.12948) | 技術報告 | 2025 | 推論蒸留モデル（R1-Distill）の評価の型を確立 |
| [s1: Simple test-time scaling](https://arxiv.org/abs/2501.19393) | 論文 | 2025 | 1k 件の推論トレースによる蒸留と評価 |
| [LIMO](https://arxiv.org/abs/2502.03387) | 論文 | 2025 | 少量の厳選トレースでの推論蒸留と分布外評価 |
