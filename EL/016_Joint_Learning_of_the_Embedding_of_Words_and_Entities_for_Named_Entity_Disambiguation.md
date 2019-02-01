[Joint Learning of the Embedding of Words and ENtities for Named Entity Disambiguation](http://aclweb.org/anthology/K16-1025)

submitted 2016 ACL

[code](https://github.com/wikipedia2vec/wikipedia2vec)

## Task

* Entity Linking

## Research Question

* skipgram-modelをKnowledge Graphにも拡張することで、entity のembeddingを獲得できるか

## Approach  

* Anchor context model を用いたwordとentityの同時学習

## memo

* *entity prior* と *entity probability* について抑えておく。

  * このモデルの欠点は、*entity prior* 及び *entity probability* を計算する時にWikipediaのアンカーの存在を前提にしている点。

  * 例えば、別のontology, 具体的には、1つのentityに対して短文descriptionしか存在しないようなontologyには使えない。

written at First,Feb,2019
