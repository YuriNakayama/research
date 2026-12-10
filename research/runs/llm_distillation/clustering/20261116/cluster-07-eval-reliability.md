# クラスタ 7: 評価プロトコルの信頼性（汚染・分散・再現性）（`eval_reliability`）

## 概要

どのクラスタの評価にも共通する「その数字は信じてよいか」を扱います。3 つの柱があります。(1) **統計的なばらつき**: AIME のように問題数が少ないベンチマークでは、乱数シード・デコード設定・ハードウェアだけで 10 ポイント以上ぶれます。報告された改善の多くがこの範囲に収まるため、**複数シードの平均と標準誤差** の報告が求められています。(2) **汚染**: 評価データが学習データに混入し、暗記で点が上がる問題。事前学習・SFT・RLVR データの各段階で起こり、検出と除染の手法が整理されつつあります。(3) **評価ハーネスの標準化**: プロンプト・few-shot・解答抽出の違いで数値が変わるため、OLMES や lm-evaluation-harness などで手順を固定し、**開発用と未見の評価セットを分ける**（Tulu 3）運用が広がりました。

## 信頼性を損なう要因と対策

```mermaid
graph LR
    subgraph 要因
        F1["少ない問題数"]
        F2["シード・温度・top-p"]
        F3["ハードウェア・推論エンジン"]
        F4["プロンプト・解答抽出"]
        F5["学習データへの混入"]
        F6["開発中の過剰な調整"]
    end
    subgraph 対策
        M1["複数シードの平均と標準誤差"]
        M2["対応のある差の検定"]
        M3["評価手順の固定<br/>OLMES・lm-eval-harness"]
        M4["汚染検出と除染"]
        M5["公開後データでの評価"]
        M6["開発用と未見の評価分割"]
    end
    F1 --> M1
    F2 --> M1
    F2 --> M2
    F3 --> M3
    F4 --> M3
    F5 --> M4
    F5 --> M5
    F6 --> M6
```

| 研究 | 問題 | 推奨 |
|------|------|------|
| A Sober Look at Progress in LM Reasoning | 1.5B 推論モデルの AIME 改善がシード分散の範囲内 | 少なくとも 10 シード、平均 ± 標準偏差、デコード設定と環境の固定、出力の公開 |
| Adding Error Bars to Evals | 「最高値が勝ち」の報告、有意差検定の欠如 | 中心極限定理による標準誤差、問題ごとの対応のある差、検出力分析 |
| Data Contamination サーベイ | 汚染の種類と検出法の整理 | 段階別・ベンチマーク別に検出し、汚染のない評価を使う |
| Tulu 3 / OLMES | 開発中にベンチマークへ過適合 | 開発用と未見の評価に分け、学習データを評価セットに対して除染 |
| MathArena | AIME 2024 の汚染 | モデル公開後の大会で評価 |

## 標準誤差の基本式

$n$ 問の正誤 $s_i \in \{0,1\}$ による平均正答率 $\bar{s}$ の標準誤差:

$$
\mathrm{SE}(\bar{s}) = \sqrt{\frac{\bar{s}(1-\bar{s})}{n}}
$$

AIME（$n = 30$）で $\bar{s} = 0.5$ なら $\mathrm{SE} \approx 0.091$、つまり ±9 ポイント程度の幅があります。同じ問題で 2 モデルを比べるときは、問題ごとの差 $d_i = s_i^{A} - s_i^{B}$ の標準誤差を使うと幅が狭くなります（対応のある比較）。

## キーワード

- `seed variance`
- `standard error` / `confidence interval`
- `paired difference test`
- `power analysis`
- `decoding parameters`
- `data contamination`
- `contamination detection`
- `n-gram decontamination`
- `membership inference`
- `OLMES`
- `lm-evaluation-harness`
- `development vs unseen evaluation split`
- `reproducibility`
- `benchmark overfitting`

## 調査方針

- **検索クエリ**: `LLM evaluation seed variance reproducibility reasoning`、`statistical significance LLM benchmark`、`contamination detection LLM benchmark survey`、`evaluation harness standardization`
- **情報源**: Anthropic（誤差棒）、Tübingen / Cambridge（Sober Look）、AllenAI（OLMES・Tulu 3）、EleutherAI（lm-evaluation-harness）、汚染サーベイ
- **見るべき点**:
  - 各クラスタの代表論文が何シード・何サンプルで評価しているか（再評価で結論が変わるか）
  - 汚染検出法（n-gram 一致、部分問題の補完、困惑度）の検出力の比較
  - 除染の閾値（n-gram の長さ、類似度）による評価値の変化
- **読む順番**: Sober Look (2504.07086) → Adding Error Bars (2411.00640) → 汚染サーベイ (2502.14425) → OLMES (2406.08446) → Tulu 3 の評価節 (2411.15124)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [A Sober Look at Progress in Language Model Reasoning](https://arxiv.org/abs/2504.07086) | 論文 | 2025 | 推論モデルの改善の多くが評価ノイズの範囲内と報告。再現手順を提案 |
| [Adding Error Bars to Evals](https://arxiv.org/abs/2411.00640) | 論文 | 2024 | LLM 評価の統計的な扱い（標準誤差・対応のある比較・検出力分析） |
| [A Survey on Data Contamination for LLMs](https://arxiv.org/abs/2502.14425) | サーベイ | 2025 | 汚染の分類・検出・汚染のない評価 |
| [NLP Evaluation in Trouble](https://arxiv.org/abs/2310.18018) | 論文 | 2023 | ベンチマークごとに汚染を測る必要性を提起 |
| [OLMES](https://arxiv.org/abs/2406.08446) | 論文 | 2024 | 再現可能な評価手順の標準 |
| [Tülu 3](https://arxiv.org/abs/2411.15124) | 技術報告 | 2024 | 開発用と未見の評価分割、学習データの積極的な除染 |
| [MathArena](https://arxiv.org/abs/2505.23281) | 論文 | 2025 | 公開後の大会を使う汚染のない数学評価 |
| [Reasoning or Memorization?](https://arxiv.org/abs/2507.10532) | 論文 | 2025 | 部分問題の補完による汚染検出（MATH-500 で 54.6% 一致） |
