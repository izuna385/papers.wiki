[Imposing Label-Relational Inductive Bias for Extremely Fine-Grained Entity Typing
Wenhan](https://arxiv.org/abs/1903.02591)

submitted NAACL2019


[code](https://github.com/xwhan/Extremely-Fine-Grained-Entity-Typing)

## Task

* (Ultra-Fine-Grained)Entity Typing

## Research Question

* もし既存の「良くない」モデルを改良した研究であれば、既存の研究では **何が原因で** 良い精度を出していなかったのか

* 一番根源にあるRQを書く

* 要点を簡潔に


## Approach  

* RQに対応するアプローチと、なぜそのアプローチが有効であるか、なぜそのアプローチを採用したかを書く。

## memo

* Model

![model](img/00100.png)

## reading memo

### Abstract

 * 既存のEntity Typingはラベル間の（階層）関係をKBを伝に利用し、typing Accuracy の向上を行っていた。

 * その設定は現実的な場合を考慮していない。

    * typeの数が莫大であるときに、事前に階層構造をアノテーションすることは出来ない。

    * 仮に上記がなされたとしても、そのセットの中にないunseenなtypeに対応できない。

  * GCNを用いて、ラベル間のsimilalityと共起頻度を捉えることを考える。（著者らは, *label-relational inductive bias* と呼んでいる。)

  * Ultra-fine typingタスクにて、F1値を15.3%向上させた。

  * 既存のtypingデータセットでも、提案モデルでの精度向上を見た。

### Introduction

* Entity typingもRE,Coreference,QA等のdownstream taskには有効。

* 現実問題では、1mentionに対して、膨大なtypingの中から適する **複数の** typingを充てることがあり、これは未だに難しいタスクである。

* その場合に問題になって来るのが、typing同士の関係である。

  * 例えば、あるmentionやentityが"criminal"と判定されたのであれば、そのmention/entityは"person"のtypeも持っているはずである。一方で、そのmention/entityが"police officer"のtypeは持っていないと考えれられる。

  * このような、type間の関係を考慮していないモデルの場合、精度は低く、再現性のあるtype予測ができない。

  * 実例がTable1にある。人から見て明らかな矛盾するtype予測を行ってしまっている。

* 既存のentity typing研究では、givenな階層構造を用いたり、enhanced type label encodingsを用いてこれを解消しようとしていた。

* Distant supervisionにより、そもそも階層構造を既に持っているKBからtypeを獲得する手法も存在したが、既存のKBに存在するtypingは限られるので、KB上にunseenなtypingに対処できないという問題点があった。

* 



written 2018-12-02
