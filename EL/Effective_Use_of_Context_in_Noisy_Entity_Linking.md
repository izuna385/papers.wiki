[Effective Use of Context in Noisy Entity Linking](http://www.aclweb.org/anthology/D18-1126)

submitted EMNLP 2018


[code](https://github.com/davidandym/wikilinks-ned)

 repository exits but unavailable at 2018/12/04

## Task
Noisy text下でのEntity Linking(Entity Disambiguation)

## Research Question

* 既存のNoisy-text NED SoTAであるAttentive LSTM(Eshel et al., 2017)が、人間にとっては自明な例（例えば、付近に歌手の *Jay Dean* があれば、 *Down* が歌であることは人間には容易に分かる）の識別に失敗している。この原因と考えられるattention の欠点は何で(1)、それをどう改善すれば良いのか。(2)

* すでに様々な研究で、特にunknown word(ex. a year *1983*) に対して良いembedding、もとい、lexical featureを与えると分かっているcharacter-level CNNがついていない。(2)

## Approach  
* (1)の原因として、short textをまずembeddingで全て判別しようとしている時点で、識別したいentityとrepresentation的に近いword頼みになってしまう問題と、gramatical cue(*are*)を蔑ろにしてしまう問題点を挙げている。(The indigenous people of Dharan are *Limbu* , ...).

* (2)(3) lexical featureをフルに使うためにcharacter-level CNNを、遠いwordにもattentionが掛かるようにattention機構を調整しつつ採用。

* CNN採用時のerror analysisで、結局全てのwordにCNNが掛かる以上、character overlapしていてもその情報がleverage されることはないのではないかと推察している。


## memo

* Noisy text(Ex.Twitter,Snapchat,その他dialog)環境下でのentity linkingは、通常のnews記事などのテキストにおける、local,context,他のEntityの情報を全てaggregateして特定できるとは限らず、狭いcontxt window下でdisambiguationしなくてはならないという制約がある。(これはRQと言うより一般論)

* model

![model](./img/00103.png)

written 2018-12-05
