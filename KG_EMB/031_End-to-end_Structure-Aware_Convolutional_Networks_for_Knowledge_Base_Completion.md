[End-to-end Structure-Aware Convolutional Networks for Knowledge Base Completion](https://arxiv.org/pdf/1811.04441.pdf)

submitted at AAAI2019

[code](https://github.com/JD-AI-Research-Silicon-Valley/SACN)

## Task

* KBC

## Research Question

* ConvEが無視している、KBのstructure(edge)情報はKBCに効くか？

## Approach  

* 多relation typeに対応したGCNで、自身のノード情報+relationに応じた周囲のノード情報を(multi-relational)GCNでencodeし、decoder側では $C$ カーネル分 $e_s, e_r$に対し1-DConvで特徴量を生成

## memo

* GCN時、最初は各ノードに対してGaussianからランダムに値が振られる。その後、

$$ dim2 \to dim 3 \to ... dim F^l$$

と、隠れ層を重ねるごとに拡張される。

* 1d conv

  https://qiita.com/niisan-tokyo/items/a94dbd3134219f19cab1

  https://speakerdeck.com/niisantokyo/ci-yuan-die-miip-mihuirutaniyoruyin-sheng-detafalseotoenkoda?slide=65

## memo

* ConvEとの比較を意識してもう一度読む必要あり(2019-06-03)

### Abstract

* ConvE には "structure enforcement" がembedding 空間には存在しないことを指摘。

* "structure enforcement" をGCNによって課した点が、ConvEとの違い。

* encoder:weighted GCN/ decoder: Conv-TransE

* GCNはR-GCNと同様に、edge relation type も活用する。

* decoderをConv-TransEにするメリットは、

  > The decoder Conv-TransE eneables the state-of-the-art ConvE to be **translational** between entities and relations while keeps the same link prediction performance as ConvE

* translational: 並進性

### Introduction

* ConvEはTrans-Eとは異なり並進対称性を保持しない

* TransE: $e_s + e_r \simeq e_0$

  * 並進対称性とはすなわち上式で定義される。

* ConvEはedge-edge を結ぶ構造情報を反映しない、これを反映させるためにGCNを用いる。

* W-GCNは結局、R-GCN

* 実験はFB15k-237/WN18RR でえ、評価指標はHITS@1,3,10

### METHOD

* relation typeによって重み付けが異なる点はR-GCNと同じ。

* Wにr依存性がないので、edgeのnode依存性はConv-TranEの方でカバーする。

* nodeにはnodeそのものの情報だけでなく、例えばgender やageといった特徴量(*attribute*) も入っていて良い。

  > Because these attributes exhibit in triplets, we represent the attributes similarly to the representation of the entity $o$ in relation triplets.

### Conv-TransE

* one-dimensional Convolutionのあとに $e_s$ と $e_r$ の合計を取る。

  * 結局 $\omega_c(\tau,0),\omega_c(\tau,1)$ は一次元フィルタ、 $\hat{e_s}, \hat{e_r}$ は各次元。entity embedding及びedge relation の次元数を一致させているのはここのため。

  * Convolutional kernel, padding についてまとめてあるサイトを見る必要あり。

  * 実装もpyTorchなので、特に(6)式に注意して眺めること。
  

##　Next to read

* ConvE

* ConvKB
