[Learning Named Entity Tagger using Domain-Specific Dictionary](https://arxiv.org/abs/1809.03599)

submitted 2018/09


[code](https://github.com/shangjingbo1226/AutoNER)

## Task
* Distant supervisionによる、dictionaryを用いたmanual annotation train set なしのNER taggerの作成。

* dictionaryのcoverageが有限数のentityでしか無い以上、未知のentitiyを検出とする問題が残る。この課題への対処。


## Research Question
* potential entityの検出率向上
* 1entityに対するマルチラベル付与可能性の考慮（たとえば、略語の1entityにも、コンテキストによって異なるtypingが付与される可能性は十分にある。）
*

## Approach  
* 大きな変更点は二点
  * 既存のLSTM-CRFを、multilabel付与が出来るように改造,例えば、あるwordが{Chemical,Disease}のentityに属すると判定されたのであれば、そのwordは{Chemical,Disease}と{I,B,E,S}の計2*4=8タグの可能性を検討する。

  * 一つのwordごとにタグを予測する代わりに、今見ているwordと次のwordが同じentity mentionに属するかどうかを学習させる。(Tie or Break)

* BC5CDR,NCBI-Disease,LaptopReviewにてそれぞれ実験


written 2018-12-02
