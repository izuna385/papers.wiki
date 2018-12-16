## writing

[Neural Collective Entity linking](http://www.aclweb.org/anthology/C18-1057)

submitted ACL2018

[code](https://github.com/TaoMiner/NCEL)

## Task

* Entity Linking

## Research Question

* 既存の *global model* を用いたELが持つ計算コストを、End-to−End train構造を壊さないまま減らすには？

  * *global model* とは、注目するdocument内の全てのentityがtopically coherentであることを前提に置く。

  * coherence判定にKnowledge Graphを用いたい。しかし、以下の手続きを全ての候補に対して行なう場合の、計算コストが問題と成る。

    * 注目する1 documentに対して、候補と成る1つのentity setを考える。

    * このentity setに対してKnowledge Graph 上でsub graph を構成し、このsubgraphからtopical coherenceを判定する。

    * 1 document 内に大量のentityが存在した場合、entity setだけでも候補は膨大となる。全てのentity setに対して毎回subgraphを構成し、coherenceを判定する際の計算コストが問題と成る。

  * ranking問題に落とし込んだ場合、計算コストは解消するが、End-to-Endでtrain出来なくなる。

## Approach  

* 1 entityの周辺のみがtopically coherentと成るように、注目entityの周辺entityのみを考慮し、topically coherentかどうかを判定する。

  * 発想は、畳み込みにおけるウインドウのスライディングと似ている。

    ウインドウを文書内でスライドさせていくことで、注目ドキュメント内全体でもtopically coherentに成る。

## memo

* *global model*　がグラフを用いたcoherence 判定を行なう場合、踏むELの具体的な手続き

  * 注目する文書に複数entityが存在する場合、各1-entityに候補正解linkが存在する・

  * 各entityの正解link候補から、Knowledge Graph上でsubgraphを構成する。このsubgraphからcoherenceを判定する。

* *Collective* の意味は？

* 既存のELモデルを最もよく整理している。

  * entity付近のlocal contextを活かした　**local model** 及び、対象document内の全てのentityが、topically coherentであるという前提を置く **global model** に大別し、本論文の立ち位置はglobal model としている。

  * Yamada et al(2016) のモデルはlocal model。

  * 既存の *global model*(後述) を用いたEntity linkingは、以下の3点を課題に持つ。

    * Knowledge Graph上で他entityとのlinkを殆ど持たないentityは、KGのstructureからELに使えるfeatureを引き出せない。

      * → NNを用いたモデルであっても、word embeddingのみを用いており、Graph structureの特徴を活かしていない。

    * global modelが置く前提下での、EL対象となる1documentに大量のentityが存在する時の計算コスト

      * → Ranking形式で候補をある程度絞る手法により、計算コストは解消される。しかし、Back propagationが出来なくなる。

    * 正解entity link annotation data の存在を前提としている。

      * → Wikipedia の Hyperlink annotationは疑似正解データ足りうるが、多くのnoisyなlink annotationを含む。

   これらを同時に解決したい。

* model

![model](img/00109.png)

## next to read
 Cao et al., 2017 Bridge text and knowledge by learning multi-prototype entity mention embedding : for joint embedding of word and entities
written 2018-12-02
