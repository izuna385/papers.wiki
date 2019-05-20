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

written 2019-05-20
