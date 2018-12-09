## writing

[Neural Collective Entity linking](http://www.aclweb.org/anthology/C18-1057)

submitted ACL2018

[code](https://github.com/TaoMiner/NCEL)

## Task

* Entity Linking

## Research Question

* グラフ構造を

* 要点を簡潔に

## Approach  

* RQに対応するアプローチと、なぜそのアプローチが有効であるか、なぜそのアプローチを採用したかを書く。

## memo

* 既存のELモデルを最もよく整理している。

  * entity付近のlocal contextを活かした　**local model** 及び、対象document内の全てのentityが、topically coherentであるという前提を置く **global model** に大別し、本論文の立ち位置はglobal model としている。

  * Yamada et al(2016) のモデルはlocal model。

* **global model** では、上記の前提のもとで、対象1document下でentity graphを構築する。この時、検出されたentityはnodeであり、edgeはrelationに相当する。

* 既存のEL global modelの問題点をまとめると、

  * 1 document内でgraphを構築するには、entity が少なすぎる。(data sparsity) (A)

  * 対象1 documentにentityが数100単位で含まれている場合のcomputational cost (B)

  * 少ない正解entity link annotationデータの存在を前提にしている点。 (C)

* (A)を克服するためにNN modelが台頭してきたが、既存のEL modelはlocal featureのみか、word/entity embeddingのみしかfeatureとして取り出していない。

* (B)を克服するための、例えばranking baseによるapproximate optimization はback propagateできない。

* (C)の対処法として [Gupta et al., 2017](./01_Entity_Linking_via_Joint_Encoding_of_Types,Descriptions,and_Context.md) では、wikipedia内の互いの参照関係を正解linkに用いているが、大量のnoisy linkも教師データとして用いてしまっている。

* model

![model](img/00109.png)

## next to read
 Cao et al., 2017 Bridge text and knowledge by learning multi-prototype entity mention embedding : for joint embedding of word and entities
written 2018-12-02
