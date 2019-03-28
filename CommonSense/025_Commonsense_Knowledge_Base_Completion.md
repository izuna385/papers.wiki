Writing

[Commonsense Knowledge Base Completion and Generation](http://aclweb.org/anthology/K18-1014)

submitted CoNLL2018

code:None

## Task

* KB内に存在しない新しい知識関係pairの生成

## Research Question

* manualでtriplet(例えば < *Athens*, *IsLocatedIn*, *Greece* >) 等の知識を増やす場合、high precisionは確保できるが効率が悪い

* 一方で、Commonsenseのtriplet pair を含むKnowledge Baseのノードは極めて疎である。このcoverage を増やしたい（自分が行っている、バイオドメインのKnowledge Baseと比べると分かりやすかった。）

  * ドメイン特化なKnowledge Baseと比較して、Commonsenseは、任意のフレーズを取りうる。（雨が降ると cause 傘をさす　等　無限に存在する。）


## Approach  

* アイデアは単純で、知識（train/test のtriplet）をencodeするBiLSTM層を共有する。

  * Knowledge Base Completionでは、知識の尤もらしさを score function + Attention を用意して訓練する.(6)が生成される

  ![kc](./img/kbcomp.png)

  * Generation側では、Attention しつつ新しい知識(context vector) を生成する。

  ![kb](./img/kbgene.png)

* 上記を、BiLSTM層を共有しつつJointlyに訓練する。

![joint](./img/kbcomp_gene_integ.png)

* relation もembeddingしているが((6),(9))、どこからかは書いてある？ → labelとして別途別次元でembeddingを用意し、concat ((6) , (9)) している。word embeddingとは別であることに注意する。


## memo

* Wikipediaの説明文から新しくtriplet(知識)を生成しようとした場合、質がConceptNetに比べて粗悪である。linguistic patternのみを手がかりに行うと、正例以外のnoisyな知識も獲得されてしまう。

* Ja-KBも、ConceptNetに比べて少ないが、データとして用いている。(manualで新しく作成したと書かれている)→　メール中

  ![kb](./img/kbc_g_data.png)

  * Ja-KBはクラウドソーシングで集めて→評価　の二段階で、noisynessを減らす。

* 新しい知識の一例

  ![Newknowledge](./img/newKnowledge.png)


written 2019-03-24
