[A Three-Way Model for Collective Learning on Multi-Relational Data](http://www.icml-2011.org/papers/438_icmlpaper.pdf)

submitted 2011

code → Google,GitHub,etc

## Task

* Relational Data Learning

## Research Question

* 既存の疎行列分解では捉えられていない、entity同士の相関を捉える方法

## Approach  

* entity embedding の同時学習

## memo

* 重要な点を二点引用しておく

  > An important aspect of (1) for collective learning and what
distinguishes it from other tensor factorizations like CP or
even BCTF is that the entities of the domain have a unique
latent-component representation, regardless of their occurrence as subjects or objects in a relation, as they are represented both times by the matrix A.

  >  Moreover, since the entities have a unique
latent-component representation, aj holds also the information which entities are related to the j-th entity as subjects and objects. Consequently, all direct and indirect relations have a determining influence on the calculation of
ai.

* 日本語でのRESCALを解説している文献を挙げておく

  * 「自然言語文からの関係知識ベースの構築」 Takase and Okazaki, 2017



written 2019-05-01
