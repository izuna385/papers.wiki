[Ultra Fine Entity Typing](https://aclweb.org/anthology/P18-1009)

submitted at ACL2018


[code](http://nlp.cs.washington.edu/entity_type)

## Task

* Context-Sensitive Entity Typing

  * > The selection of T is context sensitive; for example, in “Bill
Gates has donated billions to eradicate malaria,”
Bill Gates should be typed as “philanthropist” and
not “inventor.”


## Research Question

* 既存のデータセットが持つcoarseなtypingデータセット/モデルでは、context-sensitiveなタスクに有用なtyping予測が出来ない。


## Approach  

* 新タスクの定義

  > given a sentence with a target entity mention, predict free-form noun phrases that describe appropriate types for the role the target entity plays in the sentence.



## memo

* Entity typingがそもそもなぜ重要であるかの説明にも、注意する。( タスクの有用性、重要性を他人に説明することは重要である。 )

  * context-sensitive なタスク、例えばcoreference resolution やQA。

    > Incorporating fine-grained entity types has im-proved entity-focused downstream tasks, such as
relation extraction (Yaghoobzadeh et al., 2017a),
question answering (Yavuz et al., 2016), query
analysis (Balog and Neumayer, 2012), and coref-erence resolution (Durrett and Klein, 2014).

* Fine-grained Entity Typingについて、階層構造やラベル間関係のアノテーションが無いbaselineについて、まとめる必要あり。  

* fine-grained NERに必要なデータセットは往々にして、ELデータセットのmentionを用いて形成されるが、typingデータを作成する場合recall及びprecisionのそれぞれに問題がある。

  recall:KB自身の文章、KB内に存在しないentityなどに起因する。incompletness

  precision: DSVによるnoisy typingではprecisionは下がる。

## Baseline

* AttentiveNER(Shimaoka et al.,2017)を基本にしつつ、sentence/mention representionを改良したものを本論文でのベースラインにしている。

  * この論文ではposition embeddingより更に簡易な location embeddingを用いている。

  * word emb + location embのconcat したものをBiLSTMに入れ、各tokenに対してcontextualized representaiton を付与する。

  * mentionに対しては、CNNからのcharacter-based emb 及び、attentionまで加味して計算された、pretrain word embの重み付き和の2つをconcatする。

    > similar to the mention representation in a recent coreference resolution model (Lee et al., 2017)

  * mention rep, context repをconcatした final representation $r = [c;m]$ を線形層に噛ませて、ソフトマックスにより各ラベルに対して二値分類、prob > 0.5 以上のものをモデルが予測したtyping labelとする。

  * あまり関係ないが、Imposing label-biasに関して

  https://twitter.com/penzant/status/1130286964500905984

    も付記しておく。

    > Most recent MRC papers only say "we propose a graph-based model and achieved sota result on multi-hop datasets"


## Multitask Objective

  * タイプ別の階層を考慮した目的関数。例えば、head word（正解typing）が *inventor* であることは、*person* をfalse negativeとして扱うべきということにはならない。

  * 上記のような状況を考慮するため、typing粒度別のbinを用意し、少なくとも１つはpositive labelを持つラベルについてのみupdateを行う。

  (著者にmailして質問する必要あり。)


written 2019-05-20
