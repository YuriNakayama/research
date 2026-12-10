# クラスタ 6: 後学習の効果分析（能力境界・忘却・効率）（`post_training_analysis`）

## 概要

新しいベンチマークを作るのではなく、**既存の評価をどう使えば「後学習で何が変わったか」を正しく測れるか** を扱う分析研究群です。2025年に大きな論点が 3 つ出ました。(1) **能力境界**: pass@k の k を大きくするとベースモデルが RLVR モデルに追いつき追い越すため、RLVR は新しい能力を生むのではなく既にある解を引き出しやすくしているだけではないか。(2) **SFT と RL の汎化**: 「SFT は暗記し、RL は汎化する」という主張と、それに対する「RL は SFT で失った分布外性能を回復しているだけ」という反論。(3) **効率**: 推論モデルは簡単な問題でも長く考えすぎる（overthinking）ため、正答率だけでなくトークン効率を合わせて測る必要がある。

## 論点の構造

```mermaid
graph TD
    PA["後学習の効果分析"]
    PA --> B["能力境界"]
    PA --> G["汎化と忘却"]
    PA --> E["推論の効率"]
    PA --> S["偽の改善"]
    B --> B1["pass@k 曲線<br/>RLVR vs ベース"]
    B --> B2["蒸留は境界を広げる"]
    G --> G1["SFT は暗記し RL は汎化する"]
    G --> G2["RL は SFT の忘却を回復する"]
    G --> G3["KL と忘却の相関<br/>RL's Razor"]
    E --> E1["overthinking"]
    E --> E2["トークン効率指標"]
    S --> S1["ランダム報酬でも上がる"]
    S --> S2["原因は汚染"]
    S2 -.関連.-> C7["C7 汚染"]
```

| 論点 | 主張 | 使われた評価 | 反論・補足 |
|------|------|------------|----------|
| 能力境界 | RLVR は pass@1 を上げるが、大きな k ではベースが勝つ | pass@k 曲線、カバレッジ、困惑度 | 長い RL・多様性を保つ手法で境界が広がるとの後続研究あり |
| 蒸留の効果 | 蒸留は教師から新しい推論パターンを持ち込める | pass@k | 生徒の規模に依存（C5） |
| SFT vs RL | SFT は分布外で崩れ、RL は汎化する | V-IRL・GeneralPoints の分布外分割 | RL は SFT で失った分は回復するが新たな能力は少ない |
| 忘却 | on-policy の RL は忘却が少なく、KL の大きさが忘却を予測する | 新旧タスクの性能 | — |
| 偽の改善 | ランダム・誤った報酬でも Qwen2.5-Math は向上 | MATH-500 | 汚染のない合成データでは消える |
| 効率 | 簡単な問題で冗長な推論 | 最初の正答までのトークン比、正答率とトークン数の調和平均 | 問題の難度を考慮すべき |

## 主な指標

pass@k の不偏推定量（$n$ 回生成し $c$ 回正解したとき）:

$$
\mathrm{pass@}k = \mathbb{E}\left[1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}\right]
$$

THINK-Bench の効率指標（最初に正答に達するまでのトークン数 $T_{first}$ と全推論トークン数 $T_{total}$）:

$$
\mathrm{Efficiency} = \frac{T_{first}}{T_{total}}
$$

## キーワード

- `pass@k`
- `reasoning boundary`
- `coverage`
- `RLVR vs base model`
- `SFT memorizes RL generalizes`
- `out-of-distribution generalization`
- `catastrophic forgetting`
- `alignment tax`
- `RL's Razor` / `KL divergence and forgetting`
- `spurious rewards`
- `overthinking`
- `token efficiency`
- `reasoning length`
- `entropy collapse`

## 調査方針

- **検索クエリ**: `RLVR pass@k reasoning boundary follow-up`、`SFT vs RL generalization forgetting LLM`、`spurious rewards RLVR`、`overthinking benchmark reasoning efficiency`
- **情報源**: NeurIPS 2025 / ICLR 2026 の分析論文、効率的推論のサーベイ
- **見るべき点**:
  - pass@1・pass@k・maj@k のどれで比較しているか、k と生成数 n はいくつか
  - 分布内と分布外の分割をどう定義しているか
  - モデル系統（Qwen / Llama / OLMo）を変えても結論が保たれるか（C7 の汚染と接続）
- **読む順番**: pass@k 論文 (2504.13837) → SFT vs RL (2501.17161) → RL は忘却を回復する (2509.12235) → RL's Razor (2509.04259) → Spurious Rewards (2506.10947) → 効率的推論サーベイ (2503.16419)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [Does RL Really Incentivize Reasoning Capacity Beyond the Base Model?](https://arxiv.org/abs/2504.13837) | 論文 | 2025 | pass@k で RLVR の能力境界を検証。NeurIPS 2025 oral |
| [SFT Memorizes, RL Generalizes](https://arxiv.org/abs/2501.17161) | 論文 | 2025 | 規則変更・視覚変化の分布外分割で SFT と RL を比較 |
| [RL Fine-Tuning Heals OOD Forgetting in SFT](https://arxiv.org/abs/2509.12235) | 論文 | 2025 | SFT 中に分布外性能が先に頭打ちし、RL は回復役と主張 |
| [arXiv 2508.16546](https://arxiv.org/abs/2508.16546) | 論文 | 2025 | RL は SFT による表現のずれを打ち消して忘却を減らすと分析 |
| [RL's Razor](https://arxiv.org/abs/2509.04259) | 論文 | 2025 | on-policy RL は忘却が少なく、KL の大きさが忘却を予測 |
| [Spurious Rewards: Rethinking Training Signals in RLVR](https://arxiv.org/abs/2506.10947) | 論文 | 2025 | ランダム・誤った報酬でも Qwen2.5-Math が向上する現象 |
| [Reasoning or Memorization?](https://arxiv.org/abs/2507.10532) | 論文 | 2025 | 上の現象を汚染で説明。汚染のない RandomCalculation で検証 |
| [Stop Overthinking](https://arxiv.org/abs/2503.16419) | サーベイ | 2025 | 効率的推論の手法と評価 |
| [THINK-Bench](https://arxiv.org/abs/2505.22113) | 論文 | 2025 | 推論効率と CoT 品質の 9 指標 |
| [arXiv 2507.04023 (Overthinking Score)](https://arxiv.org/abs/2507.04023) | 論文 | 2025 | 正答率とトークン効率の調和平均。53 モデルを評価 |
