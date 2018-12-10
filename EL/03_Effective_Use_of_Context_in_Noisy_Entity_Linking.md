[Effective Use of Context in Noisy Entity Linking](http://www.aclweb.org/anthology/D18-1126)

submitted EMNLP 2018


[code](https://github.com/davidandym/wikilinks-ned)

 repository exits but unavailable at 2018/12/04

## Task
Entity linking

## Research Question

* 既存のNoisy-text Entity Linkingが、周辺にキーとなるwordを含んでいるにも関わらず認識に失敗してしまう例が存在する。

  * Noisy textの一例として、twitterなどのSNS上のテキストが存在する。

  * "Great, *Independence day* !!! Best **movies** ..." における *Independence day* は独立記念日ではなく、映画である。

## Approach

* Attentionを掛ける前提には、対象entityが既にある程度、識別したいtypingに近い情報を持っていることを前提としている点についての指摘。

  * "The in- digenous **people** of Dharan are *Limbu*, ..."

    *Limbu* = {*Limbu People, Limbu Language, and Limbu Alphabet*} から *Limbu People* を拾うためには、**people** にattentionを掛けたい。
    しかし、*Limbu* は 識別時点で **people** もしくはそれに近い情報を持っておらず、attentionを適切に掛けることに氏「「愛する。

* character-CNNありの実験によって、character attentionが対象entityを特定するキーワード周りの、関連性の少ないwordにも分散してしまっている点を指摘。

---

## memo

* Noisy text下でのentity linkingでは、local,context,他のEntityの情報を全てaggregateしてentityを特定できるとは限らない。


* model

![model](./img/00103.png)

* (1)の原因として、short textをまずembeddingで全て判別しようとしている時点で、識別したいentityとrepresentation的に近いword頼みになってしまう問題と、gramatical cue(*are*)を蔑ろにしてしまう問題点を挙げている。(The indigenous people of Dharan are *Limbu* , ...).

* (2)(3) lexical featureをフルに使うためにcharacter-level CNNを、遠いwordにもattentionが掛かるようにattention機構を調整しつつ採用。

* CNN採用時のerror analysisで、結局全てのwordにCNNが掛かる以上、character overlapしていてもその情報がleverage されることはないのではないかと推察している。(これはfuture work に含まれる。)


written 2018-12-05
