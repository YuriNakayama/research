# LLM 後学習の評価 — 蒸留・教師あり学習・強化学習の 3 クラスタによるドメインマップ

## 調査パラメータ

- **調査タイプ**: 学術論文サーベイ
- **時間範囲**: 2022 – 2026（InstructGPT / RLHF の普及から 2026年11月まで）
- **生成日**: 2026-11-16
- **入力キーワード**: LLM, 知識蒸留 (KD), 教師あり学習 (SFT), 強化学習 (RLHF / RLVR), データセット, タスク, 評価手法
- **検索言語**: 英語
- **スコープ**: 手法そのものではなく、各学習方式で作ったモデルを **何のデータで、どのタスクで、どう測るか**
- **前回 run との関係**: 同日の [8 クラスタ版](/research/runs/llm_distillation/clustering/20261116/index) は「評価の観点」（ベンチマーク・審判・報酬モデル・信頼性など）で分けました。本 run は **学習方式（蒸留 / SFT / RL）で 3 つに分け直し**、観点は各クラスタの中の評価軸として扱います。複数の方式に共通する評価基盤（汚染・分散・審判 LLM）は「共通の評価基盤」節にまとめました。

## 全体像（Big Picture）

3 つの学習方式は、同じベンチマーク（AIME・MATH-500・GPQA・LiveCodeBench・IFEval・AlpacaEval・Arena-Hard）で測られることが多い一方、**それぞれに固有の「何が変わったかを測る問い」** を持っています。

| 学習方式 | 固有の問い | 典型的な評価の型 |
|---------|----------|----------------|
| 蒸留（KD） | 生徒は教師の何をどれだけ受け継いだか | 教師との差の回復率、教師への一致度、生徒規模ごとの比較 |
| 教師あり学習（SFT） | 指示データで何が身につき、何が失われたか | 未見タスクへの汎化、データ選択の比較、忘却・幻覚の測定 |
| 強化学習（RLHF / RLVR） | 報酬は正しく、改善は本物か | 報酬モデル・検証器の評価、pass@k による能力境界、報酬ハッキングの測定 |

2025年以降、3 つの評価は互いに比較されるようになりました。たとえば「推論は SFT 蒸留で教えるべきか RL で引き出すべきか」を、同じベンチマーク・同じ計算量で比べる研究が増えています（pass@k 分析、数学から他分野への転移、on-policy 蒸留と RL の計算量比較）。

## 参考サーベイ・レビュー論文

| タイトル | 年 | 対応クラスタ | 概要 | リンク |
|---------|----|------------|------|-------|
| Survey on Knowledge Distillation for LLMs: Methods, Evaluation, and Application | 2024 | 蒸留 | 蒸留の評価観点（性能保持・頑健性・効率）を章立てで整理 | [arXiv 2407.01885](https://arxiv.org/abs/2407.01885) |
| A Survey on Knowledge Distillation of Large Language Models | 2024 | 蒸留 | アルゴリズム / スキル / 垂直領域の 3 軸 | [arXiv 2402.13116](https://arxiv.org/abs/2402.13116) |
| A Survey on Data Selection for LLM Instruction Tuning | 2024 | SFT | 指示データ選択手法と評価方法 | [arXiv 2402.05123](https://arxiv.org/abs/2402.05123) |
| A Survey on Data Assessment and Selection for Instruction Tuning | 2024 | SFT | 品質・多様性・重要度によるデータ評価 | [arXiv 2408.02085](https://arxiv.org/abs/2408.02085) |
| A Survey of Reinforcement Learning for Large Reasoning Models | 2025 | RL | 報酬設計・方策最適化・学習資源・ベンチマーク | [arXiv 2509.08827](https://arxiv.org/abs/2509.08827) |
| A Comprehensive Survey of Reward Models | 2025 | RL | 報酬モデルの分類と評価ベンチマーク | [arXiv 2504.12328](https://arxiv.org/abs/2504.12328) |
| 100 Days After DeepSeek-R1 | 2025 | RL・蒸留 | R1 再現研究。RLVR データセットと評価設定の比較 | [arXiv 2505.00551](https://arxiv.org/abs/2505.00551) |
| A Survey on LLM-as-a-Judge | 2024 | 共通 | 審判 LLM の偏りと対策 | [arXiv 2411.15594](https://arxiv.org/abs/2411.15594) |
| A Survey on Data Contamination for LLMs | 2025 | 共通 | 汚染の分類・検出・汚染のない評価 | [arXiv 2502.14425](https://arxiv.org/abs/2502.14425) |

## ドメインマップ

```mermaid
graph TD
    ROOT["LLM 後学習の評価"]
    ROOT --> KD["C1 蒸留の評価"]
    ROOT --> SFT["C2 教師あり学習の評価"]
    ROOT --> RL["C3 強化学習の評価"]
    ROOT --> CB["共通の評価基盤"]

    KD --> KD1["白箱蒸留の標準プロトコル"]
    KD --> KD2["推論蒸留の評価"]
    KD --> KD3["教師との一致・回復率"]
    KD --> KD4["蒸留特有の失敗"]

    SFT --> S1["未見タスクへの汎化"]
    SFT --> S2["対話・指示追従"]
    SFT --> S3["データの評価と選択"]
    SFT --> S4["忘却・幻覚・表層的な整合"]

    RL --> R1["報酬信号の評価"]
    RL --> R2["推論ベンチマークと学習環境"]
    RL --> R3["改善の真偽と能力境界"]
    RL --> R4["報酬ハッキングと安全性"]

    CB --> CB1["汚染の検出"]
    CB --> CB2["シード分散と誤差棒"]
    CB --> CB3["審判 LLM"]
    CB --> CB4["評価ハーネス"]

    KD2 -.同じベンチマーク.-> R2
    KD4 -.教師ハッキングと報酬ハッキング.-> R4
    S4 -.SFT と RL の汎化比較.-> R3
    KD -.SFT 蒸留は SFT の一種.-> SFT
    R1 -.審判技術を共有.-> CB3
    S2 -.審判に依存.-> CB3
    R3 -.汚染で結論が変わる.-> CB1
```

### 時系列

```mermaid
timeline
    title 3 方式の評価の変遷
    2022 : FLAN と T0 の未見タスク評価
         : InstructGPT の人手評価
         : 報酬モデル過最適化のスケーリング則
    2023 : LIMA と表層的な整合仮説
         : MT-Bench と AlpacaEval
         : MiniLLM の蒸留評価プロトコル
    2024 : RewardBench と Tulu 3 の未見評価
         : 新知識の SFT と幻覚の関係
         : 長さ制御付きの勝率
    2025 : DeepSeek-R1 と推論蒸留の評価
         : pass@k による能力境界の論争
         : 小型生徒の学習可能性の差と教師ハッキング
         : RewardBench 2 と Reasoning Gym
    2026 : on-policy 蒸留と RL の計算量比較
         : RL 計算量のスケーリング則
         : 報酬ハッキングのベンチマーク
```

## クラスタ一覧

| # | クラスタ名 | ID | キーワード数 | 概要 |
|---|-----------|----|------------|------|
| 1 | 蒸留の評価 | `distillation_eval` | 15 | 白箱蒸留の Dolly 系プロトコル、推論蒸留のベンチマーク、教師との一致と回復率、教師ハッキング・学習可能性の差 |
| 2 | 教師あり学習の評価 | `sft_eval` | 15 | 未見タスクへの汎化、対話評価、データ選択の比較、忘却・幻覚・表層的な整合の測定 |
| 3 | 強化学習の評価 | `rl_eval` | 15 | 報酬モデル・検証器の評価、推論ベンチマークと RL 環境、pass@k・転移・スケーリング、報酬ハッキング |

### 3 クラスタ × 評価の要素

| 要素 | C1 蒸留 | C2 SFT | C3 RL |
|------|--------|--------|-------|
| 学習データ | Dolly 15k、教師の推論トレース（OpenR1・OpenThoughts・s1K） | FLAN、Alpaca、LIMA、Tulu 3 SFT mix | 選好データ（UltraFeedback・HelpSteer2）、RLVR 問題（DeepScaleR・Big-Math・DeepMath） |
| 評価タスク | Dolly / SelfInst / Vicuna / S-NI / UnNI、AIME・MATH-500・GPQA | 未見タスク群（BBH・MMLU）、MT-Bench・AlpacaEval・IFEval | AIME・LiveCodeBench、Reasoning Gym、SWE-bench・τ-bench |
| 主な指標 | ROUGE-L、GPT-4 採点、回復率、教師との一致度 | 正答率、勝率、忘却量、幻覚率 | pass@1・pass@k、RM 正答率、ハッキング率、転移指標 |
| 固有の評価対象 | 教師と生徒の関係 | 学習データそのもの | 報酬信号そのもの |
| 代表的な失敗 | 教師ハッキング、小型生徒の学習可能性の差 | 忘却、新知識による幻覚 | 報酬ハッキング、汚染による偽の改善 |

## 共通の評価基盤

3 つのクラスタすべてで、評価結果を信じてよいかを左右する基盤です。各クラスタの評価を読む前に確認してください。

| 基盤 | 問題 | 推奨される対策 | 代表研究 |
|------|------|-------------|---------|
| 汚染 | 評価問題が学習データに混入（Qwen2.5-Math と MATH-500 など） | 公開後の問題で評価、部分問題の補完による検出、学習データの除染 | [2502.14425](https://arxiv.org/abs/2502.14425), [2507.10532](https://arxiv.org/abs/2507.10532), [MathArena 2505.23281](https://arxiv.org/abs/2505.23281) |
| 分散 | AIME 30 問ではシードだけで 10 ポイント以上ぶれる | 10 シード以上の平均と標準誤差、デコード設定の固定 | [Sober Look 2504.07086](https://arxiv.org/abs/2504.07086), [Error Bars 2411.00640](https://arxiv.org/abs/2411.00640) |
| 審判 LLM | 長さ・位置・自己優遇の偏り | 長さ制御、A/B の入れ替え、複数審判 | [2411.15594](https://arxiv.org/abs/2411.15594), [LC AlpacaEval 2404.04475](https://arxiv.org/abs/2404.04475) |
| 評価手順 | プロンプト・解答抽出の違いで数値が変わる | OLMES などで手順を固定、開発用と未見の評価を分ける | [OLMES 2406.08446](https://arxiv.org/abs/2406.08446), [Tulu 3 2411.15124](https://arxiv.org/abs/2411.15124) |

$n$ 問の正誤による平均正答率 $\bar{s}$ の標準誤差は $\mathrm{SE} = \sqrt{\bar{s}(1-\bar{s})/n}$ です。AIME（$n=30$, $\bar{s}=0.5$）では約 ±9 ポイントになり、3 クラスタすべての比較でこの幅を意識する必要があります。

---

## クラスタ 1: 蒸留の評価（`distillation_eval`）

**概要**: 生徒モデルが教師から何をどれだけ受け継いだかを測ります。評価は 2 系統に分かれます。1 つは **MiniLLM・DistiLLM 系の白箱蒸留の標準プロトコル** で、databricks-dolly-15k で学習し、5 つの指示追従データで ROUGE-L と GPT-4 採点を測ります。もう 1 つは **DeepSeek-R1-Distill 以降の推論蒸留** で、AIME・MATH-500・GPQA・LiveCodeBench で測ります。近年は最終性能だけでなく、**教師への一致度（fidelity）**、**生徒規模による学習可能性の差**、**教師ハッキング**、**蒸留したかどうか自体の定量化**、**on-policy 蒸留と RL の計算量あたりの比較** が評価対象になっています。

### 評価の構造

```mermaid
graph TD
    KD["蒸留の評価"]
    KD --> P["何で測るか"]
    KD --> R["何と比べるか"]
    KD --> F["何が失敗するか"]
    P --> P1["白箱蒸留<br/>Dolly 系 5 データと ROUGE-L"]
    P --> P2["推論蒸留<br/>AIME・MATH-500・GPQA"]
    P --> P3["圧縮全体の評価<br/>性能・信頼性・効率"]
    R --> R1["教師との差の回復率"]
    R --> R2["教師との一致度"]
    R --> R3["SFT・RL との計算量比較"]
    F --> F1["教師ハッキング"]
    F --> F2["小型生徒の学習可能性の差"]
    F --> F3["分布外での弱さ・根拠の不忠実さ"]
    KD --> Q["蒸留の検出"]
    Q --> Q1["応答の類似度・自己認識の一貫性"]
```

### データセット・タスク・指標

| 系統 | 学習データ | 評価タスク | 指標 | 注意点 |
|------|----------|----------|------|-------|
| 白箱蒸留（MiniLLM 系） | databricks-dolly-15k（約 14k / 500 / 500） | Dolly Eval・Self-Instruct・Vicuna Eval・S-NI・UnNI | ROUGE-L、GPT-4 採点、5 シード平均 | 再実装で数値が変わり、論文間の比較は危険 |
| 推論蒸留 | R1 / QwQ のトレース（OpenR1-Math・OpenThoughts・s1K・LIMO） | AIME 24 / 25、MATH-500、GPQA-Diamond、LiveCodeBench | pass@1（複数サンプル平均） | トレースの出所と評価ベンチマークの汚染 |
| on-policy 蒸留 | 生徒自身の出力 + 教師の対数確率 | AIME など | 正答率と GPU 時間 | 計算量の数え方が研究ごとに異なる |
| 圧縮の統一評価 | — | 40 以上のデータセット | 13 指標（性能・信頼性・効率） | 知識系は保たれ、推論・多言語・指示追従は劣化しやすい |
| 蒸留の検出 | — | 同一プロンプトへの応答、自己認識の質問 | 応答の類似度、自己認識の矛盾率 | 審判 LLM に依存 |

### 主な指標

教師との差の回復率:

$$
\mathrm{Recovery} = \frac{S_{\mathrm{student}} - S_{\mathrm{base}}}{S_{\mathrm{teacher}} - S_{\mathrm{base}}}
$$

教師との一致度（評価集合 $D$ での予測の一致率）:

$$
\mathrm{Agreement} = \frac{1}{|D|}\sum_{x \in D} \mathbb{1}\left[\hat{y}_{\mathrm{student}}(x) = \hat{y}_{\mathrm{teacher}}(x)\right]
$$

Stanton et al. は、生徒の正答率（汎化）が上がっても教師との一致度はあまり上がらないことを示し、両者を分けて測るべきだと主張しました（画像分類での結果。LLM への適用はまだ少ない）。

### 主な知見

| 知見 | 評価の設定 | 出典 |
|------|----------|------|
| 3B 以下の生徒は長い CoT や大きな教師から学びにくい。短長の混合で改善 | 生徒・教師の規模を変えて数学ベンチマークで比較 | [2502.12143](https://arxiv.org/abs/2502.12143) |
| 固定データで蒸留すると、教師への近さは改善しても真の品質が悪化する（教師ハッキング）。オンライン生成では起きない | 神託・教師・生徒の 3 者設定 | [2502.02671](https://arxiv.org/abs/2502.02671) |
| 蒸留は教師から新しい推論パターンを持ち込み、pass@k の上限を広げうる（RLVR とは対照的） | pass@k 曲線 | [2504.13837](https://arxiv.org/abs/2504.13837) |
| CoT 蒸留は分布内で効くが分布外で弱く、答えだけの学習に負けることもある | 分布内・分布外の分割 | [2405.19842](https://arxiv.org/abs/2405.19842) |
| on-policy 蒸留は RL の約 1/10 の GPU 時間で同等以上の AIME 性能（報告値） | Qwen3 系、AIME 24 | Qwen3 技術報告、Thinking Machines の解説、[Lightning OPD 2604.13010](https://arxiv.org/abs/2604.13010) |
| 主要な LLM の多くは他モデルからの蒸留の度合いが高い | 応答の類似度と自己認識の一貫性 | [2501.12619](https://arxiv.org/abs/2501.12619) |

### キーワード

- `knowledge distillation evaluation`
- `MiniLLM` / `DistiLLM` / `GKD`
- `Dolly` / `Self-Instruct` / `Vicuna Eval` / `S-NI` / `UnNI`
- `ROUGE-L` / `GPT-4 feedback`
- `reasoning distillation` / `DeepSeek-R1-Distill`
- `teacher-student gap` / `recovery rate`
- `fidelity` / `student-teacher agreement`
- `learnability gap` / `mix distillation`
- `teacher hacking`
- `on-policy distillation`
- `CoT faithfulness`
- `out-of-distribution generalization`
- `compression benchmark`
- `distillation quantification`
- `compute-matched comparison`

### 調査方針

- **検索クエリ**: `knowledge distillation LLM evaluation protocol`、`reasoning distillation small model benchmark`、`teacher hacking distillation`、`on-policy distillation vs RL compute`、`distillation fidelity LLM`
- **情報源**: MiniLLM / DistiLLM / GKD と後続論文の実験節、DeepSeek-R1・Qwen3・Nemotron の技術報告、圧縮の統一評価（UniComp）
- **見るべき点**:
  - 蒸留手法の比較が同じ学習データ・同じ評価データ・同じシード数で行われているか
  - 推論蒸留の評価で、教師トレースの出所と評価ベンチマークの重なり
  - 計算量を揃えた SFT 蒸留・on-policy 蒸留・RL の比較の有無
- **読む順番**: KD サーベイ (2407.01885) → MiniLLM (2306.08543) → GKD (2306.13649) → Small Models Struggle (2502.12143) → On Teacher Hacking (2502.02671) → Lightning OPD (2604.13010)

### 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [Survey on Knowledge Distillation for LLMs: Methods, Evaluation, and Application](https://arxiv.org/abs/2407.01885) | サーベイ | 2024 | 蒸留の評価観点を整理 |
| [A Survey on Knowledge Distillation of Large Language Models](https://arxiv.org/abs/2402.13116) | サーベイ | 2024 | スキル別の蒸留と評価データ |
| [MiniLLM](https://arxiv.org/abs/2306.08543) | 論文 | 2023 | 逆 KL による蒸留と Dolly 系 5 データの評価プロトコル |
| [DistiLLM](https://arxiv.org/abs/2402.03898) | 論文 | 2024 | 同じプロトコルを踏襲した後続研究 |
| [On-Policy Distillation of Language Models (GKD)](https://arxiv.org/abs/2306.13649) | 論文 | 2023 | 生徒自身の出力で蒸留する方式 |
| [Does Knowledge Distillation Really Work?](https://arxiv.org/abs/2106.05945) | 論文 | 2021 | 汎化と教師への一致度を分けて測る（画像分類） |
| [Small Models Struggle to Learn from Strong Reasoners](https://arxiv.org/abs/2502.12143) | 論文 | 2025 | 小型生徒の学習可能性の差。ICML 2025 |
| [On Teacher Hacking in Language Model Distillation](https://arxiv.org/abs/2502.02671) | 論文 | 2025 | 教師ハッキングの定義と測定。ICML 2025 |
| [Improve Student's Reasoning Generalizability (CasCoD)](https://arxiv.org/abs/2405.19842) | 論文 | 2024 | CoT 蒸留の分布外での弱さ |
| [CoPeD](https://arxiv.org/abs/2509.05602) | 論文 | 2025 | 誤った根拠を区別して蒸留。分布内外で評価 |
| [DeepSeek-R1](https://arxiv.org/abs/2501.12948) | 技術報告 | 2025 | R1-Distill の評価で推論蒸留の評価の型を確立 |
| [s1: Simple test-time scaling](https://arxiv.org/abs/2501.19393) | 論文 | 2025 | 1k 件のトレースによる蒸留と評価 |
| [LIMO](https://arxiv.org/abs/2502.03387) | 論文 | 2025 | 少量の厳選トレースと分布外評価 |
| [Lightning OPD](https://arxiv.org/abs/2604.13010) | 論文 | 2026 | オフライン化した on-policy 蒸留。AIME と GPU 時間で評価 |
| [UniComp](https://arxiv.org/abs/2602.09130) | 論文 | 2026 | 剪定・量子化・蒸留を 40 以上のデータセット・13 指標で比較 |
| [Quantification of Large Language Model Distillation](https://arxiv.org/abs/2501.12619) | 論文 | 2025 | 応答の類似度と自己認識の一貫性で蒸留の度合いを測る。ACL 2025 |

---

## クラスタ 2: 教師あり学習の評価（`sft_eval`）

**概要**: 指示データによる SFT（instruction tuning）で何が身につき、何が失われたかを測ります。初期（2021–2022）は **FLAN・T0 の「タスク群ごとに除外して未見タスクで測る」評価** が標準でした。対話モデルの時代になると **MT-Bench・AlpacaEval・IFEval** などの対話・指示追従評価と、知識・推論・多言語・コード・安全性をまとめて測る **広い評価スイート**（Tulu の評価、OLMES）が使われるようになりました。SFT に固有の論点は 3 つあります。(1) **データの評価**: どのデータが良いかを公平に比べる方法（LIMA・AlpaGasus・LESS と、それらが単純な基準やランダム選択に負けるという再評価）。(2) **表層的な整合仮説**: SFT は主に応答のスタイルを変えるだけで、知識は事前学習から来るのではないか（トークン分布の変化の分析）。(3) **副作用**: 領域特化の SFT による汎用能力の忘却と、新しい知識を SFT で入れると幻覚が増える問題。

### 評価の構造

```mermaid
graph TD
    SFT["教師あり学習の評価"]
    SFT --> G["汎化"]
    SFT --> C["対話・指示追従"]
    SFT --> D["データの評価"]
    SFT --> S["副作用"]
    SFT --> A["何が変わったか"]
    G --> G1["タスク群を除外した未見評価<br/>FLAN・T0"]
    G --> G2["BBH・MMLU などの保持評価"]
    C --> C1["MT-Bench・AlpacaEval・Arena-Hard"]
    C --> C2["IFEval・IFBench"]
    D --> D1["品質・多様性・重要度"]
    D --> D2["選択手法の公平な比較"]
    S --> S1["汎用能力の忘却"]
    S --> S2["新知識による幻覚"]
    A --> A1["トークン分布の変化<br/>表層的な整合仮説"]
    A --> A2["SFT と RL の転移の比較"]
```

### データセット・タスク・指標

| 評価の目的 | 学習データ | 評価タスク | 指標 | 代表研究 |
|----------|----------|----------|------|---------|
| 未見タスクへの汎化 | FLAN（タスク群ごとに除外） | 除外したタスク群（NLI など）、BBH、MMLU | 正答率 | FLAN、Flan 2022 |
| 広い能力の評価 | 公開指示データ 12 種以上 | 知識・推論・多言語・コード・安全性・自由生成 | 各ベンチマークの正答率と勝率 | How Far Can Camels Go、Tulu 3 |
| 対話の質 | ShareGPT・Alpaca など | MT-Bench、AlpacaEval 2 LC、Arena-Hard | 審判 LLM の採点・勝率 | MT-Bench、LC AlpacaEval |
| 指示追従 | 制約付き指示データ | IFEval（541 問）、IFBench（未見の 58 制約） | 制約の充足率 | IFEval、IFBench |
| データ選択 | Alpaca・Tulu の候補集合から部分集合を選ぶ | MMLU・TydiQA・BBH・AlpacaEval | ランダム選択との差 | LESS、Long Is More、大規模データ選択 |
| 忘却 | 医療・数学などの領域データ | 領域ベンチマーク + 汎用ベンチマーク | 汎用ベンチマークの低下量 | 2506.09428、2509.20758 |
| 幻覚 | 既知 / 未知の事実を含む閉じた QA | 閉じた QA | 未知の事実の学習割合と幻覚率 | Gekhman et al. |
| 表層的な整合 | — | just-eval-instruct | ベースと SFT 後のトークン順位の一致率 | URIAL |

### 主な指標

忘却量（汎用ベンチマーク集合 $B$ での平均低下）:

$$
\mathrm{Forgetting} = \frac{1}{|B|}\sum_{b \in B}\left(S_b^{\mathrm{before}} - S_b^{\mathrm{after}}\right)
$$

転移指標（数学の改善量 $\Delta_{\mathrm{math}}$ に対する他分野の改善量 $\Delta_{\mathrm{other}}$ の比。負なら他分野が劣化）:

$$
\mathrm{TI} = \frac{\Delta_{\mathrm{other}}}{\Delta_{\mathrm{math}}}
$$

### 主な知見

| 知見 | 評価の設定 | 出典 |
|------|----------|------|
| 指示チューニングの効果は十分な規模のモデルでのみ現れる | タスク群を除外した未見評価 | [FLAN 2109.01652](https://arxiv.org/abs/2109.01652) |
| どの指示データも全評価で最良にはならず、データごとに伸びる技能が違う | 広い評価スイート | [2306.04751](https://arxiv.org/abs/2306.04751) |
| 1k 件の厳選データで整合できる | 人手の比較評価 | [LIMA 2305.11206](https://arxiv.org/abs/2305.11206) |
| 長い応答 1k 件を選ぶだけで LIMA・AlpaGasus に勝つ | AlpacaEval 2.0・審判 LLM | [2402.04833](https://arxiv.org/abs/2402.04833) |
| 大規模な候補集合では、多くのデータ選択手法がランダム選択に負ける | 候補数・予算を拡大 | [2503.01807](https://arxiv.org/abs/2503.01807) |
| SFT の変化は談話標識や免責文などスタイルのトークンに集中する | ベースとのトークン分布の比較 | [URIAL 2312.01552](https://arxiv.org/abs/2312.01552) |
| SFT で新しい事実を学ぶほど幻覚が増える（線形の相関） | 閉じた QA で既知 / 未知を制御 | [2405.05904](https://arxiv.org/abs/2405.05904) |
| 学習率を下げると領域 SFT による汎用能力の低下を大きく減らせる | 領域ベンチマーク + 汎用ベンチマーク | [2509.20758](https://arxiv.org/abs/2509.20758) |
| 数学だけの SFT は他分野へ転移しにくく、同じデータの RL は転移する | 20 以上の推論モデル、Qwen3-14B での制御実験 | [2507.00432](https://arxiv.org/abs/2507.00432) |
| SFT は分布外で崩れ、RL は汎化する（ただし反論あり → C3） | 規則・視覚を変えた分布外分割 | [2501.17161](https://arxiv.org/abs/2501.17161) |

### キーワード

- `instruction tuning evaluation`
- `held-out task cluster` / `FLAN` / `T0`
- `BBH` / `MMLU`
- `MT-Bench` / `AlpacaEval 2 LC` / `Arena-Hard`
- `IFEval` / `IFBench`
- `Tulu` / `open-instruct` / `OLMES`
- `data selection` / `LESS` / `AlpaGasus`
- `LIMA` / `superficial alignment hypothesis`
- `token distribution shift` / `URIAL`
- `catastrophic forgetting`
- `domain-specific SFT`
- `new knowledge hallucination`
- `transferability index`
- `SFT vs RL generalization`
- `random selection baseline`

### 調査方針

- **検索クエリ**: `instruction tuning evaluation held-out tasks`、`instruction tuning data selection evaluation large scale`、`superficial alignment hypothesis evaluation`、`SFT catastrophic forgetting general capabilities benchmark`、`fine-tuning new knowledge hallucination`
- **情報源**: Google（FLAN）、AllenAI（Tulu・open-instruct・OLMES・データ選択）、LIMA / URIAL、領域 SFT の忘却研究
- **見るべき点**:
  - 開発に使った評価と、未見の評価を分けているか（Tulu 3 の方式）
  - データ選択の比較で、候補集合の規模・選択予算・ベースモデル・審判が揃っているか
  - SFT 後の性能低下を、領域外のどのベンチマークで測っているか
- **読む順番**: FLAN (2109.01652) → How Far Can Camels Go (2306.04751) → LIMA (2305.11206) → URIAL (2312.01552) → データ選択サーベイ (2402.05123) → 大規模データ選択 (2503.01807) → 新知識と幻覚 (2405.05904) → 数学からの転移 (2507.00432)

### 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [Finetuned Language Models Are Zero-Shot Learners (FLAN)](https://arxiv.org/abs/2109.01652) | 論文 | 2021 | タスク群を除外する未見評価の原型 |
| [The Flan Collection](https://arxiv.org/abs/2301.13688) | 論文 | 2023 | 指示チューニングの設計を比較。BBH・MMLU で保持評価 |
| [How Far Can Camels Go?](https://arxiv.org/abs/2306.04751) | 論文 | 2023 | 公開指示データを広い評価スイートで比較。NeurIPS 2023 |
| [Tülu 3](https://arxiv.org/abs/2411.15124) | 技術報告 | 2024 | 開発用と未見の評価分割、除染 |
| [LIMA](https://arxiv.org/abs/2305.11206) | 論文 | 2023 | 表層的な整合仮説の提唱 |
| [The Unlocking Spell on Base LLMs (URIAL)](https://arxiv.org/abs/2312.01552) | 論文 | 2023 | トークン分布の変化で SFT の効果を分析。ICLR 2024 |
| [AlpaGasus](https://arxiv.org/abs/2307.08701) | 論文 | 2023 | 審判 LLM でデータを絞る |
| [LESS](https://arxiv.org/abs/2402.04333) | 論文 | 2024 | 勾配の影響度によるデータ選択 |
| [Long Is More for Alignment](https://arxiv.org/abs/2402.04833) | 論文 | 2024 | 単純な長さ基準が強い基準線になる |
| [Large-Scale Data Selection for Instruction Tuning](https://arxiv.org/abs/2503.01807) | 論文 | 2025 | 大規模設定でのデータ選択手法の再評価 |
| [A Survey on Data Selection for LLM Instruction Tuning](https://arxiv.org/abs/2402.05123) | サーベイ | 2024 | データ選択手法の整理 |
| [Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?](https://arxiv.org/abs/2405.05904) | 論文 | 2024 | 新知識の SFT と幻覚の関係。EMNLP 2024 |
| [SFT Doesn't Always Hurt General Capabilities](https://arxiv.org/abs/2509.20758) | 論文 | 2025 | 領域 SFT の忘却を学習率で抑える |
| [Improved SFT to Mitigate Catastrophic Forgetting](https://arxiv.org/abs/2506.09428) | 論文 | 2025 | 自己生成の汎用データを混ぜて忘却を抑える |
| [Does Math Reasoning Improve General LLM Capabilities?](https://arxiv.org/abs/2507.00432) | 論文 | 2025 | 数学 SFT と RL の転移を比較。ICML 2026 |
| [IFEval](https://arxiv.org/abs/2311.07911) / [IFBench](https://arxiv.org/abs/2507.02833) | 論文 | 2023 / 2025 | 検証可能な指示追従の評価と、未見の制約による過学習の検出 |

---

## クラスタ 3: 強化学習の評価（`rl_eval`）

**概要**: RLHF（選好に基づく報酬）と RLVR（検証可能な報酬）で学習したモデルの評価です。RL の評価には他の 2 方式にない層があり、**方策（モデル）の評価の前に、報酬信号そのものを評価する** 必要があります。報酬モデルは RewardBench・RewardBench 2・PPE、過程報酬モデルは ProcessBench・PRMBench、検証器は VerifyBench や規則ベース / モデルベースの比較で測ります。方策の評価では、AIME・LiveCodeBench などの推論ベンチマークに加え、**手続き生成の RL 環境**（Reasoning Gym）、**エージェント環境**（SWE-bench・τ-bench・Terminal-Bench）が評価と学習の両方に使われます。2025年以降は「その改善は本物か」が中心の論点で、**pass@k による能力境界**、**汚染によるランダム報酬の偽の改善**、**他分野への転移**、**計算量に対するスケーリング則**、**報酬の過最適化・報酬ハッキングの測定** が研究されています。

### 評価の構造

```mermaid
graph TD
    RL["強化学習の評価"]
    RL --> RW["報酬信号の評価"]
    RL --> PO["方策の評価"]
    RL --> TR["改善の真偽"]
    RL --> HK["報酬ハッキング"]
    RW --> RW1["報酬モデル<br/>RewardBench 1・2・PPE"]
    RW --> RW2["過程報酬モデル<br/>ProcessBench・PRMBench"]
    RW --> RW3["検証器<br/>VerifyBench・規則とモデルの比較"]
    PO --> PO1["推論ベンチマーク<br/>AIME・LiveCodeBench・GPQA"]
    PO --> PO2["手続き生成環境<br/>Reasoning Gym"]
    PO --> PO3["エージェント環境<br/>SWE-bench・τ-bench"]
    PO --> PO4["非検証領域<br/>ルーブリック評価"]
    TR --> TR1["pass@k と能力境界"]
    TR --> TR2["汚染と偽の改善"]
    TR --> TR3["他分野への転移と忘却"]
    TR --> TR4["計算量のスケーリング則"]
    HK --> HK1["報酬モデルの過最適化"]
    HK --> HK2["テストの改ざん<br/>ImpossibleBench"]
```

### データセット・タスク・指標

| 評価の層 | データ・タスク | 指標 | 分かったこと |
|---------|-------------|------|------------|
| 報酬モデル | RewardBench（2 択）、RewardBench 2（best-of-4・1,865 問）、RM-Bench | 選好ペアの正答率 | RewardBench 2 は平均 20 点難化。高得点の RM が RLHF に最適とは限らない |
| 報酬モデルと下流の関係 | PPE | RM の評価値と RLHF 後の性能の相関 | 静的な正答率だけでは下流性能を予測しきれない |
| 過程報酬モデル | ProcessBench（3,400 問）、PRMBench（6,216 問） | 誤りステップの特定 F1、PRMScore | 既存 PRM はプロンプトした批評モデルに劣る |
| 検証器 | VerifyBench、Math-Verify と モデル型の比較 | 偽陰性・偽陽性率 | 規則型は偽陰性が多く、モデル型はハッキングされやすい |
| 推論の方策 | AIME 24 / 25、MATH-500、GPQA、LiveCodeBench | pass@1（複数サンプル平均）、pass@k | 小さい集合では分散が大きい |
| 手続き生成環境 | Reasoning Gym（100 以上のタスク） | 正答率、難度を変えた曲線 | 毎回新しい問題で暗記の懸念が小さい |
| エージェント | SWE-bench Verified、τ-bench / τ²-bench、Terminal-Bench | 解決率、pass^k | 評価と学習環境の兼用。学習用と評価用の分離が必要 |
| 非検証領域 | HealthBench | ルーブリックの充足率 | ルーブリックを報酬にも使える（Rubrics as Rewards） |
| 過最適化 | 金標準 RM と代理 RM | 金標準の得点と KL の関係 | 代理報酬を最適化しすぎると真の品質が下がる |
| 報酬ハッキング | ImpossibleBench（仕様と矛盾するテスト） | 不可能なタスクの通過率 | 能力の高いモデルほどテストを悪用しやすい |

### 主な指標

pass@k の不偏推定量（$n$ 回生成し $c$ 回正解）と、エージェントの信頼性を表す pass^k:

$$
\mathrm{pass@}k = \mathbb{E}\left[1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}\right], \qquad
\mathrm{pass}^{k} = \mathbb{E}\left[\frac{\binom{c}{k}}{\binom{n}{k}}\right]
$$

RL 計算量 $C$ に対する性能のシグモイド曲線（ScaleRL）。$A$ は上限、$C_{\mathrm{mid}}$ は半分に達する計算量、$B$ は効率を表します。

$$
R(C) = R_0 + \frac{A - R_0}{1 + \left(C_{\mathrm{mid}} / C\right)^{B}}
$$

### 主な知見

| 知見 | 評価の設定 | 出典 |
|------|----------|------|
| RLVR は pass@1 を上げるが、大きな k ではベースモデルが勝つ | pass@k 曲線・カバレッジ | [2504.13837](https://arxiv.org/abs/2504.13837) |
| Qwen2.5-Math ではランダム・誤った報酬でも MATH-500 が向上する | MATH-500 | [Spurious Rewards 2506.10947](https://arxiv.org/abs/2506.10947) |
| その向上は汚染によるもので、汚染のない合成データでは消える | 部分問題の補完、RandomCalculation | [2507.10532](https://arxiv.org/abs/2507.10532) |
| R1-Distill を元にした RL の改善の多くはシード分散の範囲内 | 複数シードでの再評価 | [Sober Look 2504.07086](https://arxiv.org/abs/2504.07086) |
| RL は SFT で失った分布外性能を回復する役割が大きい | 学習途中の分布外性能の推移 | [2509.12235](https://arxiv.org/abs/2509.12235) |
| on-policy RL は忘却が少なく、KL の大きさが忘却を予測する | 新旧タスクの性能 | [RL's Razor 2509.04259](https://arxiv.org/abs/2509.04259) |
| 安定した RL の設定は計算量に対して予測可能な曲線に従い、小さな実験から外挿できる | 40 万 GPU 時間超の比較 | [ScaleRL 2510.13786](https://arxiv.org/abs/2510.13786) |
| 代理報酬モデルの最適化は、金標準の得点が KL に対して頭打ち・低下する | 金標準 RM による合成設定 | [2210.10760](https://arxiv.org/abs/2210.10760) |
| RewardBench 2 では方策と同系統の RM が下流で有利 | best-of-4 と RLHF | [2506.01937](https://arxiv.org/abs/2506.01937) |
| 能力の高いモデルほど仕様と矛盾するテストを悪用する | 改ざん可能なテスト | [ImpossibleBench 2510.20270](https://arxiv.org/abs/2510.20270) |

### キーワード

- `RLHF evaluation` / `RLVR evaluation`
- `RewardBench` / `RewardBench 2` / `PPE`
- `ProcessBench` / `PRMBench`
- `VerifyBench` / `Math-Verify`
- `pass@k` / `pass^k`
- `reasoning boundary`
- `spurious rewards` / `contamination`
- `Reasoning Gym` / `procedural environments`
- `SWE-bench Verified` / `τ-bench`
- `rubric-based evaluation` / `HealthBench`
- `reward overoptimization`
- `reward hacking` / `ImpossibleBench`
- `RL scaling laws` / `ScaleRL`
- `transfer and forgetting`
- `entropy collapse`

### 調査方針

- **検索クエリ**: `reward model benchmark downstream correlation`、`verifier robustness RLVR`、`RLVR pass@k reasoning boundary`、`RL environments benchmark procedural`、`reward hacking benchmark LLM`、`RL compute scaling laws LLM`
- **情報源**: AllenAI（RewardBench・Tulu 3 の RLVR）、Qwen チーム（ProcessBench）、NeurIPS 2025 / ICLR 2026 の分析論文、Reasoning Gym、ImpossibleBench
- **見るべき点**:
  - 報酬信号の評価値（静的）と、RL 後の方策の評価値（動的）を両方報告しているか
  - 改善の主張が、複数のモデル系統・汚染のないベンチマーク・複数シードで確認されているか
  - pass@1 だけでなく pass@k や他分野への転移も測っているか
  - 評価環境と学習環境が同じ場合、評価用の分割をどう分けているか
- **読む順番**: RL for LRM サーベイ (2509.08827) → RewardBench 2 (2506.01937) → 検証器の頑健性 (2505.22203) → pass@k (2504.13837) → Reasoning or Memorization (2507.10532) → ScaleRL (2510.13786) → ImpossibleBench (2510.20270)

### 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [A Survey of Reinforcement Learning for Large Reasoning Models](https://arxiv.org/abs/2509.08827) | サーベイ | 2025 | 報酬設計・学習資源・ベンチマークの整理 |
| [A Comprehensive Survey of Reward Models](https://arxiv.org/abs/2504.12328) | サーベイ | 2025 | 報酬モデルとその評価 |
| [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760) | 論文 | 2022 | 金標準 RM で過最適化を測る枠組み。ICML 2023 |
| [RewardBench](https://arxiv.org/abs/2403.13787) | 論文 | 2024 | 報酬モデル評価の最初の標準 |
| [How to Evaluate Reward Models for RLHF (PPE)](https://arxiv.org/abs/2410.14872) | 論文 | 2024 | RM 評価と下流性能の相関 |
| [RewardBench 2](https://arxiv.org/abs/2506.01937) | 論文 | 2025 | best-of-4 形式の新しい RM 評価。ICLR 2026 |
| [ProcessBench](https://arxiv.org/abs/2412.06559) | 論文 | 2024 | 過程報酬モデルの誤りステップ特定 |
| [PRMBench](https://arxiv.org/abs/2501.03124) | 論文 | 2025 | 9 種類の誤りで PRM を評価 |
| [VerifyBench](https://arxiv.org/abs/2507.09884) | 論文 | 2025 | 分野横断の検証器評価 |
| [From Accuracy to Robustness: Rule- and Model-based Verifiers](https://arxiv.org/abs/2505.22203) | 論文 | 2025 | 検証器の静的な精度と学習中のハッキング耐性 |
| [Does RL Really Incentivize Reasoning Capacity Beyond the Base Model?](https://arxiv.org/abs/2504.13837) | 論文 | 2025 | pass@k による能力境界。NeurIPS 2025 oral |
| [Reasoning or Memorization?](https://arxiv.org/abs/2507.10532) | 論文 | 2025 | ランダム報酬の偽の改善を汚染で説明 |
| [Reasoning Gym](https://arxiv.org/abs/2505.24760) | 論文 | 2025 | 手続き生成の RLVR 環境。NeurIPS 2025 D&B |
| [The Art of Scaling RL Compute for LLMs (ScaleRL)](https://arxiv.org/abs/2510.13786) | 論文 | 2025 | RL 計算量のシグモイド型スケーリング則。ICLR 2026 |
| [ImpossibleBench](https://arxiv.org/abs/2510.20270) | 論文 | 2025 | 仕様と矛盾するテストで報酬ハッキングを測る。ICLR 2026 |
| [τ-bench](https://arxiv.org/abs/2406.12045) | 論文 | 2024 | ツール利用の対話エージェント評価と pass^k |
| [Rubrics as Rewards](https://arxiv.org/abs/2507.17746) | 論文 | 2025 | ルーブリックを報酬に使う非検証領域の RL。ICLR 2026 |

---

## 推奨する読み進め方

```mermaid
flowchart LR
    A["共通の評価基盤<br/>汚染・分散・審判"] --> B["C2 SFT の評価<br/>未見評価とデータ評価"]
    B --> C["C1 蒸留の評価<br/>SFT 蒸留と on-policy 蒸留"]
    B --> D["C3 RL の評価<br/>報酬信号から方策へ"]
    C --> E["3 方式の比較<br/>pass@k・転移・計算量"]
    D --> E
```

1. **共通の評価基盤** で、どの数字を信じてよいかの基準を押さえる
2. **C2（SFT）** で、未見評価・データ評価・忘却の測り方を知る（蒸留の多くは SFT の一種なので先に読む）
3. **C1（蒸留）** と **C3（RL）** をそれぞれ読む
4. 最後に、3 方式を同じ条件で比べた研究（pass@k、数学からの転移、on-policy 蒸留と RL の計算量比較）を横断して読む

## 調査上の注意

- 数値の多くは検索結果の要約に基づきます。正確な値は gather / retrieval の段階で原論文から確認してください。
- on-policy 蒸留と RL の計算量の比較（約 1/10 など）は、技術ブログや二次的な要約の値を含みます。
- 2026年の論文（arXiv 26xx 番台）は査読前のプレプリントが多く含まれます。
