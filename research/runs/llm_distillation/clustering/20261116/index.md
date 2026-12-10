# LLM 後学習（蒸留・強化学習・SFT）の評価 — データセット・タスク・評価手法のドメインマップ

## 調査パラメータ

- **調査タイプ**: 学術論文サーベイ
- **時間範囲**: 2022 – 2026（InstructGPT / RLHF の普及から 2026年11月まで）
- **生成日**: 2026-11-16
- **入力キーワード**: LLM, 知識蒸留 (KD), 強化学習 (RLHF / RLVR), 教師あり学習 (SFT), データセット, タスク, 評価手法, ベンチマーク
- **検索言語**: 英語
- **スコープ**: 手法そのものではなく、**それを評価するためのデータセット・タスク・評価プロトコル・指標**
- **位置づけ**: 同ドメインの前回 run（[2026-10-21 版: 蒸留のビジネス活用](/research/runs/llm_distillation/clustering/20261021/index)）が「蒸留の使われ方」を扱ったのに対し、本 run は「蒸留・RL・SFT で作ったモデルをどう測るか」を扱います。

## 全体像（Big Picture）

後学習（post-training）の評価は、2022–2023年には **MMLU などの知識ベンチマーク + MT-Bench / AlpacaEval などの LLM-as-a-judge** が中心でした。2024年末の OpenAI o1、2025年1月の **DeepSeek-R1** 以降、**検証可能な報酬による強化学習（RLVR）** と **推論トレースの蒸留** が主流になり、評価の重心は **数学・コードの正答率（AIME・MATH-500・LiveCodeBench）** に移りました。

その結果、2025年には評価そのものへの疑義が相次ぎました。

- **汚染**: Qwen2.5-Math が MATH-500 を暗記しており、「ランダム報酬でも性能が上がる」という結果の一部は汚染で説明できる（[2507.10532](https://arxiv.org/abs/2507.10532)）。
- **分散**: AIME のような 30 問のベンチマークでは、乱数シードだけで 10 ポイント以上ぶれ、報告された改善の多くがノイズの範囲内（[2504.07086](https://arxiv.org/abs/2504.07086)）。
- **指標の選び方**: pass@1 では RL が勝つが、pass@k（k が大きい）ではベースモデルが勝つ（[2504.13837](https://arxiv.org/abs/2504.13837)）。
- **報酬・検証器の信頼性**: 報酬モデルや Math-Verify のような規則ベースの検証器自体の誤りが、学習と評価の両方を歪める。

このため現在の評価研究は、(1) **新しいベンチマークを作る**、(2) **報酬モデル・検証器・審判 LLM を評価する**、(3) **評価プロトコルの統計的信頼性を担保する**、(4) **後学習で何が変わったか（能力の境界・忘却・汎化）を分析する** の 4 方向に分かれています。蒸留に固有の評価（生徒が教師からどれだけ学べたか）は、この大きな流れの一部として扱われるようになっています。

## 参考サーベイ・レビュー論文

| タイトル | 年 | 概要 | リンク |
|---------|----|------|-------|
| A Survey of Reinforcement Learning for Large Reasoning Models | 2025 | 推論モデル向け RL を報酬設計・方策最適化・サンプリングで整理。学習データ・環境・ベンチマークの一覧を含む | [arXiv 2509.08827](https://arxiv.org/abs/2509.08827) |
| 100 Days After DeepSeek-R1: A Survey on Replication Studies | 2025 | R1 再現研究のサーベイ。RLVR 用データセット（DeepScaleR・Big-Math・DeepMath 等）の比較表がある | [arXiv 2505.00551](https://arxiv.org/abs/2505.00551) |
| A Survey on Knowledge Distillation of Large Language Models (Xu et al.) | 2024 | LLM 蒸留を「アルゴリズム / スキル / 垂直領域」で整理。スキルごとの評価データにも触れる | [arXiv 2402.13116](https://arxiv.org/abs/2402.13116) |
| Survey on Knowledge Distillation for LLMs: Methods, Evaluation, and Application (Yang et al.) | 2024 | 蒸留の評価観点（性能保持・頑健性・効率）を章立てで扱う | [arXiv 2407.01885](https://arxiv.org/abs/2407.01885) |
| A Survey on LLM-as-a-Judge | 2024 | 審判 LLM の偏り（位置・長さ・自己優遇）と信頼性向上策 | [arXiv 2411.15594](https://arxiv.org/abs/2411.15594) |
| A Comprehensive Survey of Reward Models | 2025 | 選好データ収集・報酬モデル・その評価ベンチマーク | [arXiv 2504.12328](https://arxiv.org/abs/2504.12328) |
| A Survey on Data Contamination for Large Language Models | 2025 | 汚染の分類（学習段階別・ベンチマーク別）、検出法、汚染のない評価法 | [arXiv 2502.14425](https://arxiv.org/abs/2502.14425) |
| A Survey on Data Assessment and Selection for Instruction Tuning | 2024 | SFT データの品質・多様性・重要度による評価と選択 | [arXiv 2408.02085](https://arxiv.org/abs/2408.02085) |
| A Survey on Large Language Model Benchmarks | 2025 | 283 のベンチマークを「汎用能力 / 領域特化 / 目的特化」で分類 | [arXiv 2508.15361](https://arxiv.org/abs/2508.15361) |
| Stop Overthinking: A Survey on Efficient Reasoning for LLMs | 2025 | 推論長の効率化と、その評価方法・ベンチマーク | [arXiv 2503.16419](https://arxiv.org/abs/2503.16419) |

### サーベイの分類とクラスタの対応

単独で本テーマ全体を覆うサーベイは見つかりませんでした。各サーベイの分類軸を、次のようにクラスタへ割り当てています。

```mermaid
graph LR
    S1["RL for LRM サーベイ<br/>2509.08827"] --> R1["報酬設計"]
    S1 --> R2["学習資源 - データと環境"]
    S1 --> R3["ベンチマーク"]
    S2["LLM KD サーベイ<br/>2402.13116 / 2407.01885"] --> K1["スキル蒸留の評価"]
    S2 --> K2["性能保持・頑健性"]
    S3["LLM-as-a-Judge サーベイ<br/>2411.15594"] --> J1["審判の偏り"]
    S4["汚染サーベイ<br/>2502.14425"] --> D1["汚染検出・汚染のない評価"]
    S5["SFT データ評価サーベイ<br/>2408.02085"] --> F1["データ品質指標"]
    R1 --> C3["C3 報酬・検証器の評価"]
    R2 --> C4["C4 学習データセット"]
    R3 --> C1["C1 推論ベンチマーク"]
    R3 --> C8["C8 エージェント・非検証タスク"]
    K1 --> C5["C5 蒸留モデルの評価"]
    K2 --> C5
    J1 --> C2["C2 指示追従・対話評価"]
    D1 --> C7["C7 評価の信頼性"]
    F1 --> C4
    S1 -.分析研究.-> C6["C6 後学習の効果分析"]
```

## ドメインマップ

```mermaid
graph TD
    ROOT["LLM 後学習の評価"]
    ROOT --> T["何で学習するか"]
    ROOT --> M["何で測るか"]
    ROOT --> Q["測り方は正しいか"]

    T --> C4["C4 学習データセットと<br/>データ評価"]

    M --> C1["C1 推論ベンチマーク<br/>数学・科学・コード"]
    M --> C2["C2 指示追従・対話評価<br/>LLM-as-a-judge"]
    M --> C8["C8 エージェント・<br/>非検証領域のタスク"]
    M --> C5["C5 蒸留モデルの評価"]

    Q --> C3["C3 報酬モデル・検証器の評価"]
    Q --> C6["C6 後学習の効果分析<br/>能力境界・忘却・効率"]
    Q --> C7["C7 評価プロトコルの信頼性<br/>汚染・分散・再現性"]

    C4 -.汚染の発生源.-> C7
    C4 -.データ源が重なる.-> C1
    C3 -.同じ審判技術.-> C2
    C3 -.報酬が学習を左右.-> C6
    C7 -.再評価で結論が変わる.-> C6
    C5 -.pass@k で比較.-> C6
    C1 -.評価対象.-> C5
    C2 -.評価対象.-> C5
    C8 -.ルーブリック報酬.-> C3
```

### 時系列

```mermaid
timeline
    title 後学習の評価の変遷
    2022 : InstructGPT と RLHF
         : MMLU と BIG-bench による知識評価
    2023 : MT-Bench と Chatbot Arena
         : AlpacaEval と IFEval
         : MiniLLM 系の蒸留評価プロトコル
    2024 : RewardBench と LC AlpacaEval
         : LiveCodeBench と LiveBench
         : Tulu 3 の開発用と未見の評価分割
    2025 : DeepSeek-R1 と RLVR の普及
         : AIME と MATH-500 中心の評価
         : pass@k 論争と汚染・分散の指摘
         : RewardBench 2 と PRM ベンチマーク
    2026 : エージェント RL 環境の評価
         : ルーブリック報酬と非検証領域
         : on-policy 蒸留の評価
```

## クラスタ一覧

| # | クラスタ名 | ID | キーワード数 | 概要 |
|---|-----------|----|------------|------|
| 1 | 推論ベンチマーク（数学・科学・コード） | `reasoning_benchmarks` | 15 | RLVR・推論蒸留の主要評価。AIME / MATH-500 / GPQA / LiveCodeBench / HLE と、飽和・汚染への対策 |
| 2 | 指示追従・対話評価と LLM-as-a-judge | `instruction_following_judge` | 14 | SFT・RLHF・蒸留の汎用評価。IFEval / IFBench / AlpacaEval / Arena-Hard と審判の偏り |
| 3 | 報酬モデル・検証器・PRM の評価 | `reward_verifier_eval` | 14 | RL の報酬信号そのものの評価。RewardBench 1・2 / PPE / ProcessBench / VerifyBench |
| 4 | 学習データセットとデータ評価 | `training_datasets` | 15 | SFT・選好・RLVR 用データセットと、データ選択手法の評価方法 |
| 5 | 蒸留モデルの評価 | `distillation_eval` | 14 | 生徒が教師から何を学んだかの測り方。MiniLLM 系プロトコル、学習可能性の差、教師ハッキング |
| 6 | 後学習の効果分析（能力境界・忘却・効率） | `post_training_analysis` | 14 | pass@k による能力境界、SFT と RL の汎化の比較、忘却、推論の冗長さの評価 |
| 7 | 評価プロトコルの信頼性（汚染・分散・再現性） | `eval_reliability` | 14 | シード分散、誤差棒、汚染検出、評価ハーネスの標準化 |
| 8 | エージェント・非検証領域のタスクと評価 | `agentic_open_ended` | 14 | SWE-bench / τ-bench / Terminal-Bench、ルーブリック評価、整合性（迎合など） |

### 学習方式 × クラスタの対応

どの学習方式の評価で、どのクラスタが重要になるかを示します（◎ 中心、○ 関係あり、－ ほぼ無関係）。

| クラスタ | SFT | 蒸留（KD） | RLHF（選好） | RLVR（検証可能報酬） |
|---------|-----|-----------|-------------|-------------------|
| C1 推論ベンチマーク | ○ | ◎ | ○ | ◎ |
| C2 指示追従・対話 | ◎ | ◎ | ◎ | ○ |
| C3 報酬・検証器 | － | ○ | ◎ | ◎ |
| C4 学習データセット | ◎ | ◎ | ◎ | ◎ |
| C5 蒸留モデルの評価 | ○ | ◎ | － | ○ |
| C6 効果分析 | ◎ | ◎ | ○ | ◎ |
| C7 評価の信頼性 | ◎ | ◎ | ◎ | ◎ |
| C8 エージェント・非検証 | ○ | ○ | ◎ | ◎ |

## 推奨する読み進め方

```mermaid
flowchart LR
    A["C7 評価の信頼性<br/>測り方の前提"] --> B["C1 推論ベンチマーク"]
    A --> C["C2 指示追従・対話"]
    B --> D["C6 効果分析"]
    C --> D
    D --> E["C5 蒸留モデルの評価"]
    D --> F["C3 報酬・検証器"]
    F --> G["C8 エージェント・非検証"]
    E --> H["C4 学習データセット"]
    G --> H
```

1. **C7** で「どの数字を信じてよいか」の基準（シード数、誤差棒、汚染チェック）を先に押さえる
2. **C1・C2** で主要ベンチマークの中身と弱点を知る
3. **C6** で「RL・SFT・蒸留で実際に何が変わるか」を評価した研究を読む
4. 関心に応じて **C5（蒸留）** または **C3 → C8（RL の報酬と環境）** に進む
5. 最後に **C4** で学習データ側の評価と汚染の発生源を確認する

## クラスタ詳細

- [クラスタ 1: 推論ベンチマーク（数学・科学・コード）](cluster-01-reasoning-benchmarks.md)
- [クラスタ 2: 指示追従・対話評価と LLM-as-a-judge](cluster-02-instruction-following-judge.md)
- [クラスタ 3: 報酬モデル・検証器・PRM の評価](cluster-03-reward-verifier-eval.md)
- [クラスタ 4: 学習データセットとデータ評価](cluster-04-training-datasets.md)
- [クラスタ 5: 蒸留モデルの評価](cluster-05-distillation-eval.md)
- [クラスタ 6: 後学習の効果分析（能力境界・忘却・効率）](cluster-06-post-training-analysis.md)
- [クラスタ 7: 評価プロトコルの信頼性（汚染・分散・再現性）](cluster-07-eval-reliability.md)
- [クラスタ 8: エージェント・非検証領域のタスクと評価](cluster-08-agentic-open-ended.md)

## 調査上の注意

- 数値の多くは検索結果の要約に基づきます。正確な値は gather / retrieval 段階で原論文から確認してください。
- 2026年の論文（arXiv 26xx 番台）は査読前のプレプリントが多く含まれます。
- リーダーボードの数値は時点と集計サイトによって大きく異なるため、本マップでは扱っていません。
