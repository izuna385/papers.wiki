[Put it Back: Entity Typing with Language Model Enhancement](https://aclanthology.coli.uni-saarland.de/papers/D18-1121/d18-1121)

submitted EMNLP2018


[code](https://github.com/thunlp/LME)

## Task
* Entity typing

## Research Question
* unsupervised entity typing

* 既存のモデルではラベルが対象entityに対するラベルとしか扱われていない。

  * 具体例:typingが */person/actor* であることと */foo/bar* であることに、ラベルが異なる以外の本質的な違いが無い。


## Approach  
* typingの持つ意味が、その文章にとって最も自然であるようなtypingを選択する。

  言い換えれば、言語モデルによって、entityをtypingに置き換えた時、言語モデルの出す確率が最も高いtypingをunsupervisedに付与する。

* Model

![model](img/00106.png)

written 2018-12-07
