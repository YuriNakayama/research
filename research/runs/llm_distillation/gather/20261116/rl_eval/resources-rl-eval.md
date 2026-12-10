# 強化学習の評価（`rl_eval`） — リソース収集結果

## 収集パラメータ

- **対象リソース**: 学術論文
- **対象期間**: 2022 – 2026
- **収集日**: 2026-11-16
- **入力元**: clustering 結果 [20261116-2 のクラスタ 3](/research/runs/llm_distillation/clustering/20261116-2/index)
- **スコープ**: RL アルゴリズムそのものではなく、RLHF・RLVR で学習したモデルとその報酬信号を評価するデータセット・タスク・環境・評価プロトコル・指標と、RL で何が変わるかを測定した研究

## 収集サマリ

| 領域 | 論文 | 特許 | 技術情報 | 事例 | 合計 |
|------|------|------|----------|------|------|
| 強化学習の評価 | 41 | – | – | – | 41 |

### サブ領域別の件数

報酬信号の評価が 12 本、方策の評価（ベンチマーク・環境）が 12 本、改善の真偽と副作用の分析が 15 本、サーベイが 2 本です。

| 層 | サブ領域 | 件数 | |
|----|---------|------|--|
| 報酬信号 | 報酬モデル・審判の評価 | 6 | `██████` |
| 報酬信号 | 過程報酬モデル（PRM）の評価 | 3 | `███` |
| 報酬信号 | 検証器の評価 | 3 | `███` |
| 方策 | 推論ベンチマーク・RLVR 環境 | 6 | `██████` |
| 方策 | エージェントの評価・環境 | 4 | `████` |
| 方策 | 正解のない領域・ルーブリック | 2 | `██` |
| 分析 | 改善の真偽（pass@k・汚染・偽の報酬・再現性・エントロピー） | 5 | `█████` |
| 分析 | 忘却・転移 | 4 | `████` |
| 分析 | 過最適化・報酬ハッキング・迎合 | 5 | `█████` |
| 分析 | RL 計算量のスケーリング | 1 | `█` |
| – | サーベイ | 2 | `██` |

## URL 検証結果

| 項目 | 件数 |
|------|------|
| 収集（arXiv の abs ページを取得した候補） | 41 |
| 検証済み（タイトル一致） | 41 |
| 不一致で除外 | 0 |
| アクセス不可で除外 | 0 |
| **掲載** | **41** |

LMRL Gym は検索結果から arXiv ID を確認できなかったため、候補に入れていません。Venue は arXiv の Comments 欄・journal-ref または検索結果で確認できたものだけを記載し、それ以外は「arXiv」としました。

## 年次分布

```
2025 |████████████████████████████ 28
2024 |██████████                   10
2023 |██                            2
2022 |█                             1
```

2025 年に集中しています。DeepSeek-R1（2025 年 1 月）以降の RLVR の普及に伴い、検証器・PRM の評価と、「その改善は本物か」を問う分析研究（pass@k・偽の報酬・汚染・再現性）が一気に増えました。2026 年の論文は今回の収集範囲では見つかっていません（カバレッジの空白として下に記載）。

## リソース関係図

```mermaid
graph LR
    subgraph RM["報酬モデルの評価"]
        RB["RewardBench 2403.13787"] --> PPE["PPE 2410.14872"]
        RB --> RMB["RM-Bench 2410.16184"]
        RB --> RB2["RewardBench 2 2506.01937"]
        JB["JudgeBench 2410.12784"]
    end
    subgraph PRM["過程報酬モデル"]
        PB["ProcessBench 2412.06559"] --> LS["Lessons of PRM 2501.07301"]
        PB --> PRMB["PRMBench 2501.03124"]
    end
    subgraph VER["検証器"]
        VB1["VerifyBench 参照ベース 2505.15801"]
        VB2["VerifyBench 分野横断 2507.09884"]
        VR["規則とモデルの比較 2505.22203"]
    end
    subgraph REAL["改善は本物か"]
        SP["Spurious Rewards 2506.10947"] --> CT["汚染 2507.10532"]
        SOB["Sober Look 2504.07086"]
        PK["pass@k 2504.13837"]
        ENT["エントロピー 2505.22617"]
    end
    subgraph CLEAN["汚染しにくい評価"]
        MA["MathArena 2505.23281"]
        LCB["LiveCodeBench 2403.07974"]
        RG["Reasoning Gym 2505.24760"]
    end
    subgraph FG["忘却と転移"]
        SMR["SFT は暗記 2501.17161"] --> RZ["RL's Razor 2509.04259"]
        SMR --> HEAL["RL は忘却を回復 2509.12235"]
        SMR --> TR["数学からの転移 2507.00432"]
    end
    subgraph HK["過最適化とハッキング"]
        GAO["過最適化則 2210.10760"] --> DAA["DAA 版 2406.02900"]
        DAA --> IMP["ImpossibleBench 2510.20270"]
        MON["CoT 監視 2503.11926"]
        SYC["迎合 2310.13548"]
    end
    subgraph AG["エージェント"]
        TAU["τ-bench 2406.12045"] --> TAU2["τ²-bench 2506.07982"]
        SWE["SWE-bench 2310.06770"]
        GEM["GEM 2510.01051"]
    end
    CT -.だから.-> CLEAN
    VR -.報酬そのもの.-> VB1
    RB2 -.下流との相関.-> PPE
```

## 全体の傾向

```mermaid
graph TD
    Q0["RL モデルをどう評価するか"]
    Q0 --> L1["1. 報酬信号は正しいか"]
    Q0 --> L2["2. 方策は何ができるか"]
    Q0 --> L3["3. 改善は本物か"]
    Q0 --> L4["4. 何を犠牲にしたか"]
    L1 --> L1a["静的な正答率より下流との相関"]
    L1 --> L1b["検証器の偽陰性と偽陽性"]
    L2 --> L2a["公開後の問題・手続き生成"]
    L2 --> L2b["エージェント環境と pass^k"]
    L3 --> L3a["pass@k・複数シード・複数モデル系統"]
    L4 --> L4a["忘却と KL"]
    L4 --> L4b["報酬ハッキングの直接測定"]
```

- **報酬モデルの評価は「下流との相関」へ**: RewardBench（2024）の静的な正答率は RLHF 後の性能と相関が弱いと批判され、PPE・RM-Bench・RewardBench 2 が Best-of-N や RLHF 後の性能との相関を明示的に検証するようになりました。JudgeBench は正しさに基づくラベルに移っています（報酬モデル系 6 本）。
- **PRM と検証器も評価対象に**: Best-of-N だけで PRM を評価するとスコアが水増しされるという指摘（Lessons of PRM）から、ステップ単位の ProcessBench・PRMBench が併用されています。RLVR の報酬そのものである検証器も、同名の VerifyBench 2 本と、規則型は偽陰性・モデル型はハッキングに弱いという比較で評価されています（PRM・検証器 6 本）。
- **改善の真偽を問う研究が最大の塊**: ランダム報酬でも Qwen の MATH が上がる（Spurious Rewards）→ それは MATH-500 の汚染で説明できる（2507.10532）→ 改善の多くはシード分散の範囲内（Sober Look）→ 大きな k ではベースモデルに抜かれる（pass@k）、という流れです。その帰結として、MathArena・LiveCodeBench・Reasoning Gym のような汚染しにくい評価の重要性が上がっています。
- **RL は忘却しにくい、という一致した結果**: SFT との比較 4 本（SFT は暗記、RL's Razor、RL は忘却を回復、数学からの転移）がいずれも、RL の方が汎用能力を保つと報告しています。RL's Razor は KL で忘却を予測する指標を与え、数学からの転移は on-policy 学習が要因だと分析しました。
- **報酬ハッキングを直接測る段階へ**: 過最適化のスケーリング則（2022）は合成設定での間接的な測定でしたが、2025 年には ImpossibleBench（仕様と矛盾するテストの通過率）や CoT 監視で、エージェント RL 中のハッキングを直接測るようになりました。

RL の評価は、他の 2 方式にない「報酬信号の評価」という層を持ち、さらに 2025 年以降は「改善が本物か」を確かめる分析が評価の一部として定着しました。実務上は、(1) 報酬モデル・検証器を下流性能との相関で選ぶ、(2) 方策を汚染しにくいベンチマークで複数シード・pass@k まで測る、(3) 忘却とハッキングを別に測る、の 3 段階で評価するのが現在の標準的な考え方です。

---

## 学術論文

| # | 領域 | タイトル | 著者 | 年 | Venue | 概要 |
|---|------|---------|------|-----|-------|------|
| 1 | 報酬ハッキングの測定 | [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270) | Ziqian Zhong, Aditi Raghunathan, Nicholas Carlini | 2025 | arXiv | 仕様と矛盾するテストを持つ「解けない」コーディング課題を作り、通過したら不正とみなして報酬ハッキングの傾向を直接測る |
| 2 | RL のスケーリング評価 | [The Art of Scaling Reinforcement Learning Compute for LLMs](https://arxiv.org/abs/2510.13786) | Devvrit Khatri et al. | 2025 | arXiv | RL の計算量と性能をシグモイド曲線で当てはめ、小規模な実験から漸近性能と効率を予測する評価の枠組み。ScaleRL を提案 |
| 3 | エージェント RL 環境 | [GEM: A Gym for Agentic LLMs](https://arxiv.org/abs/2510.01051) | Zichen Liu et al. | 2025 | arXiv | エージェント LLM 向けの Gym 形式の環境。24 環境でのベースラインと PPO・GRPO・REINFORCE の比較を示し、評価ツールキットにもなる |
| 4 | RL サーベイ | [A Survey of Reinforcement Learning for Large Reasoning Models](https://arxiv.org/abs/2509.08827) | Kaiyan Zhang et al. | 2025 | arXiv | 推論モデル向け RL のサーベイ。報酬設計・検証器・学習環境・ベンチマークを体系的に整理 |
| 5 | 忘却 | [RL Fine-Tuning Heals OOD Forgetting in SFT](https://arxiv.org/abs/2509.12235) | Hangzhan Jin et al. | 2025 | arXiv | SFT で失われた分布外性能が後段の RL で回復する過程を追跡し、特異値・特異ベクトルの変化から分析 |
| 6 | 忘却 | [RL's Razor: Why Online Reinforcement Learning Forgets Less](https://arxiv.org/abs/2509.04259) | Idan Shenfeld, Jyothish Pari, Pulkit Agrawal | 2025 | arXiv | オンライン RL は SFT より忘れにくく、忘却量は新タスク分布上でのベースモデルとの KL で予測できる |
| 7 | 正解のない領域・ルーブリック | [Rubrics as Rewards: Reinforcement Learning Beyond Verifiable Domains](https://arxiv.org/abs/2507.17746) | Anisha Gunjal et al. | 2025 | arXiv | 医療・科学などでチェックリスト形式のルーブリックを報酬にする。HealthBench などで有効性を示す |
| 8 | 改善の真偽（汚染） | [Reasoning or Memorization? Unreliable Results of Reinforcement Learning Due to Data Contamination](https://arxiv.org/abs/2507.10532) | Mingqi Wu et al. | 2025 | AAAI 2026 | Qwen2.5 の MATH-500 などの汚染を示し、偽の報酬による向上は記憶で説明できると主張。汚染のない RandomCalculation を推奨 |
| 9 | 検証器の評価 | [VerifyBench: A Systematic Benchmark for Evaluating Reasoning Verifiers Across Domains](https://arxiv.org/abs/2507.09884) | Xuzhao Li et al. | 2025 | arXiv | 数学以外も含む複数分野で、汎用 LLM と専用検証器の判定精度を体系的に比較 |
| 10 | 転移 | [Does Math Reasoning Improve General LLM Capabilities? Understanding Transferability of LLM Reasoning](https://arxiv.org/abs/2507.00432) | Maggie Huan et al. | 2025 | arXiv | 20 以上の推論モデルで、数学の向上が他分野に転移しにくいことを示す。統制実験では RL が SFT より転移し、要因は on-policy 学習 |
| 11 | 改善の真偽（報酬信号） | [Spurious Rewards: Rethinking Training Signals in RLVR](https://arxiv.org/abs/2506.10947) | Rulin Shao et al. | 2025 | arXiv | ランダム・誤った報酬でも Qwen 系では MATH が上がるが他の系統では上がらない。モデル系統の違いを確かめる必要を警告 |
| 12 | エージェントの評価 | [τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment](https://arxiv.org/abs/2506.07982) | Victor Barres et al. | 2025 | arXiv | エージェントとユーザーの双方がツールを操作する環境で、協調と案内の能力を評価。τ-bench の拡張 |
| 13 | 報酬モデルの評価 | [RewardBench 2: Advancing Reward Model Evaluation](https://arxiv.org/abs/2506.01937) | Saumya Malik et al. | 2025 | ICLR 2026 | 未公開の人手プロンプトと 4 択以上の形式で難度を上げた RM 評価。Best-of-N や RLHF 後の性能との相関を検証 |
| 14 | 推論環境（RLVR） | [REASONING GYM: Reasoning Environments for Reinforcement Learning with Verifiable Rewards](https://arxiv.org/abs/2505.24760) | Zafir Stojanovski et al. | 2025 | NeurIPS 2025 Spotlight | 100 以上の手続き生成タスクと検証器。難度を調整でき、データを無限に生成できるので汚染しにくい |
| 15 | 推論ベンチマーク | [MathArena: Evaluating LLMs on Uncontaminated Math Competitions](https://arxiv.org/abs/2505.23281) | Mislav Balunović et al. | 2025 | arXiv | 新しい数学大会の問題で公開直後に評価。証明問題の採点も行い、AIME 2024 の汚染を指摘 |
| 16 | 改善の真偽（エントロピー） | [The Entropy Mechanism of Reinforcement Learning for Reasoning Language Models](https://arxiv.org/abs/2505.22617) | Ganqu Cui et al. | 2025 | arXiv | RL 初期に方策のエントロピーが崩壊し、性能とエントロピーが指数関係で引き換えになることを実証 |
| 17 | 検証器の評価 | [From Accuracy to Robustness: A Study of Rule- and Model-based Verifiers in Mathematical Reasoning](https://arxiv.org/abs/2505.22203) | Yuzhen Huang et al. | 2025 | EMNLP 2026 Main | 規則型は正しい答えを取りこぼし（偽陰性）、モデル型は RL 中にハッキングされる（偽陽性）。精度と頑健性の両面で評価 |
| 18 | 検証器の評価 | [VerifyBench: Benchmarking Reference-based Reward Systems for Large Language Models](https://arxiv.org/abs/2505.15801) | Yuchen Yan et al. | 2025 | ICLR 2026 | 参照解答に照らした正誤判定（RLVR の報酬そのもの）を評価する VerifyBench / VerifyBench-Hard |
| 19 | 正解のない領域・ルーブリック | [HealthBench: Evaluating Large Language Models Towards Improved Human Health](https://arxiv.org/abs/2505.08775) | Rahul K. Arora et al. | 2025 | arXiv | 医師が作った 4.8 万件超のルーブリック項目で 5,000 件の医療対話を採点。ルーブリック型の評価の代表例 |
| 20 | RL サーベイ | [100 Days After DeepSeek-R1: A Survey on Replication Studies and More Directions for Reasoning Language Models](https://arxiv.org/abs/2505.00551) | Chong Zhang et al. | 2025 | arXiv | R1 の再現研究を集め、データ・報酬設計・評価ベンチマークの選び方を横断的に整理 |
| 21 | 改善の真偽（pass@k） | [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/abs/2504.13837) | Yang Yue et al. | 2025 | NeurIPS 2025 Oral | 大きな k の pass@k では RLVR モデルがベースモデルに抜かれる。RL は能力の境界を広げずサンプリング効率を上げているという視点 |
| 22 | 報酬モデルのサーベイ | [A Comprehensive Survey of Reward Models: Taxonomy, Applications, Challenges, and Future](https://arxiv.org/abs/2504.12328) | Jialun Zhong et al. | 2025 | arXiv | ORM / PRM・生成型などの分類、応用、評価ベンチマークを整理 |
| 23 | 改善の真偽（再現性） | [A Sober Look at Progress in Language Model Reasoning: Pitfalls and Paths to Reproducibility](https://arxiv.org/abs/2504.07086) | Andreas Hochlehnert et al. | 2025 | COLM 2025 | シード・温度・ハードウェアでスコアが大きくぶれることを示し、標準化して再測定すると RL の改善の多くは小さいと報告 |
| 24 | 報酬ハッキングの測定（CoT 監視） | [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) | Bowen Baker et al. | 2025 | arXiv | エージェント型コーディングの RL 中の報酬ハッキングを CoT 監視で検出。監視器を報酬に組み込むと意図を隠したハッキングが生じる |
| 25 | SFT と RL の比較 | [SFT Memorizes, RL Generalizes: A Comparative Study of Foundation Model Post-training](https://arxiv.org/abs/2501.17161) | Tianzhe Chu et al. | 2025 | arXiv | GeneralPoints と V-IRL の規則・視覚の変種で汎化を比較。SFT は記憶に、RL は分布外への汎化に寄与 |
| 26 | 推論ベンチマーク | [Humanity's Last Exam](https://arxiv.org/abs/2501.14249) | Long Phan et al. | 2025 | arXiv（Nature の DOI 付き） | 専門家が作った約 2,500 問の超難問で、最先端の推論モデルの到達点と校正誤差を測る |
| 27 | PRM の評価 | [The Lessons of Developing Process Reward Models in Mathematical Reasoning](https://arxiv.org/abs/2501.07301) | Zhenru Zhang et al. | 2025 | ACL 2025 Findings | Best-of-N だけで PRM を評価すると、過程が誤りで答えが合う応答を許してスコアが水増しされる。ステップ単位評価との併用を提案 |
| 28 | PRM の評価 | [PRMBench: A Fine-grained and Challenging Benchmark for Process-Level Reward Models](https://arxiv.org/abs/2501.03124) | Mingyang Song et al. | 2025 | ACL 2025 Main | 簡潔さ・健全性・感度などの細かい誤りの種類で、PRM のステップ単位の誤り検出を評価 |
| 29 | PRM の評価 | [ProcessBench: Identifying Process Errors in Mathematical Reasoning](https://arxiv.org/abs/2412.06559) | Chujie Zheng et al. | 2024 | ACL 2025 | 競技数学の解答で最初の誤りステップを特定させ、PRM と批評役 LLM の過程検証能力を測る |
| 30 | 報酬モデルの評価 | [RM-Bench: Benchmarking Reward Models of Language Models with Subtlety and Style](https://arxiv.org/abs/2410.16184) | Yantao Liu et al. | 2024 | arXiv | 内容の微妙な違いへの感度と文体の偏りへの頑健性で RM を評価。方策モデルの性能との相関も確認 |
| 31 | 報酬モデルの評価 | [How to Evaluate Reward Models for RLHF](https://arxiv.org/abs/2410.14872) | Evan Frick et al. | 2024 | arXiv | PPE を提案。人間の選好と検証可能な正解を代理指標にし、RLHF 後の下流性能との相関から RM の評価指標を選ぶ |
| 32 | 報酬モデル・審判の評価 | [JudgeBench: A Benchmark for Evaluating LLM-based Judges](https://arxiv.org/abs/2410.12784) | Sijun Tan et al. | 2024 | ICLR 2025 | 知識・推論・数学・コードで、正しさに基づくラベル付きの難しい応答ペア 350 組を用意し、審判 LLM と RM を評価 |
| 33 | 推論ベンチマーク | [Omni-MATH: A Universal Olympiad Level Mathematic Benchmark For Large Language Models](https://arxiv.org/abs/2410.07985) | Bofei Gao et al. | 2024 | ICLR 2025 | 33 以上の分野・10 段階以上の難度に分けた五輪級 4,428 問。規則による判定に加えて検証器 Omni-Judge を提供 |
| 34 | エージェントの評価 | [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) | Shunyu Yao, Noah Shinn, Pedram Razavi, Karthik Narasimhan | 2024 | arXiv | 模擬ユーザーとツールを使う小売・航空のエージェント評価。最終状態で成否を判定し、繰り返し試行の一貫性を pass^k で測る |
| 35 | 過最適化の測定 | [Scaling Laws for Reward Model Overoptimization in Direct Alignment Algorithms](https://arxiv.org/abs/2406.02900) | Rafael Rafailov et al. | 2024 | NeurIPS 2024 | DPO などの直接整列法でも、KL 予算に対する過最適化が RLHF と同様に起きることをスケーリング則として測定 |
| 36 | 報酬モデルの評価 | [RewardBench: Evaluating Reward Models for Language Modeling](https://arxiv.org/abs/2403.13787) | Nathan Lambert et al. | 2024 | arXiv | chat / chat-hard / safety / reasoning の選好ペアで RM の判別精度を測る、最初期の標準ベンチマーク |
| 37 | 推論ベンチマーク | [LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code](https://arxiv.org/abs/2403.07974) | Naman Jain et al. | 2024 | arXiv | 公開日の異なるコンテスト問題を継続収集し、時期で区切った汚染のないコード評価を行う |
| 38 | 推論ベンチマーク | [OlympiadBench: A Challenging Benchmark for Promoting AGI with Olympiad-Level Bilingual Multimodal Scientific Problems](https://arxiv.org/abs/2402.14008) | Chaoqun He et al. | 2024 | ACL 2024 Main | 五輪級の数学・物理問題（英中、マルチモーダル）に専門家の段階的な解答を付けたベンチマーク |
| 39 | 迎合 | [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548) | Mrinank Sharma et al. | 2023 | arXiv | RLHF で学習したアシスタントが一貫して迎合することを複数タスクで測り、選好データと選好モデルが迎合的な応答を好むことを示す |
| 40 | エージェントの評価 | [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) | Carlos E. Jimenez et al. | 2023 | ICLR 2024 | 実際の GitHub の issue と単体テストで、リポジトリ規模のバグ修正能力を評価。コーディング RL の主要な評価・報酬源 |
| 41 | 過最適化の測定 | [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760) | Leo Gao, John Schulman, Jacob Hilton | 2022 | arXiv | 金標準の RM を使う合成設定で、代理 RM への最適化による真の報酬の劣化を KL の関数として測定 |

---

## カバレッジの空白

| 空白 | 状況 | 次の手 |
|------|------|-------|
| 2026 年の論文 | 0 本（2026 年のエージェント RL 環境の評価・報酬ハッキングのベンチマークは clustering 段階で見えていた） | `site:arxiv.org` に 26xx 番台の語で追加検索 |
| Terminal-Bench | 公式サイトのみで、arXiv 論文を今回は未確認 | 論文の有無を確認 |
| LMRL Gym | arXiv ID を確認できず未収録 | タイトルで再検索 |

## 他クラスタとの重なり

| 論文 | 重なるクラスタ | 理由 |
|------|-------------|------|
| #6 RL's Razor、#10 数学からの転移、#25 SFT は暗記 | SFT の評価 | SFT と RL を同じ条件で比べた研究のため両方に掲載 |
| #21 pass@k | 蒸留の評価 | 蒸留は能力の境界を広げうると対比している |

## 次のステップ

- **論文の詳細調査**: research-retrieval スキルで、このリストの論文を詳しく調査できます
- **関連クラスタ**: [蒸留の評価](/research/runs/llm_distillation/gather/20261116/distillation_eval/resources-distillation-eval)、[SFT の評価](/research/runs/llm_distillation/gather/20261116/sft_eval/resources-sft-eval)
