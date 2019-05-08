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



written 2019-05-08
