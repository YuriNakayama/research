# クラスタ 4: 学習データセットとデータ評価（`training_datasets`）

## 概要

後学習で使うデータセットと、「どのデータが良いか」の評価方法を扱います。データは大きく **SFT 用の指示データ**（Alpaca・LIMA・Tulu 3 SFT mix・OpenHermes）、**推論トレース**（OpenR1-Math・OpenThoughts・s1K・LIMO）、**選好データ**（UltraFeedback・HelpSteer2・HH-RLHF）、**RLVR 用の問題と正解**（DeepScaleR・Big-Math・DeepMath-103K・DAPO-Math-17k）に分かれます。評価面では 2 つの問題が見えています。1 つは **データ選択手法の比較が小規模な設定に偏り**、大規模なデータ源から選ぶと多くの手法がランダム選択に負けること。もう 1 つは **RLVR データセットの多くが少数の上流データの派生で、ベンチマーク問題の混入も多い** ことです（後者は C7 の汚染につながります）。

## データの種類と代表例

```mermaid
graph TD
    D["後学習データ"]
    D --> S["SFT 指示データ"]
    D --> R["推論トレース"]
    D --> P["選好データ"]
    D --> V["RLVR 問題と正解"]
    S --> S1["Alpaca・Dolly<br/>初期"]
    S --> S2["LIMA・AlpaGasus<br/>少量高品質"]
    S --> S3["Tulu 3 SFT mix<br/>スキル別合成"]
    R --> R1["OpenR1-Math・OpenThoughts<br/>R1 系トレース"]
    R --> R2["s1K・LIMO<br/>1k 程度の厳選"]
    P --> P1["UltraFeedback<br/>AI 評価"]
    P --> P2["HelpSteer2<br/>人手の多属性評価"]
    V --> V1["DeepScaleR 40k"]
    V --> V2["Big-Math 251k"]
    V --> V3["DeepMath-103K<br/>除染済み"]
    V --> V4["DAPO-Math-17k"]
    V -.上流の重複.-> UP["NuminaMath・MATH・AIME 過去問"]
    R -.上流の重複.-> UP
```

| データセット | 用途 | 規模 | 作り方 | 評価上の注意 |
|------------|------|------|-------|------------|
| databricks-dolly-15k | SFT・蒸留 | 15k | 人手 | MiniLLM 系蒸留の標準学習データ（C5） |
| LIMA | SFT | 1k | 人手で厳選 | 「長い応答 1k 件」の単純な基準に負ける報告あり |
| Tulu 3 SFT mix | SFT | 約 940k | 公開データ + スキル別合成 | 評価セットに対して除染済み |
| OpenR1-Math-220k | 推論 SFT | 220k | NuminaMath 1.5 + R1 トレース | Math-Verify で検証 |
| s1K / LIMO | 推論 SFT | 約 1k | 難度と多様性で厳選 | 少量で効く条件の切り分けが必要 |
| UltraFeedback | 選好 | 約 64k プロンプト | GPT-4 が採点 | 審判の偏りが入る |
| HelpSteer2 | 選好・RM | 約 10k | 人手で 5 属性を採点 | 小規模だが RM の精度が高い |
| DeepScaleR | RLVR | 約 40k | AIME・AMC・Omni-MATH | 評価ベンチマークと上流が近い |
| Big-Math | RLVR | 251k | 厳格なフィルタ | 検証可能な閉じた形の答えに限定 |
| DeepMath-103K | RLVR | 103k | 学習分割のみから構築 | 除染を明示 |

## データ評価の方法

| 観点 | 指標・方法 | 代表研究 |
|------|----------|---------|
| 品質 | 審判 LLM による採点、報酬モデル | AlpaGasus |
| 多様性 | 埋め込みのクラスタ・意味的重複 | データ選択サーベイ |
| 重要度 | 勾配の影響度 | LESS |
| 公平な比較 | 同じ予算・同じベースモデル・大規模なデータ源 | Ivison et al. 2025 |
| 出所と重複 | 上流データの追跡、ベンチマークとの近似一致 | RLVR データの系譜 (2605.26971) |

## キーワード

- `instruction tuning data`
- `Tulu 3 SFT mix`
- `LIMA` / `AlpaGasus`
- `data selection` / `LESS`
- `reasoning traces` / `OpenThoughts`
- `OpenR1-Math-220k`
- `s1K` / `LIMO`
- `UltraFeedback` / `HelpSteer2`
- `preference data`
- `DeepScaleR` / `DAPO-Math-17k`
- `Big-Math`
- `DeepMath-103K`
- `data lineage`
- `decontamination`
- `random selection baseline`

## 調査方針

- **検索クエリ**: `instruction tuning data selection large scale random baseline`、`RLVR dataset lineage contamination`、`reasoning trace dataset quality evaluation`、`preference dataset comparison reward model`
- **情報源**: AllenAI（Tulu 3・データ選択）、Hugging Face（Open-R1）、OpenThoughts、NVIDIA（HelpSteer）、各データセットのデータカード
- **見るべき点**:
  - データ選択の評価が「どの規模のデータ源から、どの予算で、どのベンチマークで」行われたか
  - 学習データと評価ベンチマークの上流が同じかどうか（C1・C7）
  - 推論トレースの教師モデル（R1・QwQ 等）の違いが生徒の評価に与える影響（C5）
- **読む順番**: データ選択サーベイ (2402.05123) → Long Is More (2402.04833) → 大規模データ選択 (2503.01807) → 100 Days After R1 のデータ表 (2505.00551) → RLVR データの系譜 (2605.26971)

## 代表的なリソース

| タイトル | 種別 | 年 | 概要 |
|---------|------|----|------|
| [A Survey on Data Selection for LLM Instruction Tuning](https://arxiv.org/abs/2402.05123) | サーベイ | 2024 | 指示データ選択手法の整理（JAIR 2025） |
| [A Survey on Data Assessment and Selection for Instruction Tuning](https://arxiv.org/abs/2408.02085) | サーベイ | 2024 | 品質・多様性・重要度による評価。SFT による汚染の注意も含む |
| [LIMA: Less Is More for Alignment](https://arxiv.org/abs/2305.11206) | 論文 | 2023 | 1k 件の厳選データで整合できると主張 |
| [AlpaGasus](https://arxiv.org/abs/2307.08701) | 論文 | 2023 | 審判 LLM で Alpaca を 9k 件に絞る |
| [Long Is More for Alignment](https://arxiv.org/abs/2402.04833) | 論文 | 2024 | 長い応答 1k 件を選ぶだけで LIMA・AlpaGasus に勝つ |
| [LESS](https://arxiv.org/abs/2402.04333) | 論文 | 2024 | 勾配の影響度で目的タスク向けのデータを選ぶ |
| [Large-Scale Data Selection for Instruction Tuning](https://arxiv.org/abs/2503.01807) | 論文 | 2025 | 大規模なデータ源では多くの選択手法がランダムに負ける |
| [Tülu 3](https://arxiv.org/abs/2411.15124) | 技術報告 | 2024 | SFT・DPO・RLVR の全データと除染手順を公開 |
| [UltraFeedback](https://arxiv.org/abs/2310.01377) | 論文 | 2023 | GPT-4 採点による大規模選好データ |
| [HelpSteer2](https://arxiv.org/abs/2406.08673) | 論文 | 2024 | 人手の多属性評価による小規模・高品質な選好データ |
| [Big-Math](https://arxiv.org/abs/2502.17387) | 論文 | 2025 | RL 用の検証可能な数学問題 251k |
| [DeepMath-103K](https://arxiv.org/abs/2504.11456) | 論文 | 2025 | 難度が高く除染済みの RLVR 用数学データ |
| [DAPO](https://arxiv.org/abs/2503.14476) | 論文 | 2025 | RLVR 手法と DAPO-Math-17k を公開 |
| [RLVR Datasets and Where to Find Them](https://arxiv.org/abs/2605.26971) | 論文 | 2026 | 16 の RLVR データを約 20 の上流に遡り、ベンチマーク混入を検出 |
