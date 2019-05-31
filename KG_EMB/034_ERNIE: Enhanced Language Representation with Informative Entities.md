[ERNIE: Enhanced Language Representation with Informative Entities](https://arxiv.org/abs/1905.07129)

submitted at ACL2019

code: link in paper

## Task

* Word and Entity Representation Learning

## Research Question

* 既存のLMでは、固有Entityに対するrepresentation は全てUNK扱いとなる。KBの構造情報やdescriptionもフルに活かした、Entity Representationを獲得する場合、以下の二点がchallengeとなる。

  * (1) **Structured Knowledge Encoding** 

    * > regarding to the given text, how to effectively extract and encode its related informative facts in KGs for language representation models is an important problem;

  * (2) **Heterogeneous Information Fusion** :

    * > how to design a special pre-training objective to fuse the lexical, syntactic, and knowledge information is another challenge.

## Approach  

* For (1),

  * textに対してNER

  * KG 内に、検出したNEに相当するEntityがあればそれと結びつける。

  * tripletのようなfact set ではなく、KG内のgraph structure をKG内entity embeddingとともに出力し、ERNIEモデルのinputとする。(要精読)

* For (2),

  * Masked Language model 及び Next sentence prediction を最適化タスクとして解く。(BERT と同じ)

  *  *proposed:* input text内のentity をランダムに隠し、そのentity をKG内から当てるタスクを解く。(要精読)

## memo

* corpra + KG to BERT

* 先にTransEでpretrain embedding(from Wikipedia KG structure/relation) を用意しておいて、それをKnowledgeable Encoder に突っ込む。

  * Knowledgeable Encoder 内で、対応するword-entity が存在すればその部分を

    ![(4)](./img/ERNIE_formula4.png)

    式によってfusionしながら学習。alignされるentity がない場合には

    ![(5)](./img/ERNIE_formula5.png)

    によって学習。

written at 2019-05-29
