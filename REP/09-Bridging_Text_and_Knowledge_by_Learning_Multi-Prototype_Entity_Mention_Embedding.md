## writing
[title](https://linklink)

submitted 2018/09


[code](https://linklink)

## Task

* Representation Learning

## Research Question

* 表面上は同じ名前を持つentityの曖昧性を解消した、unified representation spaceを構築したい。

  * wordとentityを一つのsemantic space内で獲得する場合の問題点の一つに、曖昧性が存在する。
  しかし、この曖昧性は、textのみを用いたtrainで解消することは出来ない。

  * 例えば、あるテキスト内の　*Independence day* には、*film* 属性を持つentity と *nation day* を持つentityとが存在する。テキストのみでunsupervised trainを行った場合、この曖昧性は解消されない。


## Approach  

* テキスト内とKnowledge Baseが持つKnowledge Spaceとで別々にtrainingを行った後、正解リンク付きのアンカーテキストを用いてunified spaceを構築する。

## memo

* model

![model](img/00110.png) 

* いまいちrepresentation learningがしたいのか、WSDしたいのか、ELしたいのかが分からない。

* Word Sense Disambiguationしたいのであれば、ELを引き合いに出す必要ありますか？


written 2018-12-02
