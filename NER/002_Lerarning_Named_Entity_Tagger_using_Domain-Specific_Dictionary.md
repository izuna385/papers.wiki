[Learning Named Entity Tagger using Domain-Specific Dictionary](https://arxiv.org/abs/1809.03599)

submitted 2018/09


[code](https://github.com/shangjingbo1226/AutoNER)

## Task
* NER

## Research Question

* tag annotationデータ無しで、辞書のみからtaggerを作りたい。

* 既存のdistant supervision taggerの予測schemeが良い精度を出していない。原因は主に

  * 辞書にないentityをexact-matchでは検出できない。

  * 辞書matchしたが、正解とは異なるtaggingを隣接entityに振ってしまった場合に、それを不正解扱いにしてしまう。

  * 辞書上では同一wordでも、複数のtypingを持つwordが存在する。
    * Fig.1 *indometacin* には {*Disease*,*Chemical*}の2typingが辞書内では存在する。

  上記の問題を対して、新しい予測schemeを提案したい。


## Approach

  * 一つのwordごとにタグを予測する代わりに、今見ているwordと次のwordが同じentity mentionに属するかどうかを、元文章に含まれる系列情報から予測する。

  * 各隣接wordごとの予測を全て考慮し、最もありうる系列を予測tagとして付与する。

  * 辞書上で複数typingを持つ可能性が存在するentityに関しては、その全てを上記の予測系列に含める。
    * *indometacin* の例では、{B,I,E,S}×{*Disease*,*Chemical*} の8通りを予測時に考慮する。


## memo

Approach に対応する図はそれぞれ以下

  * Tie or Break

  ![tieorbreak](./img/00102.png)

  * 一文内の全タグの予測

  ![CRF](./img/00101.png)

* 同じwordに対して異なるtypingが付与される可能性にどう対処するか？（例えば略語などが分かりやすいが、同じ'OD'でもtreatment-Single, disease-Singleなどある同じwordに対して別typingが付与される可能性がある）

  *   既存のLSTM-CRFを、multilabel付与が出来るように改造,例えば、あるwordが{Chemical,Disease}のentityに属すると判定されたのであれば、そのwordは{Chemical,Disease}と{I,B,E,S}の計2*4=8タグの可能性を検討する。

 * BC5CDR,NCBI-Disease,LaptopReviewにてそれぞれ実験

written 2018-12-02
