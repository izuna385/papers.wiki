[Learning Named Entity Tagger using Domain-Specific Dictionary](https://arxiv.org/abs/1809.03599)

submitted 2018/09


[code](https://github.com/shangjingbo1226/AutoNER)

## Task
* manual tag annotation data 無し、正式名称とそれが属するentity typeのみを持つ辞書のみからのnamed entity taggerの作成。

## Research Question

* 同じwordに対して異なるtypingが付与される可能性にどう対処するか？（例えば略語などが分かりやすいが、同じ'OD'でもtreatment-Single, disease-Singleなどある同じwordに対して別typingが付与される可能性がある）

* 既存のdistant supervision taggerの予測schemeが良い精度を出していないことに対して、新しい予測schemeを提案できないか。


## Approach
* 上のQuestionに対して、大きな変更点は二点
  * 既存のLSTM-CRFを、multilabel付与が出来るように改造,例えば、あるwordが{Chemical,Disease}のentityに属すると判定されたのであれば、そのwordは{Chemical,Disease}と{I,B,E,S}の計2*4=8タグの可能性を検討する。

  * 一つのwordごとにタグを予測する代わりに、今見ているwordと次のwordが同じentity mentionに属するかどうかを学習させる。(Tie or Break)

* BC5CDR,NCBI-Disease,LaptopReviewにてそれぞれ実験


written 2018-12-02
