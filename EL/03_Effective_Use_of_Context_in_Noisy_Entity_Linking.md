[Effective Use of Context in Noisy Entity Linking](http://www.aclweb.org/anthology/D18-1126)

submitted EMNLP 2018


[code](https://github.com/davidandym/wikilinks-ned)

 repository exits but unavailable at 2018/12/04

## Task
Entity linking

## Research Question

* 既存のNoisy-text NEDが人間にとって自明な例の認識に失敗している原因が知りたい。

## Approach

* SoTAのモデルでattentionがどこに掛かっているかの分析。

* character-CNNをwordにconcatした/しない　でそれぞれ実験。

---

## memo

* Noisy text下でのentity linkingでは、local,context,他のEntityの情報を全てaggregateしてentityを特定できるとは限らない。


* model

![model](./img/00103.png)

* (1)の原因として、short textをまずembeddingで全て判別しようとしている時点で、識別したいentityとrepresentation的に近いword頼みになってしまう問題と、gramatical cue(*are*)を蔑ろにしてしまう問題点を挙げている。(The indigenous people of Dharan are *Limbu* , ...).

* (2)(3) lexical featureをフルに使うためにcharacter-level CNNを、遠いwordにもattentionが掛かるようにattention機構を調整しつつ採用。

* CNN採用時のerror analysisで、結局全てのwordにCNNが掛かる以上、character overlapしていてもその情報がleverage されることはないのではないかと推察している。(これはfuture work に含まれる。)


written 2018-12-05
