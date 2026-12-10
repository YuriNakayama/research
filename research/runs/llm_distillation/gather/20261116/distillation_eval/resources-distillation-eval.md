# 蒸留の評価（`distillation_eval`） — リソース収集結果

## 収集パラメータ

- **対象リソース**: 学術論文
- **対象期間**: 2022 – 2026（基礎論文として 2021 年の 1 本を含む）
- **収集日**: 2026-11-16
- **入力元**: clustering 結果 [20261116-2 のクラスタ 1](/research/runs/llm_distillation/clustering/20261116-2/index)
- **スコープ**: 蒸留手法そのものではなく、蒸留モデルを評価するデータセット・タスク・評価プロトコル・指標と、蒸留の結果を測定・分析した研究

## 収集サマリ

| 領域 | 論文 | 特許 | 技術情報 | 事例 | 合計 |
|------|------|------|----------|------|------|
| 蒸留の評価 | 44 | – | – | – | 44 |

### サブ領域別の件数

| サブ領域 | 件数 | |
|---------|------|--|
| 推論蒸留（ベンチマーク・データ・OOD・初期研究） | 13 | `█████████████` |
| 教師・生徒分析（忠実度・capacity gap・学習可能性・teacher hacking・スケーリング） | 7 | `███████` |
| 蒸留の検出・定量化 | 4 | `████` |
| CoT 忠実性・機構解析 | 4 | `████` |
| white-box KD の標準評価 | 4 | `████` |
| on-policy 蒸留 / 蒸留と RL の比較 | 5 | `█████` |
| サーベイ | 3 | `███` |
| 圧縮ベンチマーク・評価プロトコル・安全性 | 4 | `████` |

## URL 検証結果

| 項目 | 件数 |
|------|------|
| 収集（arXiv の abs ページを取得した候補） | 50 |
| 検証済み（タイトル一致） | 50 |
| 不一致で除外 | 0 |
| アクセス不可で除外 | 0 |
| 検証済みだがスコープ外・重複で除外 | 6 |
| **掲載** | **44** |

掲載した論文はすべて arXiv の abs ページを WebFetch で取得し、タイトルの一致を確認しています。Venue は arXiv の Comments 欄または検索結果に基づき、不明なものは「arXiv」としました。

## 年次分布

```
2026 |███████                    7
2025 |█████████████████████████ 25
2024 |██████                     6
2023 |████                       4
2022 |█                          1
2021 |█                          1  (基礎論文)
```

2025 年に急増しています。2025 年 1 月の DeepSeek-R1 による推論蒸留の普及と、それに続く「蒸留で何が伝わるか」の分析研究が中心です。

## リソース関係図

```mermaid
graph LR
    subgraph WB["white-box KD の評価系"]
        MINI["MiniLLM 2306.08543"] --> DL["DistiLLM 2402.03898"]
        DL --> DL2["DistiLLM-2 2503.07067"]
        MINI --> AKL["AKL 2404.02657"]
    end
    subgraph OPD["on-policy 蒸留"]
        GKD["GKD 2306.13649"] --> LOPD["Lightning OPD 2604.13010"]
        MINI --> LOPD
        LOPD --> OPDG["OPD vs GRPO 2611.08453"]
    end
    subgraph RD["推論蒸留"]
        R1["DeepSeek-R1 2501.12948"] --> S1["s1 2501.19393"]
        R1 --> LIMO["LIMO 2502.03387"]
        R1 --> SKY["構造が重要 2502.07374"]
        R1 --> OT["OpenThoughts 2506.04178"]
        R1 --> SRC["教師の選択 2505.14464"]
    end
    subgraph TS["教師と生徒の関係"]
        STAN["Stanton 2106.05945"] --> CG["capacity gap 2311.07052"]
        CG --> DSL["Distillation Scaling Laws 2502.08606"]
        CG --> SMS["Small Models Struggle 2502.12143"]
        STAN --> GF["汎化と忠実度 2505.15442"]
        DSL --> STN["Strong Teacher Not Needed 2605.23857"]
        TH["Teacher Hacking 2502.02671"]
    end
    subgraph DET["蒸留の検出"]
        Q["定量化 2501.12619"] --> WHO["教師の特定 2502.06659"]
        WHO --> MOE["MoE 指紋 2510.16968"]
        MOE --> REF["参照チェックポイント 2607.09692"]
    end
    R1 -.比較.-> VS["RL vs 蒸留 2505.14216 / 2505.21067"]
    VS -.-> OPDG
```

## 全体の傾向

```mermaid
graph TD
    Q0["蒸留モデルをどう評価するか"]
    Q0 --> A["最終性能"]
    Q0 --> B["教師との関係"]
    Q0 --> C["推論の質"]
    Q0 --> D["コスト"]
    Q0 --> E["出所"]
    A --> A1["指示追従 5 データと ROUGE-L"]
    A --> A2["AIME・MATH500・GPQA・LCB"]
    B --> B1["忠実度と汎化の乖離"]
    B --> B2["強い教師が最良とは限らない"]
    C --> C1["正答率が上がっても推論は劣化しうる"]
    D --> D1["FLOPs・GPU 時間で RL と比較"]
    E --> E1["蒸留の検出と教師の特定"]
```

- **評価の型が 2 つに分かれる**: white-box KD は MiniLLM の評価系（Dolly / Self-Instruct / Vicuna / S-NI / UnNI、ROUGE-L と GPT-4 採点）を 4 本が踏襲しています。推論蒸留（13 本）は R1-Distill を基準に、AIME・MATH500・GPQA・LiveCodeBench で評価します。両者の結果は直接比べられません。
- **「強い教師ほど良い」は成り立たない**: capacity gap、学習可能性の差、CoT 蒸留の要因分析、汎化と忠実度の逆説、事前学習での蒸留、OpenThoughts の 6 本が別々の設定で同じ結論に達しています。OpenThoughts では QwQ の方が R1 より良い教師でした。
- **正答率だけでは推論の質を測れない**: CoT 忠実性の 4 本が、正答率と推論の忠実さが一致しないことを示しています。医療 CoT 蒸留では、正答率が上がった一方でステップ誤り率が 30.6% から 50.3% に悪化しました。
- **計算量を揃えた比較が始まった**: 蒸留と RL を pass@k や FLOPs で直接比べる研究が 2025–2026 年に 3 本現れました。OPD は外部教師だと GRPO に劣るが、自分の RL チェックポイントを教師にすると 1/50 の FLOPs で精度を取り戻す、という条件付きの結論です。
- **新しい評価軸としての「検出」**: 蒸留したかどうか・教師は誰かを測る研究が 4 本あり、知財・規約の問題と結びついています。

全体として、蒸留の評価は「教師にどれだけ近づいたか」という一次元の比較から、**最終性能・教師との関係・推論の質・コスト・出所** の 5 つを分けて測る方向に移っています。一方で、蒸留手法を共通の条件で比べる統一ベンチマークはまだなく、DC-CoT（CoT 蒸留のデータ面）と UniComp（圧縮全体）が部分的にその役割を担っている状況です。

---

## 学術論文

| # | 領域 | タイトル | 著者 | 年 | Venue | 概要 |
|---|------|---------|------|-----|-------|------|
| 1 | on-policy 蒸留と RL の比較 | [Unpacking the Compute Efficiency of Strong-to-Weak OPD against GRPO](https://arxiv.org/abs/2611.08453) | Zeyu Leo Liu et al. | 2026 | arXiv | 学習 FLOPs あたりの精度で OPD と GRPO を比較。外部教師では OPD が劣り応答長も膨らむが、自分の GRPO チェックポイントを教師にすると 1/50 の FLOPs で同精度に戻る |
| 2 | on-policy 蒸留 | [Lightning OPD: Efficient Post-Training for Large Reasoning Models with Offline On-Policy Distillation](https://arxiv.org/abs/2604.13010) | Yecheng Wu, Song Han, Han Cai | 2026 | arXiv | オフライン OPD の成立条件（teacher consistency）を示し、AIME24（8B で 69.9%）と学習効率（標準 OPD の 4 倍）で評価 |
| 3 | 蒸留の検出・定量化 | [Reference-Based Distillation Detection in LLMs](https://arxiv.org/abs/2607.09692) | Rajat Rawat et al. | 2026 | arXiv | 同系統の旧チェックポイントを参照にしたメンバーシップ推論で教師を特定。QwQ・R1・GPT-OSS の蒸留関係を推定 |
| 4 | CoT 忠実性 | [Better Accuracies, Worse Reasoning: A Step-Level Audit of Medical Chain-of-Thought Distillation](https://arxiv.org/abs/2605.28301) | Zhaoyang Jiang et al. | 2026 | arXiv | MedQA で正答率と ECE は改善したが、ステップ誤り率は 30.6% から 50.3% に悪化。答えの指標だけでは推論の劣化を見逃す |
| 5 | 教師・生徒分析 | [Strong Teacher Not Needed? On Distillation in LLM Pretraining](https://arxiv.org/abs/2605.23857) | Taiming Lu, Zhuang Liu | 2026 | NeurIPS 2026 | 事前学習での蒸留では弱い教師でも効く。教師を強くしても効果は頭打ち・逆転し、改善は OOD・下流タスクに出やすい |
| 6 | 圧縮ベンチマーク | [UniComp: A Unified Evaluation of Large Language Model Compression via Pruning, Quantization, and Distillation](https://arxiv.org/abs/2602.09130) | Jonathan von Rad, Yong Cao, Andreas Geiger | 2026 | EMNLP 2026 | 枝刈り・量子化・蒸留を性能・信頼性・効率の 3 軸、40 以上のデータセットで統一評価。知識は保たれ、推論・多言語・指示追従は劣化 |
| 7 | 圧縮ベンチマーク | [Benchmarking Distilled Language Models: Performance and Efficiency in Resource-Constrained Settings](https://arxiv.org/abs/2602.20164) | Sachin Gopal Wani et al. | 2026 | TPCTC 2025 | 蒸留 SLM を性能と計算コストで比較。8B の蒸留は通常学習より 2000 倍以上効率的と報告 |
| 8 | 蒸留の検出・定量化 | [Leave It to the Experts: Detecting Knowledge Distillation via MoE Expert Signatures](https://arxiv.org/abs/2510.16968) | Pingzhi Li et al. | 2025 | arXiv | MoE のルーティングを指紋にした蒸留検出（精度 94% 超）。蒸留チェックポイントのベンチマークも公開 |
| 9 | CoT 忠実性・機構解析 | [From Reasoning to Answer: Empirical, Attention-Based and Mechanistic Insights into Distilled DeepSeek R1 Models](https://arxiv.org/abs/2509.23676) | Jue Zhang et al. | 2025 | EMNLP 2025 | R1-Distill の 3 モデルで、推論が答えを因果的に決めていることを attention 解析と activation patching で確認 |
| 10 | 推論蒸留（OOD） | [Mitigating Spurious Correlations Between Question and Answer via Chain-of-Thought Correctness Perception Distillation](https://arxiv.org/abs/2509.05602) | Hongyan Xie et al. | 2025 | arXiv | ノイズのある CoT による見かけの相関に対処する CoPeD を、分布内・分布外の推論ベンチマークで評価 |
| 11 | CoT 忠実性 | [Analysing Chain of Thought Dynamics: Active Guidance or Unfaithful Post-hoc Rationalisation?](https://arxiv.org/abs/2508.19827) | Samuel Lewis-Lim et al. | 2025 | EMNLP 2025 | 指示チューニング・推論・推論蒸留モデルの CoT 依存度と忠実性を比較し、両者が一致しないことを示す |
| 12 | 推論蒸留（データ） | [OpenThoughts: Data Recipes for Reasoning Models](https://arxiv.org/abs/2506.04178) | Etash Guha et al. | 2025 | ICLR 2026 | 1,000 以上の統制実験で、AIME25・LCB・GPQA-D において R1-Distill-7B を 15〜20pt 上回る。良い教師はベンチマーク上の強さと一致しない |
| 13 | 蒸留と RL の比較 | [Why Distillation can Outperform Zero-RL: The Role of Flexible Reasoning](https://arxiv.org/abs/2505.21067) | Xiao Hu et al. | 2025 | arXiv | 920 例の蒸留が zero-RL を上回る。トークン頻度と認知行動の分析で蒸留モデルの推論の柔軟さを評価 |
| 14 | 推論蒸留ベンチマーク | [The Quest for Efficient Reasoning: A Data-Centric Benchmark to CoT Distillation](https://arxiv.org/abs/2505.18759) | Ruichen Zhang et al. | 2025 | arXiv | CoT 蒸留のデータ中心ベンチマーク DC-CoT。拡張・選択・混合の効果を分布内外とドメイン間転移で評価 |
| 15 | 教師・生徒分析（忠実度） | [On the Generalization vs Fidelity Paradox in Knowledge Distillation](https://arxiv.org/abs/2505.15442) | Suhas Kamasetty Ramesh et al. | 2025 | arXiv | 0.5〜7B・14 推論タスクで KD を統計分析。教師性能の影響は小さく、性能が上がっても推論の忠実度はずれる |
| 16 | 推論蒸留（教師の選択） | [Not All Correct Answers Are Equal: Why Your Distillation Source Matters](https://arxiv.org/abs/2505.14464) | Xiaoyu Tian et al. | 2025 | arXiv | 189 万クエリで 3 教師を比較。AIME・MATH500・LCB で AM-Thinking-v1 由来の生徒が最良 |
| 17 | 蒸留と RL の比較 | [Reinforcement Learning vs. Distillation: Understanding Accuracy and Capability in LLM Reasoning](https://arxiv.org/abs/2505.14216) | Minwu Kim et al. | 2025 | arXiv | pass@1（精度）と pass@k（能力）を分けて評価。蒸留は新しい知識を与える場合にだけ能力を上げる |
| 18 | CoT 忠実性 | [Measuring the Faithfulness of Thinking Drafts in Large Reasoning Models](https://arxiv.org/abs/2505.13774) | Zidi Xiong et al. | 2025 | arXiv | 反実仮想の介入で思考ドラフトの忠実性を測定。RL 系・蒸留系の 6 モデルで忠実性は部分的 |
| 19 | サーベイ | [Knowledge Distillation and Dataset Distillation of Large Language Models: Emerging Trends, Challenges, and Future Directions](https://arxiv.org/abs/2504.14772) | Luyang Fang et al. | 2025 | arXiv | KD とデータセット蒸留を統合的に整理し、包括的な評価プロトコルの必要性を論じる |
| 20 | white-box KD の標準評価 | [DistiLLM-2: A Contrastive Approach Boosts the Distillation of LLMs](https://arxiv.org/abs/2503.07067) | Jongwoo Ko et al. | 2025 | ICML 2025 | 対照型 KD を指示追従・数学・コード・選好整合・VLM で評価 |
| 21 | 推論蒸留（表現分析） | [Towards Understanding Distilled Reasoning Models: A Representational Approach](https://arxiv.org/abs/2503.03730) | David D. Baek, Max Tegmark | 2025 | ICLR 2025 Workshop | crosscoder で蒸留モデル固有の推論特徴の方向を見つけ、思考の長さを誘導できることを示す |
| 22 | 推論蒸留（要因） | [Unveiling the Key Factors for Distilling Chain-of-Thought Reasoning](https://arxiv.org/abs/2502.18001) | Xinghao Chen et al. | 2025 | ACL 2025 Findings | 4 教師 × 7 生徒 × 7 データセットで CoT の粒度・形式・教師の影響を測定。強い教師が最良とは限らない |
| 23 | 安全性評価 | [The Hidden Risks of Large Reasoning Models: A Safety Assessment of R1](https://arxiv.org/abs/2502.12659) | Kaiwen Zhou et al. | 2025 | arXiv | 蒸留した推論モデルは元の安全調整済みモデルより安全性が低く、思考過程は最終回答より危険 |
| 24 | 教師・生徒分析（学習可能性） | [Small Models Struggle to Learn from Strong Reasoners](https://arxiv.org/abs/2502.12143) | Yuetai Li et al. | 2025 | arXiv | 3B 以下は長い CoT や大きな教師から学びにくい（Learnability Gap）。Mix Distillation を MATH・AMC などで評価 |
| 25 | 教師・生徒分析（スケーリング） | [Distillation Scaling Laws](https://arxiv.org/abs/2502.08606) | Dan Busbridge et al. | 2025 | ICML 2025 | 計算量の配分から生徒の性能を予測するスケーリング則。蒸留が有利になる条件と capacity gap |
| 26 | 推論蒸留 | [LLMs Can Easily Learn to Reason from Demonstrations Structure, not content, is what matters!](https://arxiv.org/abs/2502.07374) | Dacheng Li et al. | 2025 | arXiv | 17k 件の R1 CoT で AIME24・LCB を評価。摂動実験で内容より構造が重要であることを示す |
| 27 | 蒸留の検出・定量化 | [Who Taught You That? Tracing Teachers in Model Distillation](https://arxiv.org/abs/2502.06659) | Somin Wadhwa et al. | 2025 | ACL 2025 Findings | 生徒の出力から教師を特定。n-gram では不十分で品詞テンプレートが有効 |
| 28 | 推論蒸留（少量データ） | [LIMO: Less is More for Reasoning](https://arxiv.org/abs/2502.03387) | Yixin Ye et al. | 2025 | COLM 2025 | 少量の厳選データで AIME24 63.3%・MATH500 95.6%、分布外で 45.8pt 改善 |
| 29 | 教師・生徒分析（teacher hacking） | [On Teacher Hacking in Language Model Distillation](https://arxiv.org/abs/2502.02671) | Daniil Tiapkin et al. | 2025 | ICML 2025 | 神託・教師・生徒の統制設定で教師ハッキングを測定。固定データで発生し、オンライン生成と多様性で抑えられる |
| 30 | 推論蒸留 | [s1: Simple test-time scaling](https://arxiv.org/abs/2501.19393) | Niklas Muennighoff et al. | 2025 | arXiv | s1K（1,000 件）の SFT と budget forcing で AIME24 を 50% から 57% へ。MATH でも評価 |
| 31 | 推論蒸留（基準モデル） | [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) | DeepSeek-AI et al. | 2025 | Nature 645 (2025) | R1-Distill 系列を公開。AIME・MATH・GPQA・LCB による蒸留モデル評価の基準 |
| 32 | 蒸留の検出・定量化 | [Quantification of Large Language Model Distillation](https://arxiv.org/abs/2501.12619) | Sunbowen Lee et al. | 2025 | arXiv | 自己認識の矛盾と応答類似度で蒸留度を測る。主要 LLM の多くは蒸留度が高い |
| 33 | 評価プロトコル（落とし穴） | [Knowledge Distillation Using Frontier Open-source LLMs: Generalizability and the Role of Synthetic Data](https://arxiv.org/abs/2410.18588) | Anup Shirgaonkar et al. | 2024 | arXiv | 405B から 8B / 70B への蒸留を評価。単純な評価は誤解を招くとして、正答率と人手・LLM 採点の併用を推奨 |
| 34 | サーベイ | [Survey on Knowledge Distillation for Large Language Models: Methods, Evaluation, and Application](https://arxiv.org/abs/2407.01885) | Chuanpeng Yang et al. | 2024 | arXiv | white-box / black-box の手法と、評価タスクごとの効果比較を整理 |
| 35 | 推論蒸留（OOD） | [Improve Student's Reasoning Generalizability through Cascading Decomposed CoTs Distillation](https://arxiv.org/abs/2405.19842) | Chengwei Dai et al. | 2024 | arXiv | CoT 蒸留の分布外での弱さを見かけの相関とみなし、CasCoD を分布内外で評価 |
| 36 | white-box KD の標準評価 | [Rethinking Kullback-Leibler Divergence in Knowledge Distillation for Large Language Models](https://arxiv.org/abs/2404.02657) | Taiqiang Wu et al. | 2024 | COLING 2025 | LLM の KD で逆 KL の mode-seeking 性が成り立たないことを示し、AKL を指標と GPT-4 採点で評価 |
| 37 | サーベイ | [A Survey on Knowledge Distillation of Large Language Models](https://arxiv.org/abs/2402.13116) | Xiaohan Xu et al. | 2024 | arXiv | アルゴリズム・スキル・応用分野の 3 本柱で KD を整理 |
| 38 | white-box KD の標準評価 | [DistiLLM: Towards Streamlined Distillation for Large Language Models](https://arxiv.org/abs/2402.03898) | Jongwoo Ko et al. | 2024 | ICML 2024 | skew KL による KD を MiniLLM と同じ評価系（Dolly 等 5 データ、ROUGE-L と GPT-4）で評価 |
| 39 | 教師・生徒分析（capacity gap） | [Towards the Law of Capacity Gap in Distilling Language Models](https://arxiv.org/abs/2311.07052) | Chen Zhang et al. | 2023 | ACL 2025 | 最適な教師の規模は生徒の規模にほぼ比例する |
| 40 | on-policy 蒸留（基礎） | [On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes](https://arxiv.org/abs/2306.13649) | Rishabh Agarwal et al. | 2023 | ICLR 2024 | GKD を要約・翻訳・算術推論・指示チューニングで評価 |
| 41 | white-box KD の標準評価 | [MiniLLM: On-Policy Distillation of Large Language Models](https://arxiv.org/abs/2306.08543) | Yuxian Gu et al. | 2023 | ICLR 2024 | 逆 KL KD を指示追従 5 データ（ROUGE-L と GPT-4）と exposure bias・キャリブレーション・長文生成で評価。標準プロトコルを確立 |
| 42 | 推論蒸留（初期） | [Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes](https://arxiv.org/abs/2305.02301) | Cheng-Yu Hsieh et al. | 2023 | ACL 2023 Findings | 根拠を教師信号にし、4 ベンチマークでデータ効率と規模効率を評価 |
| 43 | 推論蒸留（初期） | [Large Language Models Are Reasoning Teachers](https://arxiv.org/abs/2212.10071) | Namgyu Ho, Laura Schmid, Se-Young Yun | 2022 | ACL 2023 | Fine-tune-CoT を提案し、生徒が教師を上回る場合があることを示す |
| 44 | 教師・生徒分析（基礎・2022 以前） | [Does Knowledge Distillation Really Work?](https://arxiv.org/abs/2106.05945) | Samuel Stanton et al. | 2021 | NeurIPS 2021 | 教師との予測の一致（忠実度）と汎化性能は別物であることを示す（画像分類） |

---

## 収集できなかったもの

| 対象 | 理由 |
|------|------|
| Better Thinkers, Worse Believers（OPSD の CoT 忠実性） | NeurIPS 2026 のページのみで arXiv ID を確認できず |
| 蒸留手法の比較に特化した LLM 統一ベンチマーク | 該当なし。DC-CoT（#14）と UniComp（#6）が部分的に相当 |

## 次のステップ

- **論文の詳細調査**: research-retrieval スキルで、このリストの論文を詳しく調査できます
- **関連クラスタ**: [SFT の評価](/research/runs/llm_distillation/gather/20261116/sft_eval/resources-sft-eval)、[RL の評価](/research/runs/llm_distillation/gather/20261116/rl_eval/resources-rl-eval)
