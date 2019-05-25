[Modeling Relational Data with Graph Convolutional Networks
Michael](https://arxiv.org/abs/1703.06103)

submitted at ESWC2018

code:Tensorflow,pytorch

## Task

* Node(Entity) Classification / Link Prediction

## Research Question

* 畳み込みによる周辺node/edge情報付与は、より良い(=Node classification / Link Predictionに有用な) 情報を持つことになるか？

## Approach  

* 各relation $r$ に対して畳み込みフィルタ $W_r$ を用意して学習させる。

  ただし、これをそのまま行うとパラメータ爆発に繋がるので、 $W_r$ を基底に分解して学習させる。

## Next to read

* Couvolutional 2D Knowledge Graph Embeddings

* Modeling Relational Data with Graph Convolutional Networks

* End-to-end Structure-Aware Couvolutional Networks for Knowledge Base Completion

---

## memo

 DMLA で図解する予定

### Abstract

* タスクはEntity ClassificationとLink Predictionの２つ

* Link Predictionに用いられるfactorization model(DistMult等)に、畳み込みエンコーダを付け加えることでパフォーマンスが更に上昇することも示す。

### 1 Introduction

* Entity classificationは、Kipf et al(2017) と同様に、各ノードに対して、最終層にsoftmaxを噛ませて分類を行う。

* classifierが学習されたnode representationを受け取り、ラベルを各ノードに対して予測する。

* Loss functionは、素直にCross Entropy

* 提唱するLink Predicitonモデルは、Autoencoderとも見て取れる。

  > Our link prediction model can be regarded as an autoen-
coder consisting of (1) an encoder: an R-GCN producing latent feature representations of entities, and (2) a decoder: a tensor factorization model exploiting these representations
to predict labeled edges.

* decoderにはDistMultを用いる。

* FB15k-237 等既存のデータセットで精度向上を示した。

### 2 Neural relational modeling

* 問題の定式化

* 図については、手書きでホワイトボードに書く予定。

* ノード自身のpropagation行列: $W_0$

  周辺の、relationに応じたpropagation行列: $W_r$

    畳み込みフィルタを今回は線形行列にしたが、別の非線形フィルタでも良い。この部分はfuture workとする、とも記載されている。

* Figure 2で注意すべきは、inverse relationは別のrelationとして扱っているということ。よって、もしrelationがdirectedであれば、$2N$ 個（この図の場合）緑の行列が上から並ぶことになる。

* $W_r$ によるパラメータ爆発を抑えるために、基底への分解を行う((3)(4))

  ここは要チェック

* Parameter Sharing for rに対しては理解したが、Sparsity Constraint(Autoencoderでもよく用いられる)については要チェック

  > https://www.quora.com/What-is-the-purpose-of-sparsity-constraint-in-autoencoder

* 上記手続きをL層重ねる。(さながら、画像のConvolutionでよく見る図のように)

### 3 Entity Classification

* 全ラベルでノードに対してCE、これを全ノードに対して。

### 4 Link Prediction

* 今回はReal Valuedなentity representation

### 5 Empirical Evaluation

* Hierarchical hub 的なグラフでは、GCNの効果が薄いことをTable2は示している。(MUTAG, BGS)

* Link prediction resultではFB15-kのリークを考慮したデータセットの説明、種々のデコーダ(DistMult以外)での比較を行っている。

* Table5 で、DistMultのみをデコーダとしてLinkPredictionを行うと、GCN層ありと比較してパフォーマンスが著しく落ちていることは、注目に値する。

### 追記　2019-05-24

 * GCN, 意味なし？

   https://arxiv.org/abs/1905.09550

   本論文(Modeling Relational...)relationのinformationまで加味しているので、意味はあると思われるが


written 2019-05-08
