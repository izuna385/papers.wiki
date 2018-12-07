[Mapping Text to Knowledge Graph Entities using Multi-Sense LSTMs](https://aclanthology.coli.uni-saarland.de/papers/D18-1221/d18-1221)

submitted EMNLP2018


[code](https://github.com/cambridgeltl/SIPHS)

## Task
* Entity linking

## Research Question

* textのみで構成されたembedding空間と、KBのグラフ構造を元に構成したKB-embedding空間があり、2つの空間から良いrepresentationを持つ named entity + normal word空間を構成したい。

  * 正解linkから写像を構成する方法が良いentity + normal word representationを与えるとは限らない。

  * KBがdomain特化な場合、representationもドメイン特化であり、上記の方法で良いentity + normal word representation は獲得できない。

* Multi sense wordの曖昧性解消を、従来は単独タスクとして解いていた。
これを、entity linkingの部分タスクとして 同時に解けないか。

    * 元の発想 : entity link が成された時、entity付近のmulti sense wordもまた、disambiguateされているはずである。

## Approach  

* KBの各entityが持つdescriptionを新しいノードと見なし、KBをKB+normal word空間へ拡張する。グラフを構成した後、アルゴリズムを用いて各ノードにrepresentationを与える。

  * train時、対象documentに存在するnormal word 及び拡張KB space内のnoramal wordを射影のアンカーにすることが可能。


* 多義語を含むコンテキストと、対象entity間のロスが最も小さくなるような意味を、多義語に与える。

## memo

* disambiguation layer を加えたLSTM。

![disambiguation LSTM](img/00108.png)

* graph構造からgraph representation を構成する方法は数多く存在するが、本論文ではrandom workを採用。

* 'There is a direct analogy between such a set of random walks and a text corpus: each node corre- sponds to a word and the sequence of nodes vis- ited during a random walk is analogous to a sen- tence.'

written 2018-12-07
