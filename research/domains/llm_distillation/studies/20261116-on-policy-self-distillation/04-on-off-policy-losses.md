# on-policy / off-policy の loss 比較（LLM の事後学習）

self-distillation に限らず LLM の事後学習全体について、on-policy と off-policy の違いを説明します。すべての手法を 1 つの共通形の loss に当てはめてから比べます。

## 0. 記法

| 記号 | 意味 |
|---|---|
| $x$ | 問題文（プロンプト） |
| $y = (y_1, \dots, y_T)$ | モデルの出力（軌跡） |
| $y_{<t} = (y_1, \dots, y_{t-1})$ | ステップ $t$ より前に生成済みのトークン列（接頭辞） |
| $\pi_\theta$ | パラメータ $\theta$ を持つ学習中の LLM（方策） |
| $\pi_{T}$ | 外部の教師モデル |
| $\mu$ | 固定データの分布（人手の模範解答、別モデルの出力など） |
| $s$ | 正解の解法（OPSD で教師役だけに見せる特権情報） |

LLM は自己回帰的に生成するので、軌跡全体の確率は各トークンの条件付き確率の積になります。

$$
\pi_\theta(y \mid x) = \prod_{t=1}^{T} \pi_\theta(y_t \mid x, y_{<t})
$$

## 1. 共通の枠組み

事後学習の loss のほとんどは、次の形に書けます。

$$
\mathcal{L}(\theta) = \mathbb{E}_{x} \; \mathbb{E}_{y \sim q(\cdot \mid x)} \big[ \ell(\theta; x, y, \text{信号}) \big]
$$

各手法は、次の 2 つを指定すると決まります。

| 指定するもの | 選択肢 |
|---|---|
| $q$：軌跡 $y$ の生成元 | off-policy：$q = \mu$（固定データ、人間、別モデル）／ on-policy：$q = \pi_\theta$（学習中のモデル自身） |
| $\ell$：1 本の軌跡にかける損失 | 正解トークン／教師の分布／選好ペア／スカラー報酬 |

**約束事**：$q = \pi_\theta$ のときも、サンプリングした $y$ は固定データとして扱い、$q$ には勾配を流しません（stop-gradient）。勾配が正しくなるように工夫するのは $\ell$ 側の役目です。

$\theta$ が更新されると $\pi_\theta$ も変わるので、on-policy の軌跡は**その時点のモデルで生成し直す**必要があります。

以下では、各手法の $q$ と $\ell$ を示してから、それを共通形に代入した式を書きます。

## 2. exposure bias を式で見る

ステップ $t$ でモデルが置かれる「状態」は接頭辞 $s_t = (x, y_{<t})$ です。問題は、この状態がどの分布から来るかです。

$$
\text{学習時: } s_t \sim d^{q}_t \qquad\qquad \text{推論時: } s_t \sim d^{\pi_\theta}_t
$$

学習で小さくするのは $d^{q}$ の上での誤差ですが、推論時の性能は $d^{\pi_\theta}$ の上での誤差で決まります。

$$
\mathbb{E}_{s \sim d^{q}} \big[ \text{err}(s) \big] \;\neq\; \mathbb{E}_{s \sim d^{\pi_\theta}} \big[ \text{err}(s) \big] \qquad (q \neq \pi_\theta \text{ のとき})
$$

このずれが exposure bias です。$q = \pi_\theta$（on-policy）にすれば、両辺の分布が一致します。

模倣学習の古典的な解析（Ross & Bagnell の DAgger の系列）では、1 ステップあたりの誤り率を $\varepsilon$ とすると、累積誤差について次の結果が知られています。

- off-policy（教師の接頭辞の上で学習）：最悪 $O(T^2 \varepsilon)$ まで増える。誤りが雪だるま式に効くためです。
- on-policy（自分の分布の上で学習）：$O(T \varepsilon)$ に抑えられる。

長い思考過程（CoT）ほど $T$ が大きいので、この差が効きます。

## 3. 信号の種類ごとに off / on を並べる

### (A) 模倣：正解トークンを当てる

| 手法 | $q$ | $\ell$ |
|---|---|---|
| off：SFT | $\mu$（人手の模範解答） | 式 (A-off) |
| on：RFT / STaR | $\pi_\theta$ | 式 (A-on) |

$$
\text{(A-off)} \quad \ell = -\sum_{t} \log \pi_\theta(y_t \mid x, y_{<t})
$$

$$
\text{(A-on)} \quad \ell = -\mathbb{1}[r(x,y)=1] \sum_{t} \log \pi_\theta(y_t \mid x, y_{<t})
$$

共通形に代入すると、次のようになります。

$$
\mathcal{L}_{\mathrm{SFT}} = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \mu} \Big[ -\sum_{t} \log \pi_\theta(y_t \mid x, y_{<t}) \Big]
$$

$$
\mathcal{L}_{\mathrm{RFT}} = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \pi_\theta} \Big[ -\mathbb{1}[r(x,y)=1] \sum_{t} \log \pi_\theta(y_t \mid x, y_{<t}) \Big]
$$

- $\ell$ はほぼ同じで、**$q$ が違うだけ**です。
- on 版の $\ell$ には指示関数が付きます。自分の出力には誤答も含まれるので、正解したものだけを残すためです。
- 実際には「生成 → 選別 → まとめて SFT」をラウンドごとに繰り返すことが多く、各ラウンドの途中では少し off-policy になります。

### (B) 蒸留：教師の分布に近づける

接頭辞 $(x, y_{<t})$ での次トークン分布どうしの KL を、次のように略記します。

$$
\mathrm{KL}_t(p \Vert q) = \mathrm{KL}\big( p(\cdot \mid x, y_{<t}) \;\Vert\; q(\cdot \mid x, y_{<t}) \big)
$$

| 手法 | $q$ | $\ell$ |
|---|---|---|
| off：KD / SeqKD | $\pi_{T}$（教師モデル） | 式 (B-off) |
| on：OPD / GKD | $\pi_\theta$ | 式 (B-on) |
| on：OPSD | $\pi_\theta$ | 式 (B-opsd) |

$$
\text{(B-off)} \quad \ell = \sum_{t} \mathrm{KL}_t(\pi_{T} \Vert \pi_\theta)
$$

$$
\text{(B-on)} \quad \ell = \sum_{t} \mathrm{KL}_t(\pi_\theta \Vert \pi_{T})
$$

$$
\text{(B-opsd)} \quad \ell = \sum_{t} D\big( \pi_\theta(\cdot \mid x, y_{<t}) \;\Vert\; \pi_{\bar\theta}(\cdot \mid x, s, y_{<t}) \big)
$$

共通形に代入すると、次のようになります。

$$
\mathcal{L}_{\mathrm{KD}} = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \pi_{T}} \Big[ \sum_{t} \mathrm{KL}_t(\pi_{T} \Vert \pi_\theta) \Big]
$$

$$
\mathcal{L}_{\mathrm{OPD}} = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \pi_\theta} \Big[ \sum_{t} \mathrm{KL}_t(\pi_\theta \Vert \pi_{T}) \Big]
$$

$$
\mathcal{L}_{\mathrm{OPSD}} = \mathbb{E}_{(x,s)} \; \mathbb{E}_{y \sim \pi_\theta} \Big[ \sum_{t} D\big( \pi_\theta(\cdot \mid x, y_{<t}) \;\Vert\; \pi_{\bar\theta}(\cdot \mid x, s, y_{<t}) \big) \Big]
$$

- $q$ が教師か自分かで、**どの接頭辞 $y_{<t}$ の上で分布を比べるか**が変わります。off 版は教師が書いた接頭辞の上、on 版は自分が書いた接頭辞の上です。
- KL の向きも入れ替わっています。その理由は §4 で説明します。
- $D$ は分布間のダイバージェンスで、reverse KL や JSD がよく使われます。
- OPSD は OPD の $\ell$ の中で、教師 $\pi_{T}$ を「解法 $s$ を文脈に入れた自分 $\pi_{\bar\theta}$」に置き換えたものです。$\bar\theta$ は $\theta$ に stop-gradient を掛けたもの（またはその時点のコピー）で、教師側には勾配を流しません。$q$ は OPD と同じです。
- 教師は別のモデルではなく、パラメータを共有する自分自身です。追加で必要なのは「$s$ を文脈に入れた順伝播」1 回分だけです。論文が主張するメモリ削減は、この構造から来ています。

#### OPSD の教師と生徒

| 役 | 分布 | 見ている文脈 |
|---|---|---|
| 生徒 | $\pi_\theta(\cdot \mid x, y_{<t})$ | 問題文と、自分がここまで生成した接頭辞 |
| 教師 | $\pi_{\bar\theta}(\cdot \mid x, s, y_{<t})$ | 上に加えて、正解の解法 $s$ |

### (C) 嗜好学習：良い応答と悪い応答のペアから学ぶ

ここだけは $y$ をペア $(y^{w}, y^{l})$（勝ち・負け）に読み替えます。$q$ は「ペアを作って勝敗を付ける過程」になります。

| 手法 | $q$ | $\ell$ |
|---|---|---|
| off：オフライン DPO | 既存の選好データ $\mathcal{D}_{\mathrm{pref}}$ | 式 (C) |
| on：Online DPO | $\pi_\theta$ で 2 本生成し、報酬モデルや評価器で勝敗を付ける | 式 (C)（同じ） |

$$
h_\theta(x, y) = \log \frac{\pi_\theta(y \mid x)}{\pi_{\mathrm{ref}}(y \mid x)}
$$

$$
\text{(C)} \quad \ell = -\log \sigma\big( \beta h_\theta(x, y^{w}) - \beta h_\theta(x, y^{l}) \big)
$$

共通形に代入すると、次のようになります。

$$
\mathcal{L}_{\mathrm{DPO}} = \mathbb{E}_{x} \; \mathbb{E}_{(y^{w}, y^{l}) \sim \mathcal{D}_{\mathrm{pref}}} \Big[ -\log \sigma\big( \beta h_\theta(x, y^{w}) - \beta h_\theta(x, y^{l}) \big) \Big]
$$

$$
\mathcal{L}_{\mathrm{OnlineDPO}} = \mathbb{E}_{x} \; \mathbb{E}_{(y^{w}, y^{l}) \sim \pi_\theta + \text{評価器}} \Big[ -\log \sigma\big( \beta h_\theta(x, y^{w}) - \beta h_\theta(x, y^{l}) \big) \Big]
$$

- **$\ell$ はまったく同じで、$q$ だけが違います**。on と off の違いが最も純粋に表れる例です。
- オフライン DPO の選好データは別のモデルの出力から作られていることが多く、学習が進むほど「自分が実際に出しそうにない応答」の比較から学ぶことになります。

### (D) 強化学習：スカラー報酬を最大化する

| 手法 | $q$ | $\ell$ |
|---|---|---|
| on：REINFORCE | $\pi_\theta$ | 式 (D-1) |
| on（少しだけ off）：PPO / GRPO | 直前のパラメータの方策 $\pi_{\mathrm{old}}$ | 式 (D-2) |
| off：重要度重み付き RL | $\mu$（任意の別分布） | 式 (D-3) |

$$
\text{(D-1)} \quad \ell = -R(x,y) \log \pi_\theta(y \mid x)
$$

$$
\text{(D-2)} \quad \ell = -\sum_{t} \min\big( \rho_t A_t, \; \mathrm{clip}(\rho_t, 1-\epsilon, 1+\epsilon) A_t \big), \qquad \rho_t = \frac{\pi_\theta(y_t \mid x, y_{<t})}{\pi_{\mathrm{old}}(y_t \mid x, y_{<t})}
$$

$$
\text{(D-3)} \quad \ell = -\prod_{t=1}^{T} \frac{\pi_\theta(y_t \mid x, y_{<t})}{\mu(y_t \mid x, y_{<t})} \; R(x,y)
$$

$A_t$ はアドバンテージです。GRPO では、同じ問題に対する複数の回答の報酬をグループ内で正規化して作ります。KL 正則化の項は省略しています。

共通形に代入すると、次のようになります。

$$
\mathcal{L}_{\mathrm{REINFORCE}} = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \pi_\theta} \big[ -R(x,y) \log \pi_\theta(y \mid x) \big]
$$

$$
\mathcal{L}_{\mathrm{PPO/GRPO}} = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \pi_{\mathrm{old}}} \Big[ -\sum_{t} \min\big( \rho_t A_t, \; \mathrm{clip}(\rho_t, 1-\epsilon, 1+\epsilon) A_t \big) \Big]
$$

$$
\mathcal{L}_{\mathrm{offRL}} = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \mu} \Big[ -\prod_{t=1}^{T} \frac{\pi_\theta(y_t \mid x, y_{<t})}{\mu(y_t \mid x, y_{<t})} \; R(x,y) \Big]
$$

ポイントは、**$q$ と学習中の方策 $\pi_\theta$ のずれを $\ell$ の中で補正している**ことです。

- **REINFORCE**：$q = \pi_\theta$ なのでずれはありません。$\ell$ に $\log \pi_\theta$ が入っているのは、$q$ に勾配を流さない代わりに、方策勾配を $\ell$ 側で再現するためです。

$$
\nabla_\theta \, \mathbb{E}_{y \sim \pi_\theta}[R] = \mathbb{E}_{y \sim \pi_\theta}\big[ R \, \nabla_\theta \log \pi_\theta(y \mid x) \big]
$$

- **PPO / GRPO**：同じ生成データで数回更新するので、$q = \pi_{\mathrm{old}}$ と $\pi_\theta$ の間にわずかなずれが生じます。これを、トークン単位の比 $\rho_t$ とクリップで抑えています。
- **完全な off-policy の RL**：補正の重みが $T$ 個の比の積になります。長い系列では値が発散するかゼロに潰れるため、LLM では実用が難しいです。「off-policy の RL は難しいので、RL の代わりに DPO のような形を使う」という流れは、ここから来ています。

## 4. KL の向きと on / off は連動している

系列全体の KL を目的関数として、共通形 $\mathbb{E}_{y \sim q}[\ell]$ に書き直すと、$q$ が自動的に決まります。

### forward KL

$$
\mathrm{KL}(\pi_{T} \Vert \pi_\theta) = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \pi_{T}} \big[ \log \pi_{T}(y \mid x) - \log \pi_\theta(y \mid x) \big]
$$

$$
\Rightarrow \quad q = \pi_{T} \;\; (\text{off}), \qquad \ell = -\log \pi_\theta(y \mid x) + \text{const}
$$

$\theta$ に関係するのは $-\log \pi_\theta$ の部分だけなので、これは**教師の出力への SFT**（(A) で $\mu = \pi_{T}$ としたもの）と同じです。

### reverse KL

$$
\mathrm{KL}(\pi_\theta \Vert \pi_{T}) = \mathbb{E}_{x} \; \mathbb{E}_{y \sim \pi_\theta} \big[ \log \pi_\theta(y \mid x) - \log \pi_{T}(y \mid x) \big]
$$

$$
\Rightarrow \quad q = \pi_\theta \;\; (\text{on}), \qquad \ell = -\sum_{t} r_t
$$

$$
r_t = \log \pi_{T}(y_t \mid x, y_{<t}) - \log \pi_\theta(y_t \mid x, y_{<t})
$$

この $\ell$ は、(D) の RL でトークンごとに報酬 $r_t$ を与えたものと同じ形です。

- **GRPO**：$q = \pi_\theta$ で、$\ell$ は系列の最後に 1 回だけ得る報酬 $R$ で決まります。疎な信号です。
- **OPD / OPSD**：$q = \pi_\theta$ で、$\ell$ は全トークンの報酬 $r_t$ で決まります。密な信号です。

つまり、**$q$ が同じ on-policy の RL の仲間で、$\ell$ に入る報酬の密度だけが違う**と整理できます。

性質の違いもあります。

- forward KL は、教師の分布全体を覆おうとします（mode-covering）。生徒の能力が足りないと、確率をぼやけて広く配ってしまいます。
- reverse KL は、教師の高確率な部分の一つに集中します（mode-seeking）。容量の小さい生徒でも破綻しにくい性質があります。

## 5. 全体の比較表（$q$ と $\ell$ で整理）

| 手法 | $q$ | $\ell$（参照する式） | 信号の密度 | 必要なもの |
|---|---|---|---|---|
| SFT | $\mu$（人手） | (A-off) | 密 | 模範解答 |
| KD / SeqKD | $\pi_{T}$ | (B-off) | 密 | 教師モデル |
| オフライン DPO | $\mathcal{D}_{\mathrm{pref}}$ | (C) | 系列単位 | 選好データ |
| RFT / STaR | $\pi_\theta$ | (A-on) | 密（正解の軌跡のみ） | 検証器 |
| Online DPO | $\pi_\theta$ | (C) | 系列単位 | 報酬モデル・評価器 |
| PPO / GRPO | $\pi_{\mathrm{old}}$ | (D-2) | 疎 | 報酬・検証器 |
| OPD / GKD | $\pi_\theta$ | (B-on) | 密 | 教師モデル（ロジット） |
| OPSD | $\pi_\theta$ | (B-opsd) | 密 | 解法データ |

表の上の 3 行が off-policy（$q$ が $\pi_\theta$ 以外）、下の 5 行が on-policy（$q$ が $\pi_\theta$ またはそれにごく近い分布）です。

## 6. $q$ の選び方がもたらす長所と短所

| | off-policy（$q = \mu$） | on-policy（$q = \pi_\theta$） |
|---|---|---|
| 計算コスト | 安い。$y$ を事前に作って使い回せる | 高い。$\theta$ が変わるたびに生成し直す必要がある |
| 学習の安定性 | 高い。$q$ が固定なので教師あり学習と同じ扱い | 低め。$q$ 自体が学習とともに動く |
| exposure bias | ある。学習時の接頭辞の分布 $\mu$ と、推論時の分布 $\pi_\theta$ がずれる | ない。学習時も推論時も接頭辞は $\pi_\theta$ から来る |
| 自分のミスから学ぶ | できない。$y$ に自分の誤りが含まれない | できる |
| 探索 | $\mu$ の範囲に限られる | $\pi_\theta$ の範囲で探索できる。ただし $\pi_\theta$ がほぼ出せない解には届かない |
| データの陳腐化 | 学習が進むほど $\mu$ と $\pi_\theta$ が離れていく | $q$ は常に最新の $\pi_\theta$ |

## 7. 実際の事後学習パイプラインでの $q$ の推移

典型的には、**$q = \mu$ で土台を作り、$q = \pi_\theta$ で仕上げる**順に並べます。

```text
事前学習済みモデル
  → SFT          （q = μ：人手データ）       … 形式・指示追従を安く速く覚える
  → DPO          （q = D_pref：固定ペア）    … 応答の好みを大まかに合わせる
  → GRPO / OPD   （q = πθ：自分の生成）      … 推論時と同じ分布の上で弱点を直す
```

- **最初から $q = \pi_\theta$ にしない理由**：元のモデルが弱いと、自分の生成にろくな正解が含まれません。その結果、$\ell$ がほぼゼロになるか、無意味な信号しか得られません。いわゆるコールドスタート問題です。
- **最後に $q = \pi_\theta$ にする理由**：$q = \mu$ で学べる範囲が飽和したあとも、$\mu$ と $\pi_\theta$ のずれによる誤差が残ります。これは推論時の分布 $\pi_\theta$ の上で学習しないと取り切れません。
- **OPSD の位置づけ**：OPSD は $q = \pi_\theta$ を保ったまま、$\ell$ の中身を変えています。GRPO の疎な報酬 $R$ を密な (B-opsd) に置き換え、OPD の外部教師 $\pi_{T}$ を解法 $s$ を見た自分に置き換えたものです。

## 8. 実装上の補足

- **サンプリングの勾配**：$y$ の分布 $\pi_\theta$ 自体も $\theta$ に依存しますが、実際にはサンプリングした $y$ を固定データとして扱い、各位置の分布の差だけを微分する実装が一般的です（§1 の約束事）。
- **厳密には「ほぼ on-policy」**：1 回の生成で何回かパラメータを更新すると、軌跡は直前のパラメータで生成されたものになり、わずかに off-policy になります。
- **期待値の計算**：トークン単位のダイバージェンスは、語彙全体で計算する（full-distribution）場合と、サンプルしたトークンだけで推定する場合があります。

ここまでの定式化は一般的な整理で、PPO の価値関数や DPO の派生手法など細部は省略しています。論文ごとの $D$ の選び方などの違いは、各論文の本文で確認していません。
