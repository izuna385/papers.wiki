[End-to-End Neural Entity Linking](http://aclweb.org/anthology/K18-1050)

submitted CoNLL 2018

[code](https://github.com/dalab/end2end_neural_el)

## Task

* NER + EL

  * スパンgivenのELではなく、documentのみ与えられた状態からNER + EL

## Research Question

* ありうるmention spanの中で最も gold entity たりうるspanを考えながら、ELタスクを解くことは可能か？即ち、mention detection と ELを、互いの依存性を考慮しつつ同時に解くことは可能か。

    * 具体例:

      ![Michel Obama example](./img/00113.png)

      * もし文中に *Michelle Obama* が存在するのであれば、*Michelle Obama* と同じentity であるはずの、 *B.Obama's wife* もこのspanで検出することを助けるはずである。

      * 従来のモデルでは、文中の *B.Obama's wife* を *B.Obama* と *wife* として mention detectionしてしまう。

## Approach  

* possibly span を全て考慮し、possibly span 内の、entityと結び付けられうるmention と KB内entityとを比較する。

## memo

* 今回のタスクでは、KBと紐付け可能なmentionのみを対象とする。(*InKB situation*)。KBに存在しない(*out-of-KB*)mentionについては、 *non-linkable* entityとする。

* *linkable span* をどのように生成するかについては、記載されていない？

* train時とtest時にそれぞれ何がinputで、何がoutputかを答えられるか？

written 2018-12-27
