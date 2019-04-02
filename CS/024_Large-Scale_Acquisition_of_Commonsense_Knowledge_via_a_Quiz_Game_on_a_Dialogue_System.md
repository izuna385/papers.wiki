[Large-Scale Acquisition of Commonsense Knowledge via a Quiz Game on a Dialogue System](https://aclanthology.info/papers/W16-4402/w16-4402)

submitted COLING2016 Workshop

Code:None

## Task

* 対話エージェントによるCommonSenseの獲得

## Research Question

* プレイヤーが答える「常識」の信頼度をどこに置くか？

## Approach  

* 以下の3つを信頼度の特徴量とする。

  * ある問いに対して同じ答えを行ったプレイヤー数

  * 回答と、対話エージェントが出したヒントとの（対話の流れ的に、どこまで遡るかの）距離

  * WordEmbeddingによる、連想を促すキーワードと回答とのsimilarity

## memo

* 以下のスライドが詳しいので、そのまま引用する。
  [自然言語処理におけるクラウドソーシングの活用 (2017/06/15 みちのく情報伝達学セミナー)](https://www.slideshare.net/NaokiOtani/20170615-77093848)
  p.36-45


![slide1](./img/quiz_commonsense.jpg)

![slide2](./img/howmuchrely_userans.jpg)

![slide3](./img/ansexample.jpg)

* 今回のタスクに直接役立ちうるかは不明だが、ゲーミフィケーションと対話エージェントを用いたアプローチ、信頼度に用いた特徴量は参考になると思われる。

* 最初のMeetingでも述べられたように、(event, relation, event) の tripletで知識が表記されている場合が多い。
  → Relation Extraction まで見る必要あり？

  → データドリブンで得られたtripletの集合に対して、Relation Classificationを行う必要もありそう（これは一旦後回し）

  ![triplet_commonsense](./img/triplet_commonsense.png)

# Another Reading
[A Crowdsourcing Approach for Annotating Causal Relation Instances in Wikipedia,Inu et al, PACLIC2017](https://aclweb.org/anthology/Y17-1045)

Written at 2019-03-24
