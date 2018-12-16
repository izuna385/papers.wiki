[Multimodal Named Entity Recognition for Short Social Media Posts](https://aclanthology.coli.uni-saarland.de/papers/N18-1078/n18-1078)

submitted NAACL2018


[code：None](https://linklink)

## Task
* NER

## Research Question
* Noisy text下でimage がNERの特徴量として用いることが可能かを検証したい。

* どのmodalityも使いたいが、entityの特定に最も有効なmodalは、データによって異なる。これにどう対応するか。

## Approach
* inputにchar,image,contextを持つデータセットの構築

* 各modalityに対してattention vectorを用意し、Lossが最小となる=情報量gainが最大となるattentionをdecode時に掛ける。

## memo
* 各データによって、informative modalityは異なる。

![inftomative modality](img/00104.png)

* Model

![model](img/00105.png)

written 2018-12-02
