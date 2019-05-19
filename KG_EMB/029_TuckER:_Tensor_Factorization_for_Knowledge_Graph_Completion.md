[TuckER: Tensor Factorization for Knowledge Graph Completion](https://arxiv.org/abs/1901.09590)

submitted 2019/01

[code,PyTorch](https://github.com/ibalazevic/TuckER)

## Task

* Knowledge Graph Completion/Link Prediciton.

## Research Question

* 非線形deepなKGEmbedding/KGC/Ling Prediction モデルの解釈性


## Approach  

* Tucker Decomposition(Tucker, 1966)による線形Link Preditciton モデル　

## memo

理論をきちんと追わないと駄目。Kolda, Bader2009も読むこと。

* CompLexのような、asymmetric関係を明示的に埋め込むことは考えない。

  > we make no distinction between the embeddings of an
entity depending on whether it appears as a subject or as an
object in a particular triple.

* RESCAL,DistMult, ComplEx $\in$ TuckERの証明。

* RESCAL のダメ出し

  > RESCAL is
prone to overfitting due to its large number of parameters,
which increases quadratically in the embedding dimension
with the number of relations in a knowledge graph.

* DistMultのダメ出し

  > DistMult cannot model asymmetric relations.

  > However, the linear transformation performed on subject entity embed- ding vectors in DistMult is limited to a stretch

* Tucker decomposition についてはKolda, Bader 2009を見る。

## Next to read

* Tucker Decompositionについては、論文内の文献も有用だが

  Introduction to Tensor Decompositions and their Applications in Machine Learning

  の方もうまくまとまっている。


written 2018-12-02
