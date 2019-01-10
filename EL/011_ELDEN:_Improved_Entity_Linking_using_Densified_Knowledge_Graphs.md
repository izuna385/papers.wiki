[ELDEN: Improved Entity Linking using Densified Knowledge Graphs"](http://aclweb.org/anthology/N18-1167)

submitted 2018/09


[code](https://github.com/priyaradhakrishnan0/ELDEN)

## Task

* Entity Linking

## Research Question

*gせlobal model* が前提にある。

* 現存するKG内の、他のentityとのrelation(edge)が少ないentityは、似た意味やカテゴリに属するentityであったとしても、coherence判定時に弾かれる可能性がある。

  * 具体例 :

    ![pesudo entity](./img/00112.png)

    * *WWW* の正解entityは *WWW_conference*

    * 何もしない場合、coherence判定時に、より多くのedgeを持つ *World_Wide_Web* がcandidate entityから正解として選択される。

## Approach  

* 既存entityとminor entity 間に 介在entity である *pesudo entity* を置く。介在entityは大規模webコーパスを用いて発見される。。

## memo

* 評価指標について再チェック。

written 2018-12-20
