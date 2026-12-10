# クラスタ 3: 報酬モデル・検証器・PRM の評価（`reward_verifier_eval`）

## 概要

RLHF では **報酬モデル（RM）**、RLVR では **検証器（verifier）**、推論の途中を採点する場合は **過程報酬モデル（PRM）** が学習信号を作ります。これらの誤りはそのまま学習を歪め（報酬ハッキング）、評価にも同じ検証器が使われるため測定も歪めます。このクラスタは「報酬信号そのものをどう評価するか」を扱います。初期の **RewardBench** は 2 択の正答率で、上位が飽和しました。**RewardBench 2** は 4 択の best-of-4 形式で平均 20 ポイント難化し、「RewardBench の順位が高い RM が RLHF に最適とは限らない」ことも示しました。**PPE** は RM の評価値と RLHF 後の性能の相関を直接調べています。検証器については、**規則ベース（Math-Verify 等）は偽陰性が多く、モデルベースは精度が高いがハッキングされやすい** ことが報告されています。

## 評価対象と評価方法

```mermaid
graph TD
    RS["報酬信号の評価"]
    RS --> ORM["結果報酬モデル"]
    RS --> PRM["過程報酬モデル"]
    RS --> VER["検証器"]
    RS --> GEN["生成型 RM・審判"]
    ORM --> O1["選好ペアの正答率<br/>RewardBench・RM-Bench"]
    ORM --> O2["best-of-4<br/>RewardBench 2"]
    ORM --> O3["下流の RLHF 性能との相関<br/>PPE"]
    PRM --> P1["誤りステップの特定<br/>ProcessBench"]
    PRM --> P2["誤りの種類別<br/>PRMBench"]
    VER --> V1["規則ベース<br/>Math-Verify"]
    VER --> V2["モデルベース<br/>xVerify・General-Verifier"]
    VER --> V3["検証器ベンチマーク<br/>VerifyBench"]
```

| ベンチマーク | 対象 | 形式 | 規模 | 分かったこと |
|------------|------|------|------|-------------|
| RewardBench | ORM | 2 択（chosen / rejected） | 約 3k | 上位が飽和 |
| RM-Bench | ORM | 内容は同じで書式だけ違うペア | — | 書式の偏りに弱い |
| PPE | ORM | 静的指標と RLHF 後性能の相関 | — | 静的な正答率は下流性能の予測に限界 |
| RewardBench 2 | ORM | best-of-4、新規プロンプト | 1,865 | 平均 20 点低下。方策と同系統の RM が下流で有利 |
| ProcessBench | PRM | 最初の誤りステップを当てる | 3,400 | 既存 PRM はプロンプトした批評モデルに劣る |
| PRMBench | PRM | 9 種類の誤り | 6,216 問・83,456 ステップ | 最良でも人間に大きく劣る |
| VerifyBench | 検証器 | 参照解答との一致判定 | — | 分野横断で検証器の信頼性が低い |

## RM の評価指標

ペア形式の正答率は次のとおりです。

$$
\mathrm{Acc} = \frac{1}{N}\sum_{i=1}^{N} \mathbb{1}\left[r(x_i, y_i^{+}) > r(x_i, y_i^{-})\right]
$$

RewardBench 2 の best-of-4 形式では、正解 1 つと不正解 3 つの中で正解に最高点を付けた割合を数えます（偶然の正答率は 25%）。PRM の ProcessBench は、誤りを含む例での正答率 $A_{err}$ と誤りのない例での正答率 $A_{cor}$ の調和平均 $F_1 = 2A_{err}A_{cor}/(A_{err}+A_{cor})$ を使います。

## キーワード

- `RewardBench` / `RewardBench 2`
- `RM-Bench`
- `PPE (Preference Proxy Evaluations)`
- `best-of-N evaluation`
- `ProcessBench`
- `PRMBench`
- `process reward model`
- `VerifyBench`
- `Math-Verify`
- `rule-based verifier` / `model-based verifier`
- `false negative`
- `reward hacking`
- `generative reward model`
- `downstream RLHF correlation`

## 調査方針

- **検索クエリ**: `reward model benchmark downstream correlation`、`verifier false negative RLVR`、`process reward model evaluation benchmark`、`generative verifier benchmark`
- **情報源**: AllenAI（RewardBench）、LMArena（PPE）、Qwen チーム（ProcessBench）、HKUST（検証器の頑健性）
- **見るべき点**:
  - 静的な評価値（正答率）と、その RM で RL した後の方策の性能が相関するか
  - 検証器の偽陰性・偽陽性が RL の学習曲線と最終評価に与える影響
  - 審判 LLM のメタ評価（C2）との手法の共通点
- **読む順番**: RewardBench (2403.13787) → PPE (2410.14872) → RewardBench 2 (2506.01937) → ProcessBench (2412.06559) → 検証器の頑健性 (2505.22203) → RM サーベイ (2504.12328)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [RewardBench](https://arxiv.org/abs/2403.13787) | 論文 | 2024 | 対話・安全性・推論の選好ペアで RM を評価する最初の標準ベンチマーク |
| [RM-Bench](https://arxiv.org/abs/2410.16184) | 論文 | 2024 | 内容の微妙な差と書式の偏りに対する RM の感度を測る |
| [How to Evaluate Reward Models for RLHF (PPE)](https://arxiv.org/abs/2410.14872) | 論文 | 2024 | RM の評価値と RLHF 後の性能の相関を検証 |
| [RewardBench 2](https://arxiv.org/abs/2506.01937) | 論文 | 2025 | 新規プロンプト・best-of-4 形式。ICLR 2026 |
| [ProcessBench](https://arxiv.org/abs/2412.06559) | 論文 | 2024 | 数学解答の最初の誤りステップを特定させる PRM 評価 |
| [PRMBench](https://arxiv.org/abs/2501.03124) | 論文 | 2025 | 9 種類の誤りで PRM を細かく評価。ACL 2025 |
| [VerifyBench](https://arxiv.org/abs/2507.09884) | 論文 | 2025 | 分野横断で推論の検証器を評価 |
| [From Accuracy to Robustness: Rule- and Model-based Verifiers](https://arxiv.org/abs/2505.22203) | 論文 | 2025 | 規則ベースは偽陰性、モデルベースはハッキングに弱いことを示す |
| [A Comprehensive Survey of Reward Models](https://arxiv.org/abs/2504.12328) | サーベイ | 2025 | RM の分類と評価ベンチマークの整理 |
