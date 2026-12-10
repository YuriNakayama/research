# 教師あり学習の評価（`sft_eval`） — リソース収集結果

## 収集パラメータ

- **対象リソース**: 学術論文
- **対象期間**: 2022 – 2026（基礎論文として 2021 年の FLAN を含む）
- **収集日**: 2026-11-16
- **入力元**: clustering 結果 [20261116-2 のクラスタ 2](/research/runs/llm_distillation/clustering/20261116-2/index)
- **スコープ**: SFT・instruction tuning の手法そのものではなく、指示チューニング済みモデルを評価するデータセット・タスク・評価プロトコル・指標と、SFT で何が変わるかを測定した研究

## 収集サマリ

| 領域 | 論文 | 特許 | 技術情報 | 事例 | 合計 |
|------|------|------|----------|------|------|
| 教師あり学習の評価 | 46 | – | – | – | 46 |

### サブ領域別の件数

| サブ領域 | 件数 | |
|---------|------|--|
| データの評価・選択 | 9 | `█████████` |
| 対話評価・LLM-as-a-judge・メタ評価 | 8 | `████████` |
| 忘却・汎化（SFT と RL の比較を含む） | 8 | `████████` |
| 評価スイート・評価プロトコル | 6 | `██████` |
| 指示追従ベンチマーク | 5 | `█████` |
| SFT が変えるもの（表層的な整合・模倣・知識） | 5 | `█████` |
| 未見タスクへの汎化（held-out） | 4 | `████` |
| 汚染 | 1 | `█` |

## URL 検証結果

| 項目 | 件数 |
|------|------|
| 収集（arXiv の abs ページを取得した候補） | 49 |
| 検証済み（タイトル一致） | 49 |
| 不一致で除外 | 0 |
| アクセス不可で除外 | 0 |
| 検証済みだがスコープ外・重複で除外 | 3 |
| **掲載** | **46** |

除外した 3 本は、汎用の指示チューニングサーベイ（2308.10792）、#13・#7 と内容が重なる Chasing Random（2410.15225）、ベンチマーク汚染ではなくデータ破損への感度を扱う 2511.06763 です。Venue は arXiv の Comments 欄または検索結果に基づきます。LIMA・URIAL・AlpaGasus・Chatbot Arena・Flan Collection・WildBench など一部の Venue は、Comments 欄に記載がなく検索結果などから補ったもので、retrieval 段階で確認が必要です。

## 年次分布

```
2026 |█                    1
2025 |████████             8
2024 |███████████████     15
2023 |███████████████████ 19
2022 |██                   2
2021 |█                    1  (基礎論文)
```

蒸留や RL と違い、2023 年が最多です。ChatGPT 直後の 2023 年に、指示チューニングの評価手法（MT-Bench・AlpacaEval・IFEval）とデータ評価（LIMA・AlpaGasus）がまとめて出たためです。2025 年以降は、忘却や RL との比較といった「SFT で何が失われるか」の分析が中心になっています。

## リソース関係図

```mermaid
graph LR
    subgraph HO["未見タスクへの汎化"]
        FLAN["FLAN 2109.01652"] --> SNI["Super-NI 2204.07705"]
        FLAN --> FP["Flan-PaLM 2210.11416"]
        FP --> FC["Flan Collection 2301.13688"]
    end
    subgraph SUITE["AI2 系の評価スイート"]
        CAM["Camels 2306.04751"] --> T2["Tulu 2 2311.10702"]
        T2 --> T3["Tulu 3 2411.15124"]
        OL["OLMES 2406.08446"] --> T3
    end
    subgraph JUDGE["対話評価と審判"]
        MT["MT-Bench 2306.05685"] --> CA["Chatbot Arena 2403.04132"]
        AF["AlpacaFarm 2305.14387"] --> LC["LC AlpacaEval 2404.04475"]
        CA --> AH["Arena-Hard 2406.11939"]
        CA --> WB["WildBench 2406.04770"]
        LLMBAR["LLMBar 2310.07641"] --> JS["Judge サーベイ 2411.15594"]
    end
    subgraph IF["指示追従"]
        IFE["IFEval 2311.07911"] --> MIF["Multi-IF 2410.15553"]
        IFE --> IFB["IFBench 2507.02833"]
        FB["FollowBench 2310.20410"]
        INFO["InFoBench 2401.03601"]
    end
    subgraph DATA["データの評価と選択"]
        LIMA["LIMA 2305.11206"] --> AG["AlpaGasus 2307.08701"]
        AG --> IFD["IFD 2308.12032"]
        AG --> DEITA["Deita 2312.15685"]
        AG --> LONG["Long Is More 2402.04833"]
        LESS["LESS 2402.04333"] --> LS["大規模データ選択 2503.01807"]
        RS["ランダム選択 2410.09335"] --> LS
    end
    subgraph SA["SFT が変えるもの"]
        LIMA --> URIAL["URIAL 2312.01552"]
        FPR["False Promise 2305.15717"]
        HAL["新知識と幻覚 2405.05904"]
    end
    subgraph FG["忘却と汎化"]
        CF["継続 SFT の忘却 2308.08747"] --> SPF["見かけの忘却 2501.13453"]
        SMR["SFT は暗記 2501.17161"] --> MT2["数学からの転移 2507.00432"]
        SMR --> RZ["RL's Razor 2509.04259"]
        SMR --> RG["条件付き分析 2604.06628"]
        LR["学習率 2509.20758"]
    end
    LONG -.長さバイアス.-> LC
    CA -.人手の基準.-> LONG
```

## 全体の傾向

```mermaid
graph TD
    Q0["SFT モデルをどう評価するか"]
    Q0 --> A["何ができるようになったか"]
    Q0 --> B["どのデータが効いたか"]
    Q0 --> C["何が変わり何が失われたか"]
    A --> A1["未見タスク群での正答率"]
    A --> A2["対話の勝率と審判の偏り"]
    A --> A3["検証可能な指示の充足率"]
    B --> B1["強い基準線: 長さ選択とランダム選択"]
    B --> B2["候補集合の規模で結論が変わる"]
    C --> C1["主に文体が変わる"]
    C --> C2["新知識は幻覚を増やす"]
    C --> C3["忘却は条件次第"]
```

- **データ選択の評価は強い基準線に負けやすい**: データ評価の 9 本のうち、AlpaGasus・IFD・Deita が示した「少量の高品質データで勝つ」という結果は、長い応答を選ぶだけの Long Is More や、ランダム選択（2410.09335・2503.01807）を基準にすると崩れます。特に数百万件規模の候補集合では、多くの手法がランダム選択に劣ります。
- **「SFT は主に形式を教える」という一連の測定**: LIMA が仮説を出し、URIAL がトークン分布の差はほぼ文体のトークンに限られることを測り、False Promise は模倣モデルが文体を真似ているだけと示しました。さらに 2405.05904 は、SFT で新しい事実を学ぶほど幻覚が増えることを測定しています（5 本）。
- **審判 LLM の偏りを補正する系譜**: MT-Bench が長さ・位置の偏りを指摘し、AlpacaEval LC が長さを補正し、Arena-Hard と WildBench は Chatbot Arena との相関で妥当性を示しました。LLMBar と Judge サーベイは、審判そのものを評価するメタ評価の流れです（8 本）。
- **指示追従の評価は 2 つの系統に分かれる**: 機械的に検証できる IFEval 系（Multi-IF・IFBench）と、LLM が採点する細かい要件別の評価（FollowBench・InFoBench・FLASK）です。IFBench は IFEval への過学習を検出しています。
- **忘却と汎化の結論は条件次第になってきた**: 「SFT は暗記し RL は汎化する」、数学 SFT は他分野へ転移しにくい、KL で忘却を予測できる、という結果がある一方、学習率を下げれば劣化は小さい（2509.20758）、推論 SFT の汎化は学習の長さ・データ品質・ベースモデルに左右される（2604.06628）、忘却に見える低下の多くは知識の喪失ではない（2501.13453）、という反論が出ています（8 本）。

SFT の評価は、FLAN 期の「未見タスク群での正答率」から、対話期の「審判 LLM による勝率」、そして現在の「何が変わり何が失われたか」の分析へと重心が移ってきました。データの評価では強い基準線（長さ・ランダム）を置くことが事実上の必須条件になり、忘却の評価では測る条件（学習率・学習の長さ・評価の解釈）をそろえないと結論が逆転しうる、という点が最も重要な教訓です。

---

## 学術論文

| # | 領域 | タイトル | 著者 | 年 | Venue | 概要 |
|---|------|---------|------|-----|-------|------|
| 1 | SFT と RL・汎化 | [Rethinking Generalization in Reasoning SFT: A Conditional Analysis on Optimization, Data, and Model Capability](https://arxiv.org/abs/2604.06628) | Qihan Ren et al. | 2026 | COLM 2026 | 推論 SFT の分布外汎化は学習の長さ・データ品質・ベースモデルの能力に左右され、「汎化しない」は学習不足の産物になりうると示す。OOD 精度の低下と回復、安全性の劣化も測定 |
| 2 | 忘却（SFT） | [SFT Doesn't Always Hurt General Capabilities: Revisiting Domain-Specific Fine-Tuning in LLMs](https://arxiv.org/abs/2509.20758) | Jiacheng Lin et al. | 2025 | ICLR 2026 | 領域特化 SFT 後の汎用能力の低下を測定し、小さい学習率で大きく抑えられることを示す。領域性能と汎用性能のトレードオフを評価軸に整理 |
| 3 | 忘却（SFT と RL） | [RL's Razor: Why Online Reinforcement Learning Forgets Less](https://arxiv.org/abs/2509.04259) | Idan Shenfeld et al. | 2025 | ICLR 2026 | 同じ新タスク精度でも SFT は RL より事前の能力を多く失う。忘却量は新タスク上でのベースモデルとの KL で予測できる |
| 4 | SFT と RL・転移 | [Does Math Reasoning Improve General LLM Capabilities? Understanding Transferability of LLM Reasoning](https://arxiv.org/abs/2507.00432) | Maggie Huan et al. | 2025 | arXiv | 数学データで SFT と RL をしたモデルを他分野で評価。RL は転移し SFT は汎用能力を忘れやすい。転移指標と表現・トークン分布の変化を分析 |
| 5 | 指示追従ベンチマーク | [Generalizing Verifiable Instruction Following](https://arxiv.org/abs/2507.02833) | Valentina Pyatkin et al. | 2025 | NeurIPS 2025 D&B | IFEval 型の制約に過学習したモデルが未知の制約に汎化しないことを示す IFBench を提案 |
| 6 | 忘却（SFT） | [Improved Supervised Fine-Tuning for Large Language Models to Mitigate Catastrophic Forgetting](https://arxiv.org/abs/2506.09428) | Fei Ding et al. | 2025 | arXiv | ベースモデルの指示分布を再構成した合成データを混ぜる SFT。領域性能と汎用ベンチマークを同時に測って忘却抑制を評価 |
| 7 | データ選択の評価 | [Large-Scale Data Selection for Instruction Tuning](https://arxiv.org/abs/2503.01807) | Hamish Ivison et al. | 2025 | arXiv | 数百万件の候補集合から選ぶ設定で既存手法を比較し、多くがランダム選択に劣ることを示す。データ選択の評価は規模に依存する |
| 8 | SFT と RL・汎化 | [SFT Memorizes, RL Generalizes: A Comparative Study of Foundation Model Post-training](https://arxiv.org/abs/2501.17161) | Tianzhe Chu et al. | 2025 | ICML 2025 | GeneralPoints と V-IRL の規則・視覚の変種で分布外汎化を比較。分布内外を分けた後学習評価の代表例 |
| 9 | 忘却（評価の解釈） | [Spurious Forgetting in Continual Learning of Language Models](https://arxiv.org/abs/2501.13453) | Junhao Zheng et al. | 2025 | ICLR 2025 | 継続的な指示チューニングでの性能低下の多くは知識の喪失ではなく、タスクへの整合の喪失（見かけの忘却）だと示す |
| 10 | LLM-as-a-judge | [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594) | Jiawei Gu et al. | 2024 | arXiv | 審判 LLM の信頼性向上策・偏り・メタ評価ベンチマークを体系化 |
| 11 | 評価スイート | [Tulu 3: Pushing Frontiers in Open Language Model Post-Training](https://arxiv.org/abs/2411.15124) | Nathan Lambert et al. | 2024 | arXiv | 開発用と未見用に分けた評価スイートと除染手順を公開。SFT・DPO・RLVR の各段階の効果を技能別に測る |
| 12 | 指示追従ベンチマーク | [Multi-IF: Benchmarking LLMs on Multi-Turn and Multilingual Instructions Following](https://arxiv.org/abs/2410.15553) | Yun He et al. | 2024 | arXiv | IFEval を多ターン・8 言語に拡張。ターン数の増加や非ラテン文字の言語で精度が下がる |
| 13 | データ選択の評価 | [Rethinking Data Selection at Scale: Random Selection is Almost All You Need](https://arxiv.org/abs/2410.09335) | Tingyu Xia et al. | 2024 | arXiv | 100 万件規模の SFT データで、品質・多様性による選択がランダム選択とほぼ同等以下と示す |
| 14 | データ選択サーベイ | [Unleashing the Power of Data Tsunami: A Comprehensive Survey on Data Assessment and Selection for Instruction Tuning of Language Models](https://arxiv.org/abs/2408.02085) | Yulei Qin et al. | 2024 | TMLR | 指示データの品質・多様性・重要度の評価指標と選択手法を体系化し、汚染チェックの必要性も整理 |
| 15 | 評価プロトコル | [From Crowdsourced Data to High-Quality Benchmarks: Arena-Hard and BenchBuilder Pipeline](https://arxiv.org/abs/2406.11939) | Tianle Li et al. | 2024 | arXiv | Chatbot Arena のクエリから難問を自動抽出。分離度と人間の選好との一致でベンチマークの品質を評価 |
| 16 | 評価プロトコル | [OLMES: A Standard for Language Model Evaluations](https://arxiv.org/abs/2406.08446) | Yuling Gu et al. | 2024 | Findings of NAACL 2025 | プロンプト形式・few-shot・正規化の違いでスコアが変わる問題に対し、再現可能な標準評価手順を提案 |
| 17 | 対話評価 | [WildBench: Benchmarking LLMs with Challenging Tasks from Real Users in the Wild](https://arxiv.org/abs/2406.04770) | Bill Yuchen Lin et al. | 2024 | ICLR 2025 | 実ユーザーの対話から 1,024 の難しいタスクを選び、チェックリスト付きで採点。Arena の Elo と高く相関 |
| 18 | SFT が変えるもの（知識） | [Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?](https://arxiv.org/abs/2405.05904) | Zorik Gekhman et al. | 2024 | EMNLP 2024 | 未知の知識は学習が遅く、学習されるほど幻覚が線形に増えることを閉じた QA で測定 |
| 19 | 対話評価 | [Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators](https://arxiv.org/abs/2404.04475) | Yann Dubois et al. | 2024 | COLM 2024 | 長さの偏りを回帰で制御する LC 勝率。Chatbot Arena との相関が向上し、長さの操作に強くなる |
| 20 | 人間の選好による評価 | [Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference](https://arxiv.org/abs/2403.04132) | Wei-Lin Chiang et al. | 2024 | ICML 2024 | クラウドソーシングの対戦形式の評価基盤と統計的ランキング。多くの自動評価の基準として使われる |
| 21 | データ選択（長さの基準線） | [Long Is More for Alignment: A Simple but Tough-to-Beat Baseline for Instruction Fine-Tuning](https://arxiv.org/abs/2402.04833) | Hao Zhao et al. | 2024 | ICML 2024 | 長い応答の 1,000 件を選ぶだけで LIMA・AlpaGasus に勝つ。データ選択の評価に必須の強い基準線 |
| 22 | データ選択（目的タスク） | [LESS: Selecting Influential Data for Targeted Instruction Tuning](https://arxiv.org/abs/2402.04333) | Mengzhou Xia et al. | 2024 | ICML 2024 | 勾配の類似度で選んだ 5% のデータが全データ学習を上回ることを MMLU・TyDiQA・BBH で評価 |
| 23 | データ選択サーベイ | [A Survey on Data Selection for LLM Instruction Tuning](https://arxiv.org/abs/2402.05123) | Bolin Zhang et al. | 2024 | JAIR 2025 | データ選択手法を分類し、評価基準が手法ごとにばらばらで統一基準が欠けていると指摘 |
| 24 | 指示追従ベンチマーク | [InFoBench: Evaluating Instruction Following Ability in Large Language Models](https://arxiv.org/abs/2401.03601) | Yiwei Qin et al. | 2024 | Findings of ACL 2024 | 指示を yes / no の細かい要件に分解する DRFR 指標と 500 指示のベンチマーク。GPT-4 採点の信頼性を人手と比較 |
| 25 | データ品質指標 | [What Makes Good Data for Alignment? A Comprehensive Study of Automatic Data Selection in Instruction Tuning](https://arxiv.org/abs/2312.15685) | Wei Liu et al. | 2023 | ICLR 2024 | 複雑さ・品質・多様性の 3 軸でデータの測り方を比較。Deita で約 6K 件の SFT が大規模データに匹敵 |
| 26 | SFT が変えるもの（表層的な整合） | [The Unlocking Spell on Base LLMs: Rethinking Alignment via In-Context Learning](https://arxiv.org/abs/2312.01552) | Bill Yuchen Lin et al. | 2023 | ICLR 2024 | ベースと SFT・RLHF 後のトークン分布の差は主に文体のトークンに限られる。調整不要の URIAL が SFT モデルに匹敵 |
| 27 | 評価スイート | [Camels in a Changing Climate: Enhancing LM Adaptation with Tulu 2](https://arxiv.org/abs/2311.10702) | Hamish Ivison et al. | 2023 | arXiv | SFT・DPO・QLoRA を知識・推論・多言語・コード・自由生成で評価し、評価軸ごとの乖離を示す |
| 28 | 汚染 | [Rethinking Benchmark and Contamination for Language Models with Rephrased Samples](https://arxiv.org/abs/2311.04850) | Shuo Yang et al. | 2023 | arXiv | 言い換えたテスト例が n-gram 検出をすり抜け、それで微調整すると MMLU などが大きく水増しされることを示す |
| 29 | 指示追従ベンチマーク | [Instruction-Following Evaluation for Large Language Models](https://arxiv.org/abs/2311.07911) | Jeffrey Zhou et al. | 2023 | arXiv | 機械的に検証できる 25 種の指示による IFEval。審判 LLM に頼らない再現可能な評価 |
| 30 | 指示追従ベンチマーク | [FollowBench: A Multi-level Fine-grained Constraints Following Benchmark for Large Language Models](https://arxiv.org/abs/2310.20410) | Yuxin Jiang et al. | 2023 | ACL 2024 | 制約を 1〜5 段階で増やして 5 種の制約追従を評価。制約が増えると全モデルが大きく低下 |
| 31 | LLM-as-a-judge のメタ評価 | [Evaluating Large Language Models at Evaluating Instruction Following](https://arxiv.org/abs/2310.07641) | Zhiyuan Zeng et al. | 2023 | ICLR 2024 | 指示追従を正しく判定できるかを測る LLMBar。表層的な魅力に惑わされる審判の弱点を示す |
| 32 | 忘却（継続 SFT） | [An Empirical Study of Catastrophic Forgetting in Large Language Models During Continual Fine-tuning](https://arxiv.org/abs/2308.08747) | Yun Luo et al. | 2023 | arXiv | 継続的な指示微調整で領域知識・推論・読解の忘却を測定。規模が大きいほど忘却が増える |
| 33 | データ品質指標（IFD） | [From Quantity to Quality: Boosting LLM Performance with Self-Guided Data Selection for Instruction Tuning](https://arxiv.org/abs/2308.12032) | Ming Li et al. | 2023 | NAACL 2024 | 指示の有無による応答損失の比（IFD）でサンプルの難しさを測り、約 10% のデータで全データ以上の性能 |
| 34 | 細かい技能別の評価 | [FLASK: Fine-grained Language Model Evaluation based on Alignment Skill Sets](https://arxiv.org/abs/2307.10928) | Seonghyeon Ye et al. | 2023 | ICLR 2024 | 12 の技能単位で採点するプロトコル。全体スコアより人手とモデル評価の相関が高まる |
| 35 | データ選択（LLM 採点） | [AlpaGasus: Training A Better Alpaca with Fewer Data](https://arxiv.org/abs/2307.08701) | Lichang Chen et al. | 2023 | ICLR 2024 | ChatGPT で採点して 9K 件に絞った SFT が 52K 件の Alpaca を上回ることを GPT-4 採点と人手で評価 |
| 36 | 対話評価・LLM-as-a-judge | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) | Lianmin Zheng et al. | 2023 | NeurIPS 2023 D&B | 多ターンの MT-Bench を提案。GPT-4 採点は人間と 80% 以上一致するが、位置・冗長さ・自己優遇の偏りがある |
| 37 | 評価スイート | [INSTRUCTEVAL: Towards Holistic Evaluation of Instruction-Tuned Large Language Models](https://arxiv.org/abs/2306.04757) | Yew Ken Chia et al. | 2023 | SCALE-LLM 2024 | 問題解決・文章作成・価値観の整合の 3 軸で評価。指示データの品質が性能を最も左右する |
| 38 | 評価スイート | [How Far Can Camels Go? Exploring the State of Instruction Tuning on Open Resources](https://arxiv.org/abs/2306.04751) | Yizhong Wang et al. | 2023 | NeurIPS 2023 D&B | 12 種の公開指示データを知識・推論・多言語・コード・自由生成・安全性で比較。選好評価と能力ベンチマークが乖離 |
| 39 | SFT が変えるもの（模倣） | [The False Promise of Imitating Proprietary LLMs](https://arxiv.org/abs/2305.15717) | Arnav Gudibande et al. | 2023 | ICLR 2024 | ChatGPT の出力で SFT した模倣モデルは人手評価では高いが、狙いを定めた自動評価では差が縮まらず、主に文体を模倣している |
| 40 | 評価基盤（シミュレーション） | [AlpacaFarm: A Simulation Framework for Methods that Learn from Human Feedback](https://arxiv.org/abs/2305.14387) | Yann Dubois et al. | 2023 | NeurIPS 2023 | LLM による擬似アノテータと自動評価（AlpacaEval の前身）を作り、人間評価のランキングとの一致を検証 |
| 41 | SFT が変えるもの（指示の理解） | [Do Models Really Learn to Follow Instructions? An Empirical Study of Instruction Tuning](https://arxiv.org/abs/2305.11383) | Po-Nien Kung et al. | 2023 | ACL 2023 (short) | 出力空間の情報だけの指示や誤った例で学習しても性能が同等。未見タスク評価の改善は表層的な手がかりに由来しうる |
| 42 | 表層的な整合・少量データ | [LIMA: Less Is More for Alignment](https://arxiv.org/abs/2305.11206) | Chunting Zhou et al. | 2023 | NeurIPS 2023 | 1,000 件の SFT を人手比較で評価し、知識は事前学習で得られ SFT は形式を教えるという仮説を提示 |
| 43 | 未見タスクへの汎化 | [The Flan Collection: Designing Data and Methods for Effective Instruction Tuning](https://arxiv.org/abs/2301.13688) | Shayne Longpre et al. | 2023 | ICML 2023 | held-in / held-out（MMLU・BBH）でアブレーションを評価し、タスク混合とプロンプト形式の効果を定量化 |
| 44 | 未見タスクへの汎化 | [Scaling Instruction-Finetuned Language Models](https://arxiv.org/abs/2210.11416) | Hyung Won Chung et al. | 2022 | JMLR | タスク数・モデル規模・CoT データのスケーリングを MMLU・BBH・TyDiQA・MGSM の held-out 評価で測定 |
| 45 | 未見タスクへの汎化 | [Super-NaturalInstructions: Generalization via Declarative Instructions on 1600+ NLP Tasks](https://arxiv.org/abs/2204.07705) | Yizhong Wang et al. | 2022 | EMNLP 2022 | 1,616 タスクのベンチマーク。タスク種別単位の分割で未見タスクへの汎化を ROUGE-L で測る標準プロトコル |
| 46 | 未見タスクへの汎化（基礎・2022 以前） | [Finetuned Language Models Are Zero-Shot Learners](https://arxiv.org/abs/2109.01652) | Jason Wei et al. | 2021 | ICLR 2022 | タスク群ごとに除外する評価設計で指示チューニングのゼロショット汎化を示した FLAN。held-out 評価の原型 |

---

## 他クラスタとの重なり

| 論文 | 重なるクラスタ | 理由 |
|------|-------------|------|
| #3 RL's Razor、#4 数学からの転移、#8 SFT は暗記 | RL の評価 | SFT と RL を同じ条件で比べた研究のため両方に掲載 |
| #42 LIMA、#26 URIAL | 蒸留の評価 | 少量データによる SFT は推論蒸留（s1・LIMO）の評価設計の土台 |

## 次のステップ

- **論文の詳細調査**: research-retrieval スキルで、このリストの論文を詳しく調査できます
- **関連クラスタ**: [蒸留の評価](/research/runs/llm_distillation/gather/20261116/distillation_eval/resources-distillation-eval)、[RL の評価](/research/runs/llm_distillation/gather/20261116/rl_eval/resources-rl-eval)
