[Mapping Text to Knowledge Graph Entities using Multi-Sense LSTMs](https://aclanthology.coli.uni-saarland.de/papers/D18-1221/d18-1221)

submitted EMNLP2018


[code](https://github.com/cambridgeltl/SIPHS)

## Task
* Representation Learning

## Research Question

* KBから構成されたentity representation spaceと、対象entity及びnormal wordを含むtext から構成された text representation spaceとが存在する。

  この二者間を統一する写像および、entity/normal wordの混合representationを獲得したい。

  * KBがdomain特化な場合、KBのみから構成したrepresentationもまたドメイン特化である.

    この状態のまま、正解entity linkのみから写像を学習した場合、normal wordがKB representation spaceのちぐはぐな位置に飛ばされる。

* Multi sense wordの曖昧性解消を、従来は単独タスクとして解いていた。
これを、entity linkingの部分タスクとして 同時に解けないか。

    * 元の発想 : entity link が成された時、entity付近のmulti sense wordもまた、disambiguateされているはずである。

## Approach  

* KBの各entityが持つdescriptionに含まれるnormal wordを新しいノードと見なし、KBをKB+normal word空間へ拡張する。グラフを構成した後、アルゴリズムを用いて各ノードにrepresentationを与える。

* 次に、対象documentに含まれるnormal wordと、拡張KB空間に新しく張られたnormal wordをアンカーとして写像を学習する。

* 対象entity のdescriptionに多義語が含まれていれば、多義語の各senseのうち、最も対象entityの意味を表すのにふさわしい(= entity vectorとdescription vector間のロスが最も小さくなるような)senseにattentionを掛ける。

## memo

* disambiguation layer を加えたLSTM。

![disambiguation LSTM](img/00108.png)

* graph構造からgraph representation を構成する方法は数多く存在するが、本論文ではrandom workを採用。

* 'There is a direct analogy between such a set of random walks and a text corpus: each node corre- sponds to a word and the sequence of nodes vis- ited during a random walk is analogous to a sen- tence.'

written 2018-12-07
