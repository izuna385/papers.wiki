[Mapping Text to Knowledge Graph Entities using Multi-Sense LSTMs](https://aclanthology.coli.uni-saarland.de/papers/D18-1221/d18-1221)

submitted EMNLP2018


[code](https://github.com/cambridgeltl/SIPHS)

## Task
* Entity linking

## Research Question

* text のみで構成したembedding空間と、KBから構成したembedding空間は、一般にはその空間で閉じている。
２つの空間にするノードを結ぶ良い写像を、どのように構成するか。

  * textもKBもグラフ構造を持つので、どちらも手法を固定して空間を構成することは可能である。

  * 特にdomain特化なKBを用いる場合を考えれば、２つの空間は一般に別物だと考えられる。

  * Multi sense wordの曖昧性解消を、従来は単独タスクとして解いていた。
  これを、entity linkingの部分タスクとして **同時に** 解けないか？

    * 元の発想 : entity link が成された時、entity付近の本来はmulti senseを持つwordもまた、disambiguateされているはずである。

## Approach  

* KBの各entityが持つdescriptionを新しいノードと見なし、KBをKB+normal word空間へ拡張する。グラフを構成した後、アルゴリズムを用いて各ノードにrepresentationを与える。

  * train時、対象documentに存在するnormal word 及び拡張KB space内のnoramal wordを射影のアンカーにすることが可能である。

* 多義語を含むコンテキストと、対象entity間のロスが最も小さくなるような意味を、多義語に与える。

## memo

* disambiguation layer を加えたLSTMを採用している。

![disambiguation LSTM](img/00108.png)

* graph構造からgraph representation を構成する方法は数多く存在するが、本論文ではrandom workを採用している。

* 'There is a direct analogy between such a set of random walks and a text corpus: each node corre- sponds to a word and the sequence of nodes vis- ited during a random walk is analogous to a sen- tence.'

* グラフの情報をどのように組み込み、それがなぜlinikingをenhanceしているのか？


written 2018-12-07
