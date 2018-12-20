## writing

[Neural Collective Entity linking](http://www.aclweb.org/anthology/C18-1057)

submitted ACL2018

[code](https://github.com/TaoMiner/NCEL)

## Task

* Entity Linking

## Research Question

* 既存の *global model* を用いたELが持つ計算コストを、End-to−End train構造を壊さないまま減らすには？

  * *global model* とは、注目するdocument内の全てのentityがtopically coherentであることを前提に置く。

  * coherence判定にKnowledge Graphを用いたい。しかし、以下の手続きを全ての候補に対して行なう場合の、計算コストが問題。

    * 注目する1 documentに対して、候補となる1つのentity setを考える。

    * このentity setに対してKnowledge Graph 上でsub graph を構成し、このsubgraphからtopical coherenceを判定する。

    * 1 document 内に大量のentityが存在した場合、entity setだけでも候補は膨大となる。全てのentity setに対して毎回subgraphを構成し、coherenceを判定する際の計算コストが問題となる。

  * ranking問題に落とし込んだ場合、計算コストは解消するが、End-to-Endでtrain出来なくなる。

## Approach  

* 1 entityの周辺のみがtopically coherentと成るように、注目entityの周辺entityのみを考慮してtopically coherentかどうかを判定し、KBのどのentityが対応するかを決定する。。

  * 発想は、畳み込みにおけるウインドウのスライディングと似ている。

    ウインドウを文書内でスライドさせていけば、注目ドキュメント全体でもtopically coherent であるはずだ、という発想。


## memo

* model

![model](img/00109.png)

## next to read
 Cao et al., 2017 Bridge text and knowledge by learning multi-prototype entity mention embedding : for joint embedding of word and entities


written 2018-12-02
