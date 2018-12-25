[Mapping Text to Knowledge Graph Entities using Multi-Sense LSTMs](https://aclanthology.coli.uni-saarland.de/papers/D18-1221/d18-1221)

submitted EMNLP2018


[code](https://github.com/cambridgeltl/SIPHS)

## Task
* Text-to-entity mapping

  * 具体例:"Can't sleep, too tired to think straight" は medical KB 内の" *Insomnia* " に射影される。

  * Taskによって獲得されたrepresentationは、Question Answering や Link prediction 等の別Taskへ応用される。

## Research Question

* knowledge Graph内の　edge、即ち他entityとのrelation のみによってentityがrepresentationを得ることが出来たとしても、このrepresentation をテキストにgroundingする手がかりが存在しない。

## Approach  

* knowledge graph内のentityは、各entity間のtripletがそのentityを特徴づける。一方で、テキストもまた、共起するword との関係性によって注目するwordが特徴づけられる。この、「特徴づけ」が似ていることを活かし、text をknowledge graphに埋め込む。

  * 具体的には、entity が持つdescription内のwordが、新しいnodeとなるようにknowledge graphを拡張する。


---

## memo
* SNOMED_CTをKBとして用いている。

* Multi sense wordの曖昧性解消を部分タスクとして 同時に解いている。

    * 発想 : entity link が成された時、entity付近のmulti sense wordもまた、disambiguateされているはずである。

* technical approach

  * KBの各entityが持つdescriptionに含まれるnormal wordを新しいノードと見なし、KBをKB+normal word空間へ拡張する。グラフを構成した後、アルゴリズムを用いて各ノードにrepresentationを与える。

  * 次に、対象documentに含まれるnormal wordと、拡張KB空間に新しく張られたnormal wordをアンカーとして写像を学習する。

  * 対象entity のdescriptionに多義語が含まれていれば、多義語の各senseのうち、最も対象entityの意味を表すのにふさわしい(= entity vectorとdescription vector間のロスが最も小さくなるような)senseにattentionを掛ける。

* disambiguation layer を加えたLSTM。

![disambiguation LSTM](img/00108.png)

* graph構造からgraph representation を構成する方法は数多く存在するが、本論文ではrandom workを採用。

* 'There is a direct analogy between such a set of random walks and a text corpus: each node corre- sponds to a word and the sequence of nodes vis- ited during a random walk is analogous to a sen- tence.'

written 2018-12-07
fix 2018-12-15
