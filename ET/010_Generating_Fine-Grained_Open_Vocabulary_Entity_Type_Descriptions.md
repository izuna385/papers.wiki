[Generating Fine-Grained Open Vocabulary Entity Type Descriptions](https://arxiv.org/abs/1805.10564)

submitted ACL2018


[code](https://github.com/kingsaint/Open-vocabulary-entity-type-description.git)

## Task

* Entity Description Generation

  * 具体例: *Roger Federer*

    * *person* や *human being* というtypingを与えるのは、この例の場合 overly unspecificである。

    * 人物がentityである場合、Knowledge Base内でentity の特徴づけに最も良く用いられるのは、具体的な *nationality* と *occupation* であり、これらは決められた語彙を与えるtypingでは対処できない。

    * この例から分かるように、entity ごとに、そのentityを最も良く説明する語彙は異なる。

    * inputは、**triplet（subject,predicate,object）** である、*fact embeddings* の集合である。

  * 上記の例から、Entityに関連するdescriptionを集め要約するSummarizationとも、固定された語彙下でラベリングを行なうEntity Typing とも異なる新しいタスクであることが分かる。

* Motivating Example(著者らによる。)

![example](./img/00111.png)

## Research Question

* Entity TypingとText Summarizationで出来ないことは、以下の二点に集約される。

  * Entity typingでは、given vocabulary下でラベリングを行なう。しかし、具体例に挙げたように、Entity typing のタスクとしては正解でも、現実に対応していないことがある。

  そうではなく、entityに対してより詳細なdescriptionを open vocabulary 下で与えたい。

  * 上記の問題に対処する方法として、Entityに関するdescriptionを集め、summarizationを行なうというのが考えられる。しかし、summarizationでは、

    * 各entityを最もよく表す *distinct attribute* を捉えることが出来ない。

    * Entityを最もよく特徴づけているはずの、**relation** がinputに存在しない。

    * 大量のdescriptionの存在を前提とし、新しいentityに対応できない。


## Approach

* Entity同士のrelationである **triplet（subject,predicate,object）** の集合をinputに取り、short description を出力するDynamic Memory Moduleを作る。

## memo

* Relationこそがentityを特徴づける。これをそのまま体現するタスクであり、しかし現実への応用可能性もあり感動すら覚える。

* Model

![model](img/00100.png)

written 2018-12-16
