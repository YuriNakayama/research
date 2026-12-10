# クラスタ 2: 指示追従・対話評価と LLM-as-a-judge（`instruction_following_judge`）

## 概要

SFT・RLHF・蒸留モデルの「使いやすさ」を測る評価群です。2 つの系統があります。1 つは **規則で自動検証できる指示追従ベンチマーク**（IFEval の「300 語以上で」「JSON で」など）で、もう 1 つは **強い LLM を審判にして応答の良さを判定する方式**（MT-Bench・AlpacaEval・Arena-Hard・WildBench）です。前者は IFEval の飽和と過学習が問題になり、未見の制約で測る **IFBench** が出ました。後者は **長さの偏り・位置の偏り・自己優遇** が知られ、**長さ制御（LC AlpacaEval）** や **スタイル制御（Arena-Hard）** で補正しています。人間の選好の基準としては **Chatbot Arena** が使われます。

## 評価方式の分類

```mermaid
graph TD
    IF["指示追従・対話評価"]
    IF --> V["規則で検証できる制約"]
    IF --> J["LLM-as-a-judge"]
    IF --> H["人間の選好"]
    V --> V1["IFEval<br/>25 種・541 問"]
    V --> V2["IFBench<br/>未見の 58 制約"]
    V --> V3["FollowBench・InfoBench<br/>多段制約"]
    J --> J1["単独採点<br/>MT-Bench"]
    J --> J2["参照モデルとの勝率<br/>AlpacaEval 2 LC"]
    J --> J3["難問の勝率<br/>Arena-Hard"]
    J --> J4["チェックリスト<br/>WildBench"]
    H --> H1["Chatbot Arena<br/>Bradley-Terry"]
    J -.偏りの補正.-> B["長さ制御・スタイル制御<br/>位置の入れ替え"]
```

| ベンチマーク | 方式 | 人間の評価との相関・特徴 | 主な弱点 |
|------------|------|---------------------|---------|
| IFEval | 規則検証 | 再現性が高い | 飽和。小型モデルでも 80% 超 |
| IFBench | 規則検証（未見の制約） | IFEval への過学習を検出 | 制約の種類が人工的 |
| MT-Bench | 審判 LLM の 10 段階採点 | GPT-4 と人間の一致率 80% 超 | 80 問と少ない |
| AlpacaEval 2 LC | 勝率（長さ制御） | Chatbot Arena との相関 0.94 → 0.98 | 参照モデルに依存 |
| Arena-Hard-Auto | 勝率（スタイル制御） | Arena との分離性が高い | 審判モデルの費用 |
| WildBench | チェックリスト付き採点 | 実ユーザーの難しい質問 | 審判の偏り |

## 審判 LLM の主な偏り

| 偏り | 内容 | 主な補正 |
|------|------|---------|
| 長さ | 長い応答を好む | 長さを説明変数にした回帰で補正（LC） |
| 位置 | 先に提示された応答を好む | A/B を入れ替えて 2 回判定 |
| 自己優遇 | 自分と同系統のモデルを好む | 審判を複数にする |
| 書式 | Markdown の見出し・箇条書きを好む | スタイル制御 |

## キーワード

- `IFEval`
- `IFBench`
- `FollowBench` / `InfoBench`
- `verifiable constraints`
- `MT-Bench`
- `AlpacaEval 2 length-controlled`
- `Arena-Hard-Auto`
- `WildBench`
- `Chatbot Arena` / `Bradley-Terry`
- `LLM-as-a-judge`
- `length bias` / `position bias` / `self-preference bias`
- `style control`
- `judge agreement with humans`
- `HREF` / `IFEval-OOD`

## 調査方針

- **検索クエリ**: `LLM-as-a-judge bias benchmark`、`length-controlled win rate`、`instruction following benchmark overfitting IFEval`、`judge reliability meta-evaluation`
- **情報源**: LMSYS / LMArena のブログ、AllenAI（IFBench・Tulu 3 の未見評価）、審判 LLM のメタ評価ベンチマーク（JudgeBench 等）
- **見るべき点**:
  - 審判 LLM を評価するメタ評価（C3 の報酬モデル評価と手法が共通）
  - 蒸留・RL で IFEval が上がっても IFBench では上がらないなど、開発用と未見のベンチマークの差
  - 審判モデルを変えたときの順位の安定性
- **読む順番**: MT-Bench (2306.05685) → LC AlpacaEval (2404.04475) → Arena-Hard (2406.11939) → LLM-as-a-Judge サーベイ (2411.15594) → IFEval (2311.07911) → IFBench (2507.02833)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) | 論文 | 2023 | 審判 LLM 方式を確立。GPT-4 と人間の一致率 80% 超 |
| [Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475) | 論文 | 2024 | 長さの偏りを回帰で除去し、Arena との相関を 0.98 に |
| [Arena-Hard and BenchBuilder](https://arxiv.org/abs/2406.11939) | 論文 | 2024 | Arena のログから難問を自動抽出。スタイル制御で長さ・書式の操作に強くする |
| [WildBench](https://arxiv.org/abs/2406.04770) | 論文 | 2024 | 実ユーザーの難しい質問とチェックリストによる採点 |
| [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594) | サーベイ | 2024 | 審判の偏りと信頼性向上策の整理 |
| [Instruction-Following Evaluation for LLMs (IFEval)](https://arxiv.org/abs/2311.07911) | 論文 | 2023 | 25 種の検証可能な指示、541 問 |
| [Generalizing Verifiable Instruction Following (IFBench)](https://arxiv.org/abs/2507.02833) | 論文 | 2025 | 未見の 58 制約。多くのモデルが IFEval に過学習していると報告 |
| [FollowBench](https://arxiv.org/abs/2310.20410) | 論文 | 2023 | 制約を 1 段ずつ追加して難度を上げる多段評価 |
