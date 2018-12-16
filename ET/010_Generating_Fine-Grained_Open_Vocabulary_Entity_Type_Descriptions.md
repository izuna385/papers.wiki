[Generating Fine-Grained Open Vocabulary Entity Type Descriptions](https://arxiv.org/abs/1805.10564)

submitted ACL2018


[code](https://github.com/kingsaint/Open-vocabulary-entity-type-description.git)

## Task

* Entity Description Generation

  * 具体例: *Roger Federer*

    * *person* や *human being* というtypingを与えるのは、この例の場合 overly unspecificである。

    * 人物がentityである場合、Knowledge Base内でentity の特徴づけに最も良く用いられるのは、具体的な nationality: *British* と occupation : *Tennis player* であり、これらは決められた語彙を与えるtypingでは対処できない。

    * この例から分かるように、entity ごとに、そのentityを最も良く説明する特徴（ *distinct attribute* ）は異なる。

* Motivating Example(著者らによる。)

![example](./img/00111.png)

## Research Question

* Entity TypingとText Summarizationで出来ないことは、以下の二点に集約される。

  * Entity typingでは、given vocabulary下でラベリングを行なう。しかし、具体例に挙げたように、Entity typing のタスクとしては正解でも、*distinct attribute* を捉えていないことがある。

  そうではなく、entityに対してより詳細なdescriptionを open vocabulary 下で与えたい。

  * 上記の問題に対処する方法として、Entityに関するdescriptionを集め、summarizationを行なうというのが考えられる。しかし、summarizationでは、

    * 各entityを最もよく表す *distinct attribute* を捉えることが出来ない。(A)

    * Entityを最もよく特徴づけているはずの、**relation** がinputに存在しない。(B)

    * 大量のdescriptionの存在を前提とし、新しいentityに対応できない。(C)


## Approach

* Entity同士のrelationである *fact* :**triplet（subject,predicate,object）** の集合をinputに取り、short description を出力するDynamic Memory Moduleを作る。(B,C)

  * train時、(A)に対応するattention機構に、以下の発想を反映させている。

    * how much information from a particular fact is used by the previous memory state?

    * how much information of a particular fact is invoked in the current context of the output sequence?

## memo

* 「Relationこそがentityを特徴づける。」これをそのまま体現するタスクであり、しかし現実への応用可能性もあり感動すら覚える。


written 2018-12-16
