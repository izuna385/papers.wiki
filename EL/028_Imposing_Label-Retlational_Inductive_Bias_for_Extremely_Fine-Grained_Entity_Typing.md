[Imposing Label-Relational Inductive Bias for Extremely Fine-Grained Entity Typing
Wenhan](https://arxiv.org/abs/1903.02591)

submitted NAACL2019


[code](https://github.com/xwhan/Extremely-Fine-Grained-Entity-Typing)

## Task

* (Ultra-Fine-Grained)Entity Typing

## Research Question

* typingラベルについて、階層構造の事前アノテーション無しにtyping間の関係を捉える方法は？


## Approach  

* trainデータからtyping共起グラフを構築し、GCNを用いてcorrelationをencodingする。

## memo

* Model

  ![labelGCN](./img/ImposeLabelGCN.png)

  #### Next to read

  * GCNは読まないと分からない。

    > Graph Convolution Network (GCN) (Kipf and Welling, 2016)

  * self attentive encoder

    > we then apply a self-attentive en-coder (McCann et al., 2017) on the top to get the final context representation C.

  * Mention-context interaction の手法について

    > a stronger interaction be- tween the mention and context with an attention- based matching module, which has shown its ef- fectiveness in recent natural language inference models (Mou et al., 2016; Chen et al., 2017)

  * gaussian error linear unitの意味

    > where ρ(·) is a gaussian error linear unit (Hendrycks and Gimpel, 2016)

  * Some baselines

    * AttentiveNER(Shimaoka,2016)

    * AFET(Ren, 2016a)

    * LNR(Ren, 2016b)

    * NFETC(Xu and Barbosa,2018)

---



## reading memo

### Abstract

 * 既存のEntity Typingはラベル間の（階層）関係をKBを伝に利用し、typing Accuracy の向上を行っていた。

 * その設定は現実的な場合を考慮していない。

    * typeの数が莫大であるときに、事前に階層構造をアノテーションすることは出来ない。

    * 仮に上記がなされたとしても、そのセットの中にないunseenなtypeに対応できない。

  * GCNを用いて、ラベル間のsimilalityと共起頻度を捉えることを考える。（著者らは, *label-relational inductive bias* と呼んでいる。)

  * Ultra-fine typingタスクにて、F1値を15.3%向上させた。

  * 既存のtypingデータセットでも、提案モデルでの精度向上を見た。

### Introduction

* Entity typingもRE,Coreference,QA等のdownstream taskには有効。

* 現実問題では、1mentionに対して、膨大なtypingの中から適する **複数の** typingを充てることがあり、これは未だに難しいタスクである。

* その場合に問題になって来るのが、typing同士の関係である。

  * 例えば、あるmentionやentityが"criminal"と判定されたのであれば、そのmention/entityは"person"のtypeも持っているはずである。一方で、そのmention/entityが"police officer"のtypeは持っていないと考えれられる。

  * このような、type間の関係を考慮していないモデルの場合、精度は低く、再現性のあるtype予測ができない。

  * 実例がTable1にある。人から見て明らかな矛盾するtype予測を行ってしまっている。

* 既存のentity typing研究では、givenな階層構造を用いたり、enhanced type label encodingsを用いてこれを解消しようとしていた。

* Distant supervisionにより、そもそも階層構造を既に持っているKBからtypeを獲得する手法も存在したが、既存のKBに存在するtypingは限られるので、KB上にunseenなtypingに対処できないという問題点があった。

* 本論文では、階層構造の事前付与無しにtyping同士の関係を捉えるモデルを提案する。

  > Specifi- cally, this layer learns to incorporate a label affin- ity matrix derived from global type co-occurrence statistics and word-level type similarities.

* Hierarchical Lossの論文(Shikhar, 2018)がencoding簡単すぎているというのも読んでいて思った。


  この論文では、attention-based mention-context matching module を提唱。


* 本論文の寄与は以下の3つ

  * graph propagation layerを挟むことで、階層構造の事前付与なしに、typing間の（階層構造を含む）implicitな関係を捉えることに成功し、それをEntity Typingタスクへ流用した。

  * mention encodingにattentionを用い、mention,context間の相互作用も加味してmention をencodingし、entityへと結びつける。

  * Ultra-Fine Datasetにおける莫大な予測精度の向上に加え、contradictory なラベル予測を防止することに成功。

### 2 Related Work

#### Fine-Grained Entity Typing

* Freebaseを用いた単純なDistant supervision(Ling, Weld, 2012)では、contextを無視しており、contextとの依存までを考慮したapplicationへの適用は出来ない。

* Shimaoka,2016らの、attentionを用いたニューラルELモデル

* 事前に与えられた階層構造アノテーションから、noisyなアノテーションを判別するAFETモデル(Ren,2016)

* Xu and Barbosa,2018らの、階層構造を用いてspecificすぎるtypeのノイズを低減するモデル→要チェック

* これらの先行研究と異なり、本論文の提唱モデルでは、labelのgivenな構造を前提としない。

* そのかわり、***relational bias*** をモデルのパラメータに強制する。(この部分は、続く部分を読まないと何を言っているか不明)

### 3 Task Definition

* input: raw sentence $C$,mention span $M$

  output: predicted type set $T_m \space of \space M$ from a candidate type set $T$

* $T$ のtypeは10,000以上

* mentionには名詞、代名詞、named entityの3つが主。

* multi-label classification problem

### 4 Methodology

#### 4.1 Representation Model

* この部分は既存のcontext encodingと変わらない。(Shimaoka et al., 2016; Xu and Barbosa, 2018; Choi et al., 2018)

* pretrained GloVe とposition embedding を使用する。position embeddingについては、曖昧性を解消したいmention の中にいるのか、その前にいるのか、後ろにいるのかの3つをvector representation として使用する。

  →実装を見てみないとなんとも言えません。

* 上記をBi-LSTMに突っ込むことで、各ステップ $t \in [1, l_c]$ cはコンテキストと思われる。　それぞれのステップに対して、context word数 $l_c$ 及び、隠れコンテキスト層 $h_c$ 次元である、context hidden vector $\mathcal{C}_h$ を得る。

* $\mathcal{C}_h$ に対して、McCann 2017 らの self-attentive encoderを、最終Context representation $\mathcal{C}$ を得るために適用する。

* mention encodingについても、character CNN を用いる点だけが異なり、上記に似たself-attentive encoderを用いる。詳しくは(Shimaoka et al., 2017) and (Choi et al., 2018) を見よ。

  * https://github.com/shimaokasonse/NFGEC

    あるいは本論文の著者実装を見る。

#### 4.2 Mention-Context Interaction

* 使えそう。略語の解消にも使える？

  (Mou et al., 2016; Chen et al., 2017)でも用いられているモデル。

  本論文のデータセットでは、$he$ などといった代名詞のmentionも多く含まれる。

  これまでの entity linkingでは良い特徴量として働いていた、$[\mathcal{C};\mathcal{M}]$ では、mention内自身に多くの情報量があったからこそ、ある程度の精度が出ていた。

  しかし、今回はその特徴量では不十分。

  * > a stronger interaction be-tween the mention and context with an attention-based matching module, which has shown its effectiveness in recent natural language inference models

  * (5)-(7)式について、著者にメールを送る。

  * context-mention featureをガウシアン誤差線形ユニットとシグモイド関数で取り出す。 $g$ が、mention/contextからどの程度情報量を取り出すかのレバーになっている、と理解できる。

    著者に質問する。

#### 4.3 Imposing Label-Relational Inductive Bias

  * Hierarchical Loss(Shilhar, et al, 2018) でも言及されたように、type-predictionをNつの独立した二値分類問題として捉えることは、type間に存在する関係を無視することになる。

  * 任意の、上記の問題でEntity typingを解く場合、最後の線形レイヤにおけるパラメータ共有行列 $W_o$ だけが、type間のimplicitな関係を捉えていることになる。


  * $W_o$に加えて、graph propagation layerを加えることで、上記の問題を解決する。


  * type co-occurence matrixの構築

    > if t2 co-appears with t1 more often than another type t3, the prob- abilities of t1 and t2 should have stronger depen-
    Person Engineer Politician Musician
    Figure 2: A snippet of the underlying type co- occurrence graph. Multiple edges between nodes are omitted here for clarity.
    dencies and the corresponding type vectors should be more similar in the vector space.

##### Corerelation Encoding via Graph convolution

  * *GCNについて読む必要あり*

    ajaent/co-occurrence matrix については、Kipf らのGCN文献を読まない限り、良くわからない。

    * が、行列=propagation層の一種であり、行列を重ねると、より遠いpairまで情報が伝播し、矛盾するpairを予測してしまう、らしい（もっとしっかり読まないと分からない。）

#### 4.4 Leveraging Label Word Embeddings

  * typingが持つpretrain embeddingsの情報をtypingに活かせるか？

  * Word Similarity matrixをgraph conv layerに組み込むことを提案。

### 5 Experiments

#### 5.1 Experiment Setup

  * crowdsource及びOntoNotesの両方で実験、比較実験のために、先行研究と舞台設定を等しくする。

  * BasilineはAttentiveNER(Shimaoka et al. 2016)

  * pre-defined type hierarchy を必要とするモデルは、このモデルとの比較にはならないので、取り上げない。

  * pre-defined type structures を用いた他の先行研究、あるやんけ！

    * AFET(Ren et al, 2016a)
    * LNR(Ren, et al, 2016b)
    * NFETC(Xu and Barbosa, 2018)

#### Evaluation Metrics

  * Mean reciprocal rank, macro precision, recall, F1で評価

  * precision-recall curveでも評価

  * OntoNotesでは先行研究に習い、acc, macro/micro f1で評価

#### Implementation Details

  * parameterはほとんど固定、実装を見てください。cf. appendix

  * BCE for OntoNotes, multi-task loss for Ultra-Fine.

#### 5.2 Evaluation on the Ultra-Fine Dataset

* LABELGCN(proposed) > AttentiveNER and Choi, et al, 2018.

#### 5.3 Ablation studies

* PR-curveを用いたタスク評価の提案。

#### 5.4 Fine-Grained Performance for Pronouns

* 代名詞のtyping予測における精度向上：略語にも使えるのでは？と考えた。

#### 5.5 Qualitative Analysis

* inconsistent なtyping予測を、提案モデルはベースラインよりより防ぐことが可能になっている。

#### 5.6 Evaluation on OntoNotes

  * 2つの知見が得られたと記載。

  > First, there should be a large-scale train- ing set so that the derived co-occurrence statistics can reasonably reflect the true label correlations.


  > Second, the samples themselves should also have higher label multiplicity.





written at 2019-04-24
