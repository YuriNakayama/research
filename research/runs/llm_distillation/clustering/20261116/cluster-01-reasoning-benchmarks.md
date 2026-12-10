# クラスタ 1: 推論ベンチマーク（数学・科学・コード）（`reasoning_benchmarks`）

## 概要

RLVR（検証可能な報酬による強化学習）と推論トレースの蒸留は、ほぼ例外なく **数学・科学・コードの正答率** で評価されます。答えが一意に決まり自動採点できるためです。代表は **AIME 2024 / 2025、MATH-500、AMC、OlympiadBench、Omni-MATH、GPQA-Diamond、LiveCodeBench、Humanity's Last Exam (HLE)** です。一方で、(1) **飽和**（MATH-500 や GSM8K は上位モデルの差が出ない）、(2) **汚染**（AIME 2024 や MATH-500 の学習データへの混入）、(3) **問題数の少なさ**（AIME は 30 問）という問題があり、**公開後に出題された問題だけで測る**（LiveCodeBench・MathArena）、**専門家が作った超難問を使う**（HLE・FrontierMath）といった対策が進んでいます。

## ベンチマークの位置づけ

```mermaid
graph TD
    RB["推論ベンチマーク"]
    RB --> MA["数学"]
    RB --> SC["科学"]
    RB --> CO["コード"]
    RB --> GE["総合・超難問"]
    MA --> MA1["飽和気味<br/>GSM8K・MATH-500"]
    MA --> MA2["競技数学<br/>AIME・AMC・OlympiadBench・Omni-MATH"]
    MA --> MA3["公開後の大会で評価<br/>MathArena"]
    SC --> SC1["GPQA-Diamond"]
    CO --> CO1["HumanEval・MBPP<br/>飽和"]
    CO --> CO2["LiveCodeBench<br/>公開日で区切る"]
    CO --> CO3["Codeforces レーティング"]
    GE --> GE1["HLE"]
    GE --> GE2["LiveBench<br/>毎月更新"]
```

| ベンチマーク | 領域 | 規模 | 採点 | 主な弱点 |
|------------|------|------|------|---------|
| GSM8K | 小学校算数 | 1,319 問 | 数値一致 | 飽和 |
| MATH-500 | 高校〜競技数学 | 500 問 | 式の同値判定 | 飽和・Qwen 系での汚染 |
| AIME 2024 / 2025 | 競技数学 | 各 30 問 | 整数一致 | 問題数が少なく分散が大きい、2024 は汚染の兆候 |
| OlympiadBench / Omni-MATH | 数学五輪級 | 数千問 | 式の同値判定 | 答えの形式が多様で検証が難しい |
| GPQA-Diamond | 大学院レベルの科学 | 198 問 | 4 択 | 選択肢があるため推測が効く |
| LiveCodeBench | 競技プログラミング | 継続追加 | テスト実行 | 期間の切り方で数値が変わる |
| HLE | 全分野の超難問 | 2,500 問 | 完全一致・択一 | 単一の最終解答に限られる |
| LiveBench | 総合 | 毎月更新 | 自動採点 | 期間ごとに比較が必要 |

## キーワード

- `AIME 2024` / `AIME 2025`
- `MATH-500`
- `GSM8K`
- `OlympiadBench`
- `Omni-MATH`
- `GPQA-Diamond`
- `LiveCodeBench`
- `Codeforces Elo`
- `Humanity's Last Exam (HLE)`
- `MathArena`
- `LiveBench`
- `benchmark saturation`
- `post-cutoff evaluation`
- `pass@1` / `avg@k`
- `answer equivalence checking`

## 調査方針

- **検索クエリ**: `"math reasoning benchmark" contamination 2025`、`"post-release" competition evaluation LLM`、`LiveCodeBench time window`、`benchmark saturation reasoning models`
- **情報源**: 各ベンチマークの原論文、MathArena のサイト、Epoch AI の分析記事、DeepSeek-R1 / Qwen3 / OLMo 系のテクニカルレポートの評価節
- **見るべき点**:
  - 各ベンチマークの「採点方法」（完全一致 / 式の同値 / テスト実行）と、それが C3（検証器）とどう重なるか
  - 何問で、何回サンプリングして平均を取っているか（C7 と接続）
  - 公開日と、評価対象モデルの学習データ締め切り日の関係
- **読む順番**: MathArena (2505.23281) → LiveCodeBench (2403.07974) → HLE (2501.14249) → ベンチマークサーベイ (2508.15361)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [MathArena: Evaluating LLMs on Uncontaminated Math Competitions](https://arxiv.org/abs/2505.23281) | 論文 | 2025 | モデル公開後に開催された数学大会で評価。AIME 2024 に汚染の強い兆候を報告 |
| [LiveCodeBench](https://arxiv.org/abs/2403.07974) | 論文 | 2024 | LeetCode・AtCoder・Codeforces の新問を継続収集し、公開日で区切って汚染を避ける |
| [LiveBench](https://arxiv.org/abs/2406.19314) | 論文 | 2024 | 推論・コード・数学・データ分析など 6 分野。毎月問題を追加 |
| [Humanity's Last Exam](https://arxiv.org/abs/2501.14249) | 論文 | 2025 | 専門家が作った 2,500 問の超難問 |
| [GPQA: A Graduate-Level Google-Proof Q&A Benchmark](https://arxiv.org/abs/2311.12022) | 論文 | 2023 | 検索しても解けない大学院レベルの科学問題。Diamond は 198 問 |
| [OlympiadBench](https://arxiv.org/abs/2402.14008) | 論文 | 2024 | 数学・物理の五輪級問題（多言語・マルチモーダル） |
| [Omni-MATH](https://arxiv.org/abs/2410.07985) | 論文 | 2024 | 4,000 問超の五輪級数学。難易度と分野のラベル付き |
| [A Survey on Large Language Model Benchmarks](https://arxiv.org/abs/2508.15361) | サーベイ | 2025 | 283 ベンチマークを分類。汚染と飽和を主要課題として整理 |
| [DeepSeek-R1](https://arxiv.org/abs/2501.12948) | 技術報告 | 2025 | AIME・MATH-500・GPQA・LiveCodeBench・Codeforces を使う評価の型を定着させた |
