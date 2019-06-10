[Accurate Text-Enhanced Knowledge Graph Representation Learning](https://www.aclweb.org/anthology/N18-1068)

## Writing

submitted at ACL2018

code: None?

## Task

* KGrep learning

## Research Question

* relation及びentityが持つ曖昧性を解消したKGembの獲得

## Approach  

* triplet及び、各triplet内entity が持つdescriptionとのmutual attention 機構を提案した。

### model

* relation のhidden vector に応じてentity description へattention

* ハイパラによって、attentionされたr,h,tをどれくらい重視するかの調整。

## memo

* textual information自体をKGemb獲得の補助に使う先行研究は Toutanova 2015, Wang 2016 等。但し、共起だけでrelationが存在しないテキスト等noisyなrelationも使ってしまう。

* 本論文の評価はLink prediction及びtriplet classification

  * triplet classificationって何(読む)

* 以下の二点を補完するためのText-Enhanced

  * relation 自身の曖昧性解消のため

    *  例えば、 `parentof` が表しうる実体としては fatherとmotherの2つがありうる

  * Because different relations may concern different attributes of an entity, the same entity may express different aspects in different triples.

* > The ambiguity of entity/relation has been considered as one of the primary reasons why translatio-based models cannot handle 1-to-N, N-to-1, abd N-to-N categories of relations.

written 2018-12-02
